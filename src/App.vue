<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import {
  achievementChoiceRulesFor,
  buildAlternativeGroups,
  buildBaseEntries,
  buildCraftPlan,
  CATEGORIES,
  checkQuestPlannerDataStatus,
  expandAchievementToQuests,
  hasSharedCatalog,
  isSharedCatalogAvailable,
  loadQuestPlannerData,
  parseClipboardQuests,
  searchQuestsAndCategories,
  type AchievementChoiceOption,
  type AchievementChoiceRule,
  type AchievementInfo,
  type AlternativeItemGroupEntry,
  type AlternativeItemLine,
  type CraftLine,
  type CraftPlan,
  type ItemEntry,
  type QuestInfo,
  type QuestPlannerData,
  type SearchResult,
} from './questLogic'
import { allocateOwned, setCraftLineAllocation, type OwnedQuantities } from './possession'
import { compareItemIds } from './resourceSort'
import { DcAction, DcField, DcFrostOverlay, DcFrostPanel, DcScrollArea } from '@dofus-companion/ui'
import { DcCheckControl, DcItemAction } from '@dofus-companion/ui/experimental'
import {
  loadCachedImagesForIds,
  readSharedSyncLock,
  type SharedSyncLock,
} from './questStorage'

const data = ref<QuestPlannerData | null>(null)
const loading = ref(true)
const status = ref('Chargement des données locales...')
const waitingForCatalog = ref(true)
const sharedCatalogMessage = ref('Vérification de la base commune...')
const themeMode = ref<'dark' | 'light'>('dark')
const questQuery = ref('')
const questSearchOpen = ref(false)
const selectedQuests = ref<QuestInfo[]>([])
const pendingAchievement = ref<AchievementInfo | null>(null)
const pendingAchievementQueue = ref<AchievementInfo[]>([])
const pendingChoiceRules = ref<AchievementChoiceRule[]>([])
const pendingChoiceValues = ref<Record<number, string>>({})
const currentEntries = ref<ItemEntry[]>([])
const currentAlternativeGroups = ref<AlternativeItemGroupEntry[]>([])
const checkedItemIds = ref<Set<number>>(new Set())
const ownedQuantities = ref<OwnedQuantities>({})
const selectedAlternativeOptionKeys = ref<Record<string, string>>({})
const craftPlan = ref<CraftPlan | null>(null)
const craftCheckedKeys = ref<Set<string>>(new Set())
const craftOpen = ref(false)
const choiceOpen = ref(false)
const cachedImageUrls = ref<Map<number, string>>(new Map())
let autoComputeTimer: number | undefined
let sharedCatalogPollTimer: number | undefined
let overflowUpdateFrame: number | undefined
let wheelQuantityLockUntil = 0
let catalogCheckRunning = false
const WHEEL_QUANTITY_LOCK_MS = 650
const quantityFormatter = new Intl.NumberFormat('fr-FR')

const questCount = computed(() => Object.keys(data.value?.quests || {}).length)
const achievementCount = computed(() => Object.keys(data.value?.achievements || {}).length)
const itemCount = computed(() => Object.keys(data.value?.items || {}).length)
const recipeCount = computed(() => Object.keys(data.value?.recipes || {}).length)

const searchResults = computed(() => {
  if (!data.value) return []
  return searchQuestsAndCategories(data.value, questQuery.value, 40)
})
const showSearchResults = computed(() => questSearchOpen.value && questQuery.value && searchResults.value.length)

const selectedQuestIds = computed(() => new Set(selectedQuests.value.map((quest) => quest.questId)))
const activeChoiceRule = computed(() => pendingChoiceRules.value.find((rule) => !pendingChoiceValues.value[rule.achievementId]) || null)

const displayedEntries = computed(() => mergeItemEntries([...currentEntries.value, ...selectedAlternativeEntries()]))

const groupedEntries = computed(() => {
  const groups = Object.fromEntries(CATEGORIES.map((category) => [category, [] as ItemEntry[]]))
  displayedEntries.value.forEach((entry) => groups[entry.category].push(entry))
  CATEGORIES.forEach((category) => groups[category].sort(compareEntries))
  return groups
})

const groupedAlternativeGroups = computed(() => {
  const groups = Object.fromEntries(CATEGORIES.map((category) => [category, [] as AlternativeItemGroupEntry[]]))
  currentAlternativeGroups.value.forEach((group) => groups[group.category].push(group))
  CATEGORIES.forEach((category) => groups[category].sort(compareAlternativeGroups))
  return groups
})

const remainingEntries = computed(() => displayedEntries.value.filter((entry) => !isEntryDone(entry)))
const unresolvedAlternativeGroups = computed(() =>
  currentAlternativeGroups.value.filter((group) => !selectedAlternativeOptionKeys.value[group.group_key]),
)
const craftTargetCount = computed(() => remainingEntries.value.length)
const choiceTotalCount = computed(() => currentAlternativeGroups.value.length)
const choiceResolvedCount = computed(() =>
  currentAlternativeGroups.value.filter((group) => selectedAlternativeOptionKeys.value[group.group_key]).length,
)

const craftPanels = computed(() => {
  const plan = craftPlan.value
  if (!plan) return []
  return [
    { key: 'base', title: 'Base à craft', lines: sortCraftLines(plan.direct_crafts) },
    { key: 'subcrafts', title: 'Sous-crafts', lines: sortCraftLines(plan.sub_crafts) },
    { key: 'ingredients', title: 'Ingrédients', lines: sortCraftLines(mergeCraftLines('ingredients', [...plan.craft_resources, ...plan.base_direct, ...plan.excluded])) },
  ]
})

const rawCraftLines = computed(() => {
  const plan = craftPlan.value
  if (!plan) return []
  return [
    ...plan.direct_crafts,
    ...plan.sub_crafts,
    ...mergeCraftLines('ingredients', [...plan.craft_resources, ...plan.base_direct, ...plan.excluded]),
  ]
})
const displayedCraftLines = computed(() => craftPanels.value.flatMap((section) => section.lines))
const craftCheckedCount = computed(() => displayedCraftLines.value.filter((line) => craftRowState(line).done).length)
const entryLines = computed(() => displayedEntries.value.map(entryToCraftLine))
const allocatableLines = computed(() => {
  if (!rawCraftLines.value.length) return entryLines.value
  const lines = [...rawCraftLines.value]
  entryLines.value.forEach((entryLine) => {
    if (!lines.some((line) => line.item_id === entryLine.item_id && craftLineCompletesBaseItem(line))) {
      lines.unshift(entryLine)
    }
  })
  return lines
})
const ownedAllocations = computed(() => allocateOwned(allocatableLines.value, ownedQuantities.value))

function addCoveredDependencies(covered: Map<number, number>, line: CraftLine, progress: number): void {
  const plan = craftPlan.value
  if (!plan || progress <= 0 || line.quantity <= 0) return
  Object.entries(plan.dependencies[line.line_key] || {}).forEach(([childId, childQuantity]) => {
    const coveredQuantity = Math.round((Number(childQuantity) * progress) / line.quantity)
    if (!coveredQuantity) return
    covered.set(Number(childId), (covered.get(Number(childId)) || 0) + coveredQuantity)
  })
}

const coveredByItemId = computed(() => {
  const covered = new Map<number, number>()
  const plan = craftPlan.value
  if (!plan) return covered

  rawCraftLines.value.forEach((line) => {
    if (!craftLineCanCoverDependencies(line)) return
    addCoveredDependencies(covered, line, ownedAllocations.value[line.line_key] || 0)
  })

  return covered
})

function imageUrl(path: string | undefined, itemId?: number): string {
  if (itemId && cachedImageUrls.value.has(itemId)) return cachedImageUrls.value.get(itemId)!
  if (!path) return ''
  if (path.startsWith('http://') || path.startsWith('https://')) return ''
  if (path.startsWith('/')) return path
  return path ? `/${path.replace(/\\/g, '/')}` : ''
}

function visibleImageIds(): number[] {
  const ids = [
    ...displayedEntries.value.map((entry) => entry.item_id),
    ...displayedCraftLines.value.map((line) => line.item_id),
    ...currentAlternativeGroups.value.flatMap((group) =>
      group.options.flatMap((option) => option.items.map((item) => item.item_id))),
  ]
  return ids.filter((id): id is number => Number.isFinite(id))
}

async function ensureCachedImageUrlsForIds(itemIds: Iterable<number>): Promise<void> {
  const source = data.value
  if (!source) return
  const ids = [...new Set([...itemIds].map((id) => Number(id)).filter(Number.isFinite))]
    .filter((itemId) => !cachedImageUrls.value.has(itemId))
    .filter((itemId) => {
      const item = source.items[String(itemId)]
      return item && !item.image_path && item.image_url
    })
  if (!ids.length) return
  const cached = await loadCachedImagesForIds(ids).catch(() => [])
  if (!cached.length) return
  const next = new Map(cachedImageUrls.value)
  cached.forEach(({ itemId, blob }) => {
    if (!next.has(itemId)) next.set(itemId, URL.createObjectURL(blob))
  })
  cachedImageUrls.value = next
}

async function ensureVisibleCachedImageUrls(): Promise<void> {
  await ensureCachedImageUrlsForIds(visibleImageIds())
}

function isTauriRuntime(): boolean {
  return '__TAURI_INTERNALS__' in window
}

function isSmokeMode(): boolean {
  try {
    return sessionStorage.getItem('questplanner-smoke-mode') === '1'
  } catch {
    return false
  }
}

async function openDofusDb(kind: 'object' | 'quest' | 'achievement', id: number): Promise<void> {
  const url = `https://dofusdb.fr/database/${kind}/${id}`
  if (isTauriRuntime()) {
    try {
      const { invoke } = await import('@tauri-apps/api/core')
      await invoke('open_external_url', { url })
      return
    } catch {
      // Browser fallback below also keeps the dev server behavior simple.
    }
  }
  window.open(url, '_blank', 'noopener,noreferrer')
}

function setItemChecked(itemId: number, checked: boolean): void {
  const next = new Set(checkedItemIds.value)
  if (checked) next.add(itemId)
  else next.delete(itemId)
  checkedItemIds.value = next

  const entry = displayedEntries.value.find((candidate) => candidate.item_id === itemId)
  if (!entry) return
  changeEntryOwned(entry, checked ? entry.quantity : 0)
}

function selectAlternativeOption(groupKey: string, optionKey: string): void {
  const next = { ...selectedAlternativeOptionKeys.value }
  if (next[groupKey] === optionKey) delete next[groupKey]
  else next[groupKey] = optionKey
  selectedAlternativeOptionKeys.value = next

  craftPlan.value = null
  craftCheckedKeys.value = new Set()
  craftOpen.value = false
  if (allAlternativeGroupsResolved(next)) choiceOpen.value = false
}

function setCraftChecked(line: CraftLine, checked: boolean): void {
  const next = new Set(craftCheckedKeys.value)
  if (checked && craftLineCanCoverDependencies(line)) next.add(line.line_key)
  else next.delete(line.line_key)
  craftCheckedKeys.value = next

  const desiredOwned = checked ? line.quantity : 0
  ownedQuantities.value = setCraftLineAllocation(ownedQuantities.value, allocatableLines.value, line.line_key, desiredOwned)

  if (craftLineCompletesBaseItem(line) && checked) {
    checkedItemIds.value = new Set([...checkedItemIds.value, line.item_id])
  } else if (craftLineCompletesBaseItem(line) && !checked) {
    const nextItems = new Set(checkedItemIds.value)
    nextItems.delete(line.item_id)
    checkedItemIds.value = nextItems
  }
}

function isEntryDone(entry: ItemEntry): boolean {
  return entryOwned(entry) >= entry.quantity
}

function isAlternativeOptionSelected(group: AlternativeItemGroupEntry, optionKey: string): boolean {
  return selectedAlternativeOptionKeys.value[group.group_key] === optionKey
}

function isAlternativeGroupResolved(group: AlternativeItemGroupEntry): boolean {
  return Boolean(selectedAlternativeOptionKeys.value[group.group_key])
}

function allAlternativeGroupsResolved(selected: Record<string, string>): boolean {
  return currentAlternativeGroups.value.length > 0
    && currentAlternativeGroups.value.every((group) => Boolean(selected[group.group_key]))
}

function categoryTitle(category: string): string {
  return category === 'Equipement' ? 'Equipements' : `${category}s`
}

function categoryProgress(category: string): string {
  const entries = groupedEntries.value[category] || []
  const checked = entries.filter((entry) => isEntryDone(entry)).length
  return `${formatQuantity(checked)}/${formatQuantity(entries.length)}`
}

function formatQuantity(value: number): string {
  return quantityFormatter.format(Math.max(0, Math.floor(Number(value) || 0)))
}

function quantityTotalWidth(category: string): string {
  const entries = groupedEntries.value[category] || []
  const chars = entries.reduce((maximum, entry) => Math.max(maximum, formatQuantity(entry.quantity).length), 1)
  return `${10 + chars * 8}px`
}

function quantityInputWidthForValues(values: number[]): string {
  const chars = values.reduce((maximum, value) => Math.max(maximum, String(Math.max(0, Math.floor(value))).length), 1)
  return `${Math.max(42, 14 + chars * 8)}px`
}

function quantityInputWidth(category: string): string {
  const entries = groupedEntries.value[category] || []
  return quantityInputWidthForValues(entries.map((entry) => entry.quantity))
}

function craftQuantityTotalWidth(lines: CraftLine[]): string {
  const chars = lines.reduce((maximum, line) => Math.max(maximum, formatQuantity(line.quantity).length), 1)
  return `${10 + chars * 8}px`
}

function craftQuantityInputWidth(lines: CraftLine[]): string {
  return quantityInputWidthForValues(lines.map((line) => line.quantity))
}

function choicePanelProgress(category: string): string {
  const alternatives = groupedAlternativeGroups.value[category] || []
  const resolved = alternatives.filter((group) => selectedAlternativeOptionKeys.value[group.group_key]).length
  return `${formatQuantity(resolved)}/${formatQuantity(alternatives.length)}`
}

function craftPanelProgress(section: { lines: CraftLine[] }): string {
  const checked = section.lines.filter((line) => craftRowState(line).done).length
  return `${formatQuantity(checked)}/${formatQuantity(section.lines.length)}`
}

function itemSubtype(itemId: number, fallback = ''): string {
  const item = data.value?.items[String(itemId)]
  return item?.type_name || item?.raw_type || fallback || 'Item'
}

function entryMeta(entry: ItemEntry): string {
  return itemSubtype(entry.item_id, entry.raw_type)
}

function alternativeItemMeta(item: AlternativeItemLine): string {
  return itemSubtype(item.item_id, item.raw_type)
}

function selectedAlternativeEntries(): ItemEntry[] {
  const entries: ItemEntry[] = []

  currentAlternativeGroups.value.forEach((group) => {
    const optionKey = selectedAlternativeOptionKeys.value[group.group_key]
    const option = group.options.find((candidate) => candidate.option_key === optionKey)
    if (!option) return

    option.items.forEach((item, itemIndex) => {
      entries.push({
        item_id: item.item_id,
        quantity: item.quantity,
        name: item.name,
        category: item.category,
        raw_type: item.raw_type,
        image_url: '',
        image_path: item.image_path,
        source: 'Choix de prérequis',
        source_quests: group.source_quests,
        order: 10000 + group.order * 100 + itemIndex,
      })
    })
  })

  return entries
}

function mergeItemEntries(entries: ItemEntry[]): ItemEntry[] {
  const merged = new Map<number, ItemEntry>()

  entries.forEach((entry) => {
    const existing = merged.get(entry.item_id)
    if (!existing) {
      merged.set(entry.item_id, { ...entry, source_quests: [...entry.source_quests] })
      return
    }
    existing.quantity += entry.quantity
    existing.source_quests = Array.from(new Set([...existing.source_quests, ...entry.source_quests]))
    existing.order = Math.min(existing.order, entry.order)
  })

  return Array.from(merged.values())
}

function craftMeta(line: CraftLine): string {
  return itemSubtype(line.item_id, line.raw_type)
}

function craftLineCompletesBaseItem(line: CraftLine): boolean {
  return displayedEntries.value.some((entry) => entry.item_id === line.item_id)
    && (line.line_key.startsWith('direct_crafts:')
      || line.line_key.startsWith('base_direct:')
      || line.line_key.startsWith('excluded:')
      || line.line_key.startsWith('entry:'))
}

function craftLineCanCoverDependencies(line: CraftLine): boolean {
  return line.line_key.startsWith('direct_crafts:') || line.line_key.startsWith('sub_crafts:')
}

function entryToCraftLine(entry: ItemEntry): CraftLine {
  return {
    line_key: `entry:${entry.item_id}`,
    item_id: entry.item_id,
    quantity: entry.quantity,
    name: entry.name,
    raw_type: entry.raw_type,
    image_path: entry.image_path,
    meta: entry.source,
  }
}

function allocationLineForEntry(entry: ItemEntry): CraftLine {
  return allocatableLines.value.find((line) => line.item_id === entry.item_id && craftLineCompletesBaseItem(line))
    || entryToCraftLine(entry)
}

function entryOwned(entry: ItemEntry): number {
  return Math.min(ownedAllocations.value[allocationLineForEntry(entry).line_key] || 0, entry.quantity)
}

function changeEntryOwned(entry: ItemEntry, quantity: number): void {
  const line = allocationLineForEntry(entry)
  ownedQuantities.value = setCraftLineAllocation(ownedQuantities.value, allocatableLines.value, line.line_key, quantity)
  const next = new Set(checkedItemIds.value)
  if (quantity >= entry.quantity) next.add(entry.item_id)
  else next.delete(entry.item_id)
  checkedItemIds.value = next
}

function craftLineOwned(line: CraftLine): number {
  return ownedAllocations.value[line.line_key] || 0
}

function craftLineCovered(line: CraftLine): number {
  return Math.min(coveredByItemId.value.get(line.item_id) || 0, line.quantity)
}

function craftLineProgress(line: CraftLine): number {
  if (craftCheckedKeys.value.has(line.line_key)) return line.quantity
  return Math.min(line.quantity, craftLineOwned(line) + craftLineCovered(line))
}

function craftLineChecked(line: CraftLine): boolean {
  return craftLineProgress(line) >= line.quantity
}

function changeCraftOwned(line: CraftLine, quantity: number): void {
  const desiredProgress = Math.max(0, Math.min(Math.floor(Number(quantity) || 0), line.quantity))
  const desiredOwned = Math.max(0, desiredProgress - craftLineCovered(line))
  const nextOwned = setCraftLineAllocation(ownedQuantities.value, allocatableLines.value, line.line_key, desiredOwned)
  const nextAllocation = allocateOwned(allocatableLines.value, nextOwned)[line.line_key] || 0
  const nextProgress = Math.min(line.quantity, nextAllocation + craftLineCovered(line))
  ownedQuantities.value = nextOwned
  const nextCraft = new Set(craftCheckedKeys.value)
  if (craftLineCanCoverDependencies(line) && nextProgress >= line.quantity) {
    nextCraft.add(line.line_key)
  } else {
    nextCraft.delete(line.line_key)
  }
  craftCheckedKeys.value = nextCraft

  if (!craftLineCompletesBaseItem(line)) return
  const nextItems = new Set(checkedItemIds.value)
  if (nextProgress >= line.quantity) nextItems.add(line.item_id)
  else nextItems.delete(line.item_id)
  checkedItemIds.value = nextItems
}

function handleOwnedInputWheel(event: WheelEvent): void {
  const input = (event.target as HTMLElement | null)?.closest<HTMLInputElement>('.owned-input[data-wheel-kind]')
  if (!input) return
  event.preventDefault()
  event.stopPropagation()
  if (Date.now() < wheelQuantityLockUntil) return
  const delta = event.deltaY < 0 ? 1 : -1
  if (input.dataset.wheelKind === 'entry') {
    const itemId = Number(input.dataset.itemId)
    const entry = displayedEntries.value.find((candidate) => candidate.item_id === itemId)
    if (entry) {
      const wasDone = isEntryDone(entry)
      changeEntryOwned(entry, entryOwned(entry) + delta)
      if (wasDone !== isEntryDone(entry)) wheelQuantityLockUntil = Date.now() + WHEEL_QUANTITY_LOCK_MS
    }
    return
  }
  if (input.dataset.wheelKind === 'craft') {
    const lineKey = input.dataset.lineKey
    const line = displayedCraftLines.value.find((candidate) => candidate.line_key === lineKey)
    if (line) {
      const wasDone = craftLineChecked(line)
      changeCraftOwned(line, craftLineProgress(line) + delta)
      if (wasDone !== craftLineChecked(line)) wheelQuantityLockUntil = Date.now() + WHEEL_QUANTITY_LOCK_MS
    }
  }
}

function sortKey(value: string): string {
  return value
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .toLocaleLowerCase('fr')
}

function compareText(a: string, b: string): number {
  return sortKey(a).localeCompare(sortKey(b), 'fr')
}

function compareEntries(a: ItemEntry, b: ItemEntry): number {
  return Number(isEntryDone(a)) - Number(isEntryDone(b))
    || (data.value ? compareItemIds(data.value, a.item_id, b.item_id) : compareText(entryMeta(a), entryMeta(b)))
    || compareText(entryMeta(a), entryMeta(b))
    || compareText(a.name, b.name)
    || a.order - b.order
}

function compareAlternativeGroups(a: AlternativeItemGroupEntry, b: AlternativeItemGroupEntry): number {
  return Number(isAlternativeGroupResolved(a)) - Number(isAlternativeGroupResolved(b))
    || a.order - b.order
    || compareText(a.label, b.label)
}

function compareCraftLines(a: CraftLine, b: CraftLine): number {
  return Number(craftRowState(a).done) - Number(craftRowState(b).done)
    || (data.value ? compareItemIds(data.value, a.item_id, b.item_id) : compareText(craftMeta(a), craftMeta(b)))
    || compareText(craftMeta(a), craftMeta(b))
    || compareText(a.name, b.name)
    || a.item_id - b.item_id
}

function sortCraftLines(lines: CraftLine[]): CraftLine[] {
  return [...lines].sort(compareCraftLines)
}

function mergeCraftLines(kind: string, lines: CraftLine[]): CraftLine[] {
  const merged = new Map<number, CraftLine>()
  lines.forEach((line) => {
    const existing = merged.get(line.item_id)
    if (!existing) {
      merged.set(line.item_id, { ...line, line_key: `${kind}:${line.item_id}` })
      return
    }
    existing.quantity += line.quantity
  })
  return Array.from(merged.values())
}

function addQuest(quest: QuestInfo): boolean {
  if (selectedQuestIds.value.has(quest.questId)) {
    status.value = `Déjà dans la liste : ${quest.name}`
    return false
  }
  selectedQuests.value = [...selectedQuests.value, quest]
  questQuery.value = ''
  questSearchOpen.value = false
  status.value = `Ajouté : ${quest.name}`
  return true
}

function addQuests(quests: QuestInfo[], sourceLabel: string): void {
  const existing = new Set(selectedQuests.value.map((quest) => quest.questId))
  const additions = quests.filter((quest) => !existing.has(quest.questId))
  selectedQuests.value = [...selectedQuests.value, ...additions]
  questQuery.value = ''
  questSearchOpen.value = false
  status.value = additions.length
    ? `${additions.length} quêtes ajoutées depuis ${sourceLabel}`
    : `Toutes les quêtes de ${sourceLabel} sont déjà dans la liste`
}

function startAchievementChoice(
  achievement: AchievementInfo,
  queuedAchievements: AchievementInfo[] = [],
  inheritedChoices: Record<number, string> = {},
): void {
  if (!data.value) return
  const requiredRules = achievementChoiceRulesFor(data.value, achievement.achievementId, inheritedChoices)
  if (!requiredRules.length) {
    addQuests(expandAchievementToQuests(data.value, achievement.achievementId, inheritedChoices), achievement.name)
    const nextAchievement = queuedAchievements[0]
    if (nextAchievement) startAchievementChoice(nextAchievement, queuedAchievements.slice(1), inheritedChoices)
    return
  }

  pendingAchievement.value = achievement
  pendingAchievementQueue.value = queuedAchievements
  pendingChoiceRules.value = requiredRules
  pendingChoiceValues.value = { ...inheritedChoices }
  const queuedSuffix = queuedAchievements.length ? ` (+${queuedAchievements.length} succès en attente)` : ''
  status.value = `Choix requis pour ${achievement.name}${queuedSuffix}`
}

function addAchievement(achievement: AchievementInfo): void {
  if (!data.value) return
  startAchievementChoice(achievement)
}

function addSearchResult(result: SearchResult): void {
  if (result.kind === 'quest') {
    addQuest(result)
    return
  }
  addAchievement(result)
}

function addFirstSearchResult(): void {
  const first = searchResults.value[0]
  if (first) addSearchResult(first)
}

function searchResultSelected(result: SearchResult): boolean {
  if (result.kind === 'quest') return selectedQuestIds.value.has(result.questId)
  if (!data.value) return false
  const quests = expandAchievementToQuests(data.value, result.achievementId)
  return quests.length > 0 && quests.every((quest) => selectedQuestIds.value.has(quest.questId))
}

function searchResultMeta(result: SearchResult): string {
  if (result.kind === 'quest') return `Quête · niv. ${result.levelMin} · ${result.categoryName || 'Sans catégorie'}`
  const questCount = result.needQuests.length
  const achievementCount = result.needAchievements.length
  const parts = [`Succès · ${result.points} pts`]
  if (questCount) parts.push(`${questCount} quêtes`)
  if (achievementCount) parts.push(`${achievementCount} succès`)
  if (result.categoryName) parts.push(result.categoryName)
  return parts.join(' · ')
}

function selectAchievementOption(option: AchievementChoiceOption): void {
  const rule = activeChoiceRule.value
  if (!rule || !pendingAchievement.value || !data.value) return

  const nextChoices = {
    ...pendingChoiceValues.value,
    [rule.achievementId]: option.key,
  }
  pendingChoiceValues.value = nextChoices

  const remainingRules = achievementChoiceRulesFor(data.value, pendingAchievement.value.achievementId, nextChoices)
  if (remainingRules.length) {
    pendingChoiceRules.value = remainingRules
    return
  }

  const achievement = pendingAchievement.value
  const nextAchievement = pendingAchievementQueue.value[0]
  const remainingQueuedAchievements = pendingAchievementQueue.value.slice(1)
  pendingAchievement.value = null
  pendingAchievementQueue.value = []
  pendingChoiceRules.value = []
  pendingChoiceValues.value = {}
  addQuests(expandAchievementToQuests(data.value, achievement.achievementId, nextChoices), achievement.name)
  if (nextAchievement) startAchievementChoice(nextAchievement, remainingQueuedAchievements, nextChoices)
}

function cancelAchievementChoice(): void {
  pendingAchievement.value = null
  pendingAchievementQueue.value = []
  pendingChoiceRules.value = []
  pendingChoiceValues.value = {}
  status.value = 'Ajout du succès annulé'
}

function removeQuest(questId: number): void {
  selectedQuests.value = selectedQuests.value.filter((quest) => quest.questId !== questId)
  status.value = 'Quête retirée'
}

function clearQuests(): void {
  selectedQuests.value = []
  currentEntries.value = []
  currentAlternativeGroups.value = []
  checkedItemIds.value = new Set()
  ownedQuantities.value = {}
  selectedAlternativeOptionKeys.value = {}
  craftPlan.value = null
  craftCheckedKeys.value = new Set()
  craftOpen.value = false
  choiceOpen.value = false
  status.value = 'Liste vidée'
}

async function parseClipboard(): Promise<void> {
  if (!data.value) return
  try {
    let text = ''
    if ('__TAURI_INTERNALS__' in window) {
      const { invoke } = await import('@tauri-apps/api/core')
      text = await invoke<string>('read_clipboard')
    } else {
      text = await navigator.clipboard.readText()
    }
    const { found, missed } = parseClipboardQuests(data.value, text)
    const existing = new Set(selectedQuests.value.map((quest) => quest.questId))
    const parsedQuests = found.filter((result): result is { kind: 'quest' } & QuestInfo => result.kind === 'quest')
    const parsedAchievements = found.filter((result): result is AchievementInfo => result.kind === 'achievement')
    const additions: QuestInfo[] = []
    const choiceAchievements: AchievementInfo[] = []

    parsedQuests.forEach((quest) => {
      if (existing.has(quest.questId)) return
      additions.push(quest)
      existing.add(quest.questId)
    })

    parsedAchievements.forEach((achievement) => {
      const requiredRules = achievementChoiceRulesFor(data.value!, achievement.achievementId)
      if (requiredRules.length) {
        choiceAchievements.push(achievement)
        return
      }

      expandAchievementToQuests(data.value!, achievement.achievementId).forEach((quest) => {
        if (existing.has(quest.questId)) return
        additions.push(quest)
        existing.add(quest.questId)
      })
    })

    selectedQuests.value = [...selectedQuests.value, ...additions]
    questQuery.value = ''

    if (choiceAchievements.length) {
      if (activeChoiceRule.value) {
        pendingAchievementQueue.value = [...pendingAchievementQueue.value, ...choiceAchievements]
      } else {
        startAchievementChoice(choiceAchievements[0], choiceAchievements.slice(1))
      }
      return
    }

    const sourceSummary = parsedAchievements.length
      ? `${additions.length} quêtes ajoutées depuis ${parsedQuests.length} quête(s) et ${parsedAchievements.length} succès`
      : `${additions.length} quêtes ajoutées depuis le presse-papier`
    status.value = missed.length ? `${sourceSummary}, ${missed.length} lignes ignorées` : sourceSummary
  } catch {
    status.value = 'Lecture du presse-papier indisponible'
  }
}

async function computeItems(): Promise<void> {
  if (!data.value || !selectedQuests.value.length) {
    currentEntries.value = []
    currentAlternativeGroups.value = []
    checkedItemIds.value = new Set()
    ownedQuantities.value = {}
    selectedAlternativeOptionKeys.value = {}
    craftPlan.value = null
    craftCheckedKeys.value = new Set()
    craftOpen.value = false
    choiceOpen.value = false
    status.value = data.value ? 'Ajoute au moins une quête' : 'Chargement des données locales...'
    return
  }
  loading.value = true
  try {
    currentEntries.value = buildBaseEntries(data.value, selectedQuests.value)
    currentAlternativeGroups.value = buildAlternativeGroups(data.value, selectedQuests.value)
    checkedItemIds.value = new Set()
    ownedQuantities.value = {}
    selectedAlternativeOptionKeys.value = {}
    craftPlan.value = null
    craftCheckedKeys.value = new Set()
    craftOpen.value = false
    choiceOpen.value = currentAlternativeGroups.value.length > 0
    status.value = `${currentEntries.value.length} items et ${currentAlternativeGroups.value.length} choix agrégés depuis ${selectedQuests.value.length} quêtes`
  } catch (error) {
    status.value = error instanceof Error ? `Erreur items : ${error.message}` : 'Erreur items'
  } finally {
    loading.value = false
  }
}

async function prepareCraftPlan(): Promise<void> {
  if (!data.value) return
  if (unresolvedAlternativeGroups.value.length) {
    const names = unresolvedAlternativeGroups.value.slice(0, 3).map((group) => group.label).join(', ')
    const suffix = unresolvedAlternativeGroups.value.length > 3 ? ` et ${unresolvedAlternativeGroups.value.length - 3} autre(s)` : ''
    status.value = `Choisis une option pour ${names}${suffix} avant d'ouvrir le plan craft`
    craftOpen.value = false
    choiceOpen.value = true
    return
  }

  const craftEntries = remainingEntries.value
  if (!craftEntries.length) {
    status.value = 'Plan craft : aucun item non coché'
    return
  }
  loading.value = true
  try {
    craftPlan.value = buildCraftPlan(data.value, craftEntries)
    craftCheckedKeys.value = new Set()
    craftOpen.value = true
    choiceOpen.value = false
    const totalLines = displayedCraftLines.value.length
    status.value = `Plan craft prêt : ${totalLines} lignes`
  } catch (error) {
    status.value = error instanceof Error ? `Erreur plan craft : ${error.message}` : 'Erreur plan craft'
  } finally {
    loading.value = false
  }
}

async function toggleCraftPlan(): Promise<void> {
  if (craftPlan.value) {
    craftOpen.value = !craftOpen.value
    if (craftOpen.value) choiceOpen.value = false
    return
  }
  await prepareCraftPlan()
}

function toggleChoicePanel(): void {
  if (!currentAlternativeGroups.value.length) return
  choiceOpen.value = !choiceOpen.value
  if (choiceOpen.value) craftOpen.value = false
}

function craftRowState(line: CraftLine): { checked: boolean; covered: number; done: boolean; label: string } {
  const checked = craftLineProgress(line) >= line.quantity
  const covered = craftLineCovered(line)
  const progress = craftLineProgress(line)
  const label = progress > 0 && progress < line.quantity ? `${progress}/${line.quantity} x ${line.name}` : `${line.quantity} x ${line.name}`
  return { checked, covered, done: checked, label }
}

async function reloadData(): Promise<void> {
  if (catalogCheckRunning) return
  catalogCheckRunning = true
  loading.value = true
  status.value = 'Vérification de la base commune...'
  try {
    const lock = await readSharedSyncLock().catch(() => null)
    if (lock) {
      waitingForCatalog.value = true
      sharedCatalogMessage.value = externalSyncMessage(lock)
      status.value = sharedCatalogMessage.value
      return
    }

    if (!await isSharedCatalogAvailable()) {
      waitingForCatalog.value = true
      sharedCatalogMessage.value = 'Base commune indisponible. Lance DofusCompanion et laisse sa première synchronisation se terminer.'
      status.value = 'En attente de la base commune DofusCompanion...'
      return
    }

    const loadedData = await loadQuestPlannerData()
    if (!hasSharedCatalog(loadedData)) {
      waitingForCatalog.value = true
      sharedCatalogMessage.value = 'La base commune est incomplète. Lance DofusCompanion et laisse sa synchronisation se terminer.'
      status.value = 'Base commune incomplète; données locales conservées.'
      return
    }

    data.value = loadedData
    if (sharedCatalogPollTimer) {
      window.clearInterval(sharedCatalogPollTimer)
      sharedCatalogPollTimer = undefined
    }
    waitingForCatalog.value = false
    sharedCatalogMessage.value = ''
    await ensureVisibleCachedImageUrls()
    status.value = 'Données chargées : ' + formatQuantity(questCount.value) + ' quêtes, '
      + formatQuantity(achievementCount.value) + ' succès, '
      + formatQuantity(itemCount.value) + ' items, '
      + formatQuantity(recipeCount.value) + ' recettes'
    if (!isSmokeMode()) void checkLocalDataStatus()
  } catch (error) {
    waitingForCatalog.value = true
    sharedCatalogMessage.value = error instanceof Error ? error.message : 'Impossible de charger la base commune.'
    status.value = 'Données communes indisponibles; données locales conservées.'
  } finally {
    loading.value = false
    catalogCheckRunning = false
  }
}

function startSharedCatalogPolling(): void {
  if (sharedCatalogPollTimer) return
  sharedCatalogPollTimer = window.setInterval(() => {
    if (waitingForCatalog.value) void reloadData()
  }, 2000)
}

function externalSyncMessage(lock: SharedSyncLock): string {
  const phase = lock.phase ? ' (' + lock.phase + ')' : ''
  if (lock.phase === 'app-update') return 'DofusCompanion installe ou met à jour une application. QuestPlanner attend la fin de l’opération.'
  return lock.app + ' effectue une opération partagée' + phase + '. QuestPlanner attend la fin de l’opération.'
}

async function checkLocalDataStatus(): Promise<void> {
  if (!data.value) return
  try {
    const info = await checkQuestPlannerDataStatus(data.value)
    if (info.needsReview) {
      status.value = 'Écart de volume détecté pour les données de quêtes (' + info.missingLabels.join(', ')
        + '). La source de vérité n’étant pas définie pour chaque quête, aucun import automatique n’est lancé.'
      return
    }
    status.value = 'Données de quêtes chargées : ' + formatQuantity(info.localQuestTotal) + ' quêtes, '
      + formatQuantity(info.localAchievementTotal) + ' succès, '
      + formatQuantity(info.localQuestCategoryTotal) + ' catégories. Comparaison DofusDB : mêmes volumes.'
  } catch {
    status.value = 'Données chargées : ' + formatQuantity(questCount.value) + ' quêtes, '
      + formatQuantity(achievementCount.value) + ' succès, '
      + formatQuantity(itemCount.value) + ' items, '
      + formatQuantity(recipeCount.value) + ' recettes. Vérification DofusDB indisponible.'
  }
}

function applyTheme(mode: 'dark' | 'light'): void {
  themeMode.value = mode
  document.documentElement.dataset.theme = mode
  localStorage.setItem('questplanner-theme', mode)
}

function toggleTheme(): void {
  applyTheme(themeMode.value === 'dark' ? 'light' : 'dark')
}

function updateScrollableListClasses(): void {
  document.querySelectorAll<HTMLElement>('.quest-list, .item-list, .choice-list, .craft-list').forEach((list) => {
    const hasScroll = list.scrollHeight > list.clientHeight + 1
    list.classList.toggle('has-scroll', hasScroll)
  })
}

function scheduleScrollableListUpdate(): void {
  if (overflowUpdateFrame) window.cancelAnimationFrame(overflowUpdateFrame)
  void nextTick(() => {
    overflowUpdateFrame = window.requestAnimationFrame(() => {
      overflowUpdateFrame = undefined
      updateScrollableListClasses()
    })
  })
}

function scheduleComputeItems(): void {
  if (autoComputeTimer) window.clearTimeout(autoComputeTimer)
  autoComputeTimer = window.setTimeout(() => {
    autoComputeTimer = undefined
    void computeItems()
  }, 120)
}

watch(
  () => selectedQuests.value.map((quest) => quest.questId).join(','),
  () => {
    if (!data.value) return
    scheduleComputeItems()
  },
)

watch(
  [
    () => selectedQuests.value.length,
    () => displayedEntries.value.length,
    () => currentAlternativeGroups.value.length,
    () => displayedCraftLines.value.length,
    () => craftOpen.value,
    () => choiceOpen.value,
  ],
  scheduleScrollableListUpdate,
  { flush: 'post' },
)

watch(
  () => visibleImageIds().join(','),
  () => {
    void ensureVisibleCachedImageUrls()
  },
  { flush: 'post' },
)

onMounted(async () => {
  window.addEventListener('wheel', handleOwnedInputWheel, { capture: true, passive: false })
  const savedTheme = localStorage.getItem('questplanner-theme')
  applyTheme(savedTheme === 'light' ? 'light' : 'dark')
  await reloadData()
  if (waitingForCatalog.value) startSharedCatalogPolling()
  scheduleScrollableListUpdate()
})

onBeforeUnmount(() => {
  window.removeEventListener('wheel', handleOwnedInputWheel, { capture: true })
  if (sharedCatalogPollTimer) window.clearInterval(sharedCatalogPollTimer)
})
</script>

<template>
  <main class="planner-app" @click="questSearchOpen = false">
    <header class="planner-header">
      <div class="brand-block"><span class="brand-mark material-icons" aria-hidden="true">explore</span><div><p class="brand-eyebrow">DOFUS COMPANION</p><h1>QuestPlanner</h1></div></div>
      <p class="status-line" role="status" aria-live="polite">{{ status }}</p>
      <nav class="header-actions" aria-label="Actions de QuestPlanner">
        <DcAction variant="text" @click="toggleTheme"><span class="material-icons" aria-hidden="true">{{ themeMode === 'dark' ? 'light_mode' : 'dark_mode' }}</span><span>{{ themeMode === 'dark' ? 'Mode clair' : 'Mode sombre' }}</span></DcAction>
        <DcAction variant="text" @click.stop="parseClipboard"><span class="material-icons" aria-hidden="true">content_paste</span><span>Coller une liste</span></DcAction>
        <DcAction variant="icon" tone="destructive" aria-label="Vider les quêtes" title="Vider la sélection" @click.stop="clearQuests"><span class="material-icons" aria-hidden="true">delete_sweep</span></DcAction>
      </nav>
    </header>

    <section v-if="waitingForCatalog" class="status-card" role="status" aria-live="polite"><span class="material-icons" aria-hidden="true">storage</span><div><strong>Base commune indisponible</strong><p>{{ sharedCatalogMessage }}</p><p>QuestPlanner conserve ses données curatées et ne lance pas l’import des quêtes.</p></div></section>

    <section class="planner-workspace" :class="{ 'choice-open': choiceOpen, 'craft-open': craftOpen && !!craftPlan }">
      <DcFrostPanel as="aside" class="workspace-panel quest-sidebar" :style="{ '--dc-surface-radius': 'var(--dc-radius-envelope)' }">
        <header class="panel-heading"><div><p class="section-eyebrow">JOURNAL</p><h2>Quêtes</h2></div><span class="count-badge">{{ formatQuantity(selectedQuests.length) }}</span></header>
        <div class="search-controls" @click.stop><label class="field-label" for="quest-search">Rechercher une quête ou un succès</label><DcField id="quest-search" v-model="questQuery" variant="search" placeholder="Nom de quête ou de succès…" :disabled="loading" @focus="questSearchOpen = true" @update:model-value="questSearchOpen = true" @keyup.enter="addFirstSearchResult" /></div>
        <div v-if="showSearchResults" class="results-panel"><p class="list-heading">Résultats · {{ formatQuantity(searchResults.length) }}</p>
          <DcScrollArea label="Résultats des quêtes et succès" :gap="8" class="results-scroll">
            <DcItemAction v-for="result in searchResults" :key="`${result.kind}:${result.kind === 'quest' ? result.questId : result.achievementId}`" class="result-row" :class="{ selected: searchResultSelected(result) }" :disabled="loading" @click="addSearchResult(result)">
              <template #media><span class="material-icons" aria-hidden="true">{{ result.kind === 'quest' ? 'assignment' : 'emoji_events' }}</span></template>
              {{ result.name }}
              <template #metadata>{{ searchResultMeta(result) }}</template>
              <template #trailing><span class="material-icons" aria-hidden="true">add</span></template>
            </DcItemAction>
          </DcScrollArea>
        </div>
        <div class="selected-heading"><h3>Quêtes sélectionnées</h3><span>{{ formatQuantity(selectedQuests.length) }}</span></div>
        <DcScrollArea label="Liste des quêtes sélectionnées" :gap="8" class="quest-list">
          <p v-if="!selectedQuests.length" class="empty-state">Ajoute une quête, un succès ou colle une liste.</p>
          <article v-for="quest in selectedQuests" :key="quest.questId" class="selected-row quest-row">
            <DcItemAction class="quest-identity" @click="openDofusDb('quest', quest.questId)"><template #media><span class="material-icons" aria-hidden="true">assignment</span></template>{{ quest.name }}<template #metadata>niv. {{ quest.levelMin }} · {{ quest.categoryName || 'Sans catégorie' }}</template></DcItemAction>
            <DcAction tone="destructive" aria-label="Retirer cette quête" title="Retirer cette quête" @click="removeQuest(quest.questId)"><span class="material-icons" aria-hidden="true">close</span></DcAction>
          </article>
        </DcScrollArea>
      </DcFrostPanel>

      <section class="category-board" aria-label="Objectifs de quêtes">
        <header class="board-heading"><div><p class="section-eyebrow">PROGRESSION</p><h2>Objets à récupérer</h2></div>
          <div class="board-actions"><DcAction variant="text" :disabled="!currentAlternativeGroups.length" :aria-expanded="choiceOpen" @click="toggleChoicePanel"><span class="material-icons" aria-hidden="true">swap_horiz</span><span>Choix · {{ formatQuantity(unresolvedAlternativeGroups.length) }}</span></DcAction><DcAction variant="text" :disabled="!craftTargetCount || loading" :aria-expanded="craftOpen" @click="toggleCraftPlan"><span class="material-icons" aria-hidden="true">construction</span><span>Craft · {{ formatQuantity(craftTargetCount) }}</span></DcAction></div>
        </header>
        <div class="category-grid">
          <DcFrostPanel v-for="category in CATEGORIES" :key="category" as="section" class="category-panel" :style="{ '--quantity-total-width': quantityTotalWidth(category), '--owned-input-width': quantityInputWidth(category), '--dc-surface-radius': 'var(--dc-radius-envelope)' }">
            <header class="category-heading"><h3>{{ categoryTitle(category) }}</h3><span class="count-badge">{{ categoryProgress(category) }}</span></header>
            <DcScrollArea v-if="groupedEntries[category].length" :label="categoryTitle(category)" :gap="8" class="item-list">
              <article v-for="entry in groupedEntries[category]" :key="entry.item_id" class="item-row" :data-item-id="entry.item_id" :class="{ done: isEntryDone(entry) }">
                <DcCheckControl :model-value="isEntryDone(entry)" :aria-label="`Objectif atteint : ${entry.name}`" @update:model-value="setItemChecked(entry.item_id, $event)" />
                <div class="quantity-control"><DcField class="owned-input" type="number" variant="text" min="0" :max="entry.quantity" :model-value="entryOwned(entry)" aria-label="Quantité possédée" data-wheel-kind="entry" :data-item-id="entry.item_id" @change="changeEntryOwned(entry, Number(($event.target as HTMLInputElement).value))" /><span class="quantity-total">/ {{ formatQuantity(entry.quantity) }}</span></div>
                <DcItemAction class="item-identity" @click="openDofusDb('object', entry.item_id)"><template #media><img v-if="imageUrl(entry.image_path, entry.item_id)" :src="imageUrl(entry.image_path, entry.item_id)" alt=""><span v-else class="image-fallback">{{ entry.name.slice(0, 1) }}</span></template>{{ entry.name }}<template #metadata>{{ entryMeta(entry) }}</template></DcItemAction>
              </article>
            </DcScrollArea>
            <p v-else class="empty-state">Aucun objectif dans cette catégorie.</p>
          </DcFrostPanel>
        </div>
      </section>

      <DcFrostPanel v-if="choiceOpen" as="aside" class="workspace-panel detail-panel choice-panel" :style="{ '--dc-surface-radius': 'var(--dc-radius-envelope)' }">
        <header class="panel-heading"><div><p class="section-eyebrow">ALTERNATIVES</p><h2>Items à choisir</h2></div><div class="panel-heading-actions"><span class="count-badge">{{ formatQuantity(choiceResolvedCount) }}/{{ formatQuantity(choiceTotalCount) }}</span><DcAction aria-label="Fermer les alternatives" @click="choiceOpen = false"><span class="material-icons" aria-hidden="true">close</span></DcAction></div></header>
        <div class="detail-sections">
          <section v-for="category in CATEGORIES" :key="category" class="detail-section"><header class="category-heading"><h3>{{ categoryTitle(category) }}</h3><span>{{ choicePanelProgress(category) }}</span></header>
            <DcScrollArea :label="`${categoryTitle(category)} : choix possibles`" :gap="8" class="choice-list"><p v-if="!groupedAlternativeGroups[category].length" class="empty-state">Aucun choix.</p>
              <article v-for="group in groupedAlternativeGroups[category]" :key="group.group_key" class="alternative-row" :class="{ done: isAlternativeGroupResolved(group) }"><p class="alternative-source">{{ group.source_quests.join(', ') }}</p>
                <div v-for="(option, optionIndex) in group.options" :key="option.option_key" class="alternative-option" :class="{ selected: isAlternativeOptionSelected(group, option.option_key) }">
                  <p v-if="optionIndex > 0" class="alternative-separator">ou</p>
                  <DcAction variant="text" :aria-pressed="isAlternativeOptionSelected(group, option.option_key)" @click="selectAlternativeOption(group.group_key, option.option_key)"><span class="material-icons" aria-hidden="true">{{ isAlternativeOptionSelected(group, option.option_key) ? 'radio_button_checked' : 'radio_button_unchecked' }}</span><span>{{ optionIndex === 0 ? 'Option' : 'Alternative' }} {{ optionIndex + 1 }}</span></DcAction>
                  <DcItemAction v-for="item in option.items" :key="`${option.option_key}:${item.item_id}`" class="alternative-item" @click="openDofusDb('object', item.item_id)"><template #media><img v-if="imageUrl(item.image_path, item.item_id)" :src="imageUrl(item.image_path, item.item_id)" alt=""><span v-else class="image-fallback">{{ item.name.slice(0, 1) }}</span></template>{{ formatQuantity(item.quantity) }} × {{ item.name }}<template #metadata>{{ alternativeItemMeta(item) }}</template></DcItemAction>
                </div>
              </article>
            </DcScrollArea>
          </section>
        </div>
      </DcFrostPanel>

      <DcFrostPanel v-if="craftOpen && craftPlan" as="aside" class="workspace-panel detail-panel craft-panel" :style="{ '--dc-surface-radius': 'var(--dc-radius-envelope)' }">
        <header class="panel-heading"><div><p class="section-eyebrow">FABRICATION</p><h2>Plan de craft</h2></div><div class="panel-heading-actions"><span class="count-badge">{{ formatQuantity(craftCheckedCount) }}/{{ formatQuantity(displayedCraftLines.length) }}</span><DcAction aria-label="Fermer le plan" @click="craftOpen = false"><span class="material-icons" aria-hidden="true">close</span></DcAction></div></header>
        <div v-if="craftPanels.length" class="detail-sections">
          <section v-for="section in craftPanels" :key="section.key" class="detail-section craft-section" :style="{ '--quantity-total-width': craftQuantityTotalWidth(section.lines), '--owned-input-width': craftQuantityInputWidth(section.lines) }"><header class="category-heading"><h3>{{ section.title }}</h3><span>{{ craftPanelProgress(section) }}</span></header>
            <DcScrollArea :label="section.title" :gap="8" class="craft-list"><p v-if="!section.lines.length" class="empty-state">Aucun item.</p>
              <article v-for="line in section.lines" :key="line.line_key" class="craft-row" :data-item-id="line.item_id" :data-craft-line-key="line.line_key" :data-progress="craftLineProgress(line)" :data-quantity="line.quantity" :class="{ done: craftRowState(line).done }">
                <DcCheckControl :model-value="craftLineChecked(line)" :aria-label="`Ligne de craft terminée : ${line.name}`" @update:model-value="setCraftChecked(line, $event)" />
                <div class="quantity-control"><DcField class="owned-input" type="number" variant="text" min="0" :max="line.quantity" :model-value="craftLineProgress(line)" aria-label="Quantité validée" data-wheel-kind="craft" :data-line-key="line.line_key" @change="changeCraftOwned(line, Number(($event.target as HTMLInputElement).value))" /><span class="quantity-total">/ {{ formatQuantity(line.quantity) }}</span></div>
                <DcItemAction class="item-identity" @click="openDofusDb('object', line.item_id)"><template #media><img v-if="imageUrl(line.image_path, line.item_id)" :src="imageUrl(line.image_path, line.item_id)" alt=""><span v-else class="image-fallback">{{ line.name.slice(0, 1) }}</span></template>{{ line.name }}<template #metadata>{{ craftMeta(line) }}</template></DcItemAction>
              </article>
            </DcScrollArea>
          </section>
        </div>
        <p v-else class="empty-state">Aucune ligne de craft.</p>
      </DcFrostPanel>
    </section>

    <div v-if="activeChoiceRule" class="modal-layer" role="presentation">
      <DcFrostOverlay class="choice-dialog" role="dialog" aria-modal="true" aria-labelledby="achievement-choice-title" :style="{ '--dc-surface-radius': 'var(--dc-radius-envelope)' }">
        <header class="dialog-heading"><div><p class="section-eyebrow">CHOIX REQUIS</p><h2 id="achievement-choice-title">{{ activeChoiceRule.title }}</h2></div><DcAction aria-label="Fermer" @click="cancelAchievementChoice"><span class="material-icons" aria-hidden="true">close</span></DcAction></header>
        <p>{{ activeChoiceRule.subtitle }}</p>
        <DcScrollArea label="Choix de succès" :gap="8" class="achievement-options"><DcItemAction v-for="option in activeChoiceRule.options" :key="option.key" class="achievement-option" @click="selectAchievementOption(option)"><template #media><img v-if="imageUrl(option.icon)" :src="imageUrl(option.icon)" alt=""><span v-else class="material-icons" aria-hidden="true">{{ option.materialIcon || 'route' }}</span></template>{{ option.label }}<template #metadata>{{ option.description }} · {{ option.questIds.length > 1 ? `${option.questIds.length} quêtes` : '1 quête' }}</template><template #trailing><span class="material-icons" aria-hidden="true">arrow_forward</span></template></DcItemAction></DcScrollArea>
      </DcFrostOverlay>
    </div>
  </main>
</template>
