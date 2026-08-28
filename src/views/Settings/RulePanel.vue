<template>
  <div class="rule-panel">
    <div class="toolbar">
      <n-input v-model:value="keyword" clearable size="small" placeholder="搜索分组或频道" class="search-input" />
      <n-button size="small" @click="addGroup">添加分组</n-button>
      <n-button size="small" quaternary @click="loadDefaults">重新载入默认</n-button>
      <n-button size="small" quaternary :disabled="!isCustom" @click="resetToDefault">恢复默认</n-button>
      <span class="count-tip">
        {{ displayGroups.length }} 个分组 · {{ totalChannels }} 条频道
        <span v-if="!isCustom" class="badge">内置默认</span>
        <span v-else class="badge custom">已自定义</span>
      </span>
      <n-button type="primary" size="small" :loading="saving" @click="save">保存</n-button>
    </div>

    <n-spin :show="loading" class="rule-spin">
      <n-empty v-if="displayGroups.length === 0" description="暂无分组，点击「添加分组」或「载入默认」" />
      <div v-else class="rule-layout">
        <aside class="group-nav" :class="{ 'is-dragging': dragging, 'can-reorder': canReorder }">
          <!-- SortableJS / vuedraggable：任意分组可拖，不依赖是否选中 -->
          <draggable
            v-if="canReorder"
            v-model="groups"
            item-key="id"
            class="group-nav-list"
            handle=".group-nav-item"
            draggable=".group-nav-item"
            :animation="180"
            :delay="0"
            :delay-on-touch-only="true"
            :force-fallback="true"
            :fallback-tolerance="3"
            ghost-class="group-nav-ghost"
            chosen-class="group-nav-chosen"
            drag-class="group-nav-drag"
            @choose="onDragChoose"
            @start="onDragStart"
            @end="onDragEnd"
          >
            <template #item="{ element }">
              <div
                class="group-nav-item"
                :class="{ active: activeGroupId === element.id }"
                @click="onGroupClick(element)"
              >
                <span class="group-nav-name">{{ element.name.trim() || '未命名分组' }}</span>
                <span v-if="channelCount(element) > 0" class="group-nav-count">{{ channelCount(element) }}</span>
              </div>
            </template>
          </draggable>
          <div v-else class="group-nav-list">
            <div
              v-for="group in displayGroups"
              :key="group.id"
              class="group-nav-item"
              :class="{ active: activeGroupId === group.id }"
              @click="activeGroupId = group.id"
            >
              <span class="group-nav-name">{{ group.name.trim() || '未命名分组' }}</span>
              <span v-if="channelCount(group) > 0" class="group-nav-count">{{ channelCount(group) }}</span>
            </div>
          </div>
        </aside>

        <main v-if="activeGroup" class="group-content">
          <div class="group-meta">
            <span class="field-label">分组名称</span>
            <n-input
              v-model:value="activeGroup.name"
              placeholder="如 央视频道"
              class="group-name-input"
            />
            <span class="channel-count">{{ channelCount(activeGroup) }} 个频道</span>
            <n-button text type="error" @click="removeGroup(activeGroup)">删除分组</n-button>
          </div>
          <div class="channel-editor">
            <span class="field-label">规范名称</span>
            <n-input
              v-model:value="activeGroup.channelsText"
              type="textarea"
              class="channel-textarea"
              placeholder="每行一个，例如：&#10;CCTV-1综合&#10;CCTV-2财经"
              spellcheck="false"
            />
          </div>
        </main>
      </div>
    </n-spin>

    <n-modal
      v-model:show="removeDialogShow"
      preset="card"
      title="确认删除分组"
      :mask-closable="false"
      style="width: 420px"
    >
      <p class="remove-dialog-content">{{ removeDialogContent }}</p>
      <template #footer>
        <n-space justify="end">
          <n-button @click="cancelRemoveGroup">取消</n-button>
          <n-button type="warning" @click="confirmRemoveGroup">删除</n-button>
        </n-space>
      </template>
    </n-modal>
  </div>
</template>

<script lang="ts" setup>
import { message } from '@/utils/data'
import { getAIRule, getDefaultAIRule, hasCustomAIRule, resetAIRule, saveAIRule } from '@/api/native'
import {
  createGroupEdit,
  editsToGroups,
  groupsToEdits,
  parseChannelNames,
  type GroupEdit,
} from '@/utils/promptConfig'
import draggable from 'vuedraggable'

const loading = ref(false)
const saving = ref(false)
const keyword = ref('')
const groups = ref<GroupEdit[]>([])
const activeGroupId = ref<number | null>(null)
const isCustom = ref(false)
const dragging = ref(false)
const removeDialogShow = ref(false)
const removeTargetId = ref<number | null>(null)
const removeDialogContent = ref('')
let dragMoved = false

const canReorder = computed(() => !keyword.value.trim())

const displayGroups = computed(() => {
  const kw = keyword.value.trim().toLowerCase()
  if (!kw) return groups.value
  return groups.value.filter(
    (g) => g.name.toLowerCase().includes(kw) || g.channelsText.toLowerCase().includes(kw),
  )
})

const activeGroup = computed(() =>
  displayGroups.value.find((g) => g.id === activeGroupId.value) ?? null,
)

const totalChannels = computed(() =>
  groups.value.reduce((sum, g) => sum + channelCount(g), 0),
)

watch(displayGroups, (list) => {
  if (list.length === 0) {
    activeGroupId.value = null
    return
  }
  if (!list.some((g) => g.id === activeGroupId.value)) {
    activeGroupId.value = list[0].id
  }
})

onMounted(async () => {
  loading.value = true
  try {
    const [rule, custom] = await Promise.all([getAIRule(), hasCustomAIRule()])
    isCustom.value = !!custom
    groups.value = groupsToEdits(rule?.groups || [])
    if (groups.value.length) activeGroupId.value = groups.value[0].id
  } catch (err: any) {
    message.warning(err?.message || '加载规则失败')
  } finally {
    loading.value = false
  }
})

onUnmounted(() => {
  document.body.classList.remove('rule-group-dragging')
})

function channelCount(group: GroupEdit) {
  return parseChannelNames(group.channelsText).length
}

function clearTextSelection() {
  const sel = window.getSelection?.()
  sel?.removeAllRanges()
}

function onDragChoose() {
  dragMoved = false
  clearTextSelection()
}

function onDragStart() {
  dragging.value = true
  dragMoved = true
  clearTextSelection()
  document.body.classList.add('rule-group-dragging')
}

function onDragEnd(evt: { oldIndex?: number | null; newIndex?: number | null }) {
  dragging.value = false
  document.body.classList.remove('rule-group-dragging')
  clearTextSelection()
  const index = evt.newIndex ?? evt.oldIndex
  if (index != null) {
    const id = groups.value[index]?.id
    if (id != null) activeGroupId.value = id
  }
  setTimeout(() => {
    dragMoved = false
  }, 0)
}

function onGroupClick(group: GroupEdit) {
  if (dragging.value || dragMoved) return
  activeGroupId.value = group.id
}

function addGroup() {
  const edit = createGroupEdit({ name: '', channels: [] })
  groups.value.push(edit)
  activeGroupId.value = edit.id
}

async function loadDefaults() {
  loading.value = true
  try {
    const rule = await getDefaultAIRule()
    groups.value = groupsToEdits(rule?.groups || [])
    activeGroupId.value = groups.value[0]?.id ?? null
    message.success('已载入内置默认对照表（需点击保存才会覆盖自定义）')
  } catch (err: any) {
    message.error(err?.message || '载入默认失败')
  } finally {
    loading.value = false
  }
}

async function resetToDefault() {
  loading.value = true
  try {
    await resetAIRule()
    const rule = await getAIRule()
    isCustom.value = false
    groups.value = groupsToEdits(rule?.groups || [])
    activeGroupId.value = groups.value[0]?.id ?? null
    message.success('已恢复为内置默认规则')
  } catch (err: any) {
    message.error(err?.message || '恢复失败')
  } finally {
    loading.value = false
  }
}

function removeGroup(group: GroupEdit) {
  const name = group.name.trim() || '未命名分组'
  const count = channelCount(group)
  removeTargetId.value = group.id
  removeDialogContent.value = count > 0
    ? `确定删除分组「${name}」及其 ${count} 个频道吗？删除后需点击保存才会生效。`
    : `确定删除分组「${name}」吗？删除后需点击保存才会生效。`
  removeDialogShow.value = true
}

function cancelRemoveGroup() {
  removeDialogShow.value = false
  removeTargetId.value = null
}

function confirmRemoveGroup() {
  const groupId = removeTargetId.value
  if (groupId == null) {
    removeDialogShow.value = false
    return
  }
  const target = groups.value.find((g) => g.id === groupId)
  const name = target?.name.trim() || '未命名分组'
  const next = groups.value.filter((g) => g.id !== groupId)
  groups.value = next
  if (activeGroupId.value === groupId) {
    activeGroupId.value = next[0]?.id ?? null
  }
  removeDialogShow.value = false
  removeTargetId.value = null
  message.success(`已移除分组「${name}」，请点击保存生效`)
}

async function save() {
  const payload = { groups: editsToGroups(groups.value) }
  if (payload.groups.length === 0) {
    message.warning('请至少保留一个分组和频道')
    return
  }
  saving.value = true
  try {
    await saveAIRule(payload)
    isCustom.value = true
    message.success('规则已保存')
  } catch (err: any) {
    message.error(err?.message || '保存失败')
  } finally {
    saving.value = false
  }
}
</script>

<style scoped>
.rule-panel {
  display: flex;
  flex-direction: column;
  gap: 12px;
  height: calc(100vh - 110px);
  max-height: calc(100vh - 110px);
  min-height: 0;
  box-sizing: border-box;
}

.tip {
  margin-bottom: 0;
  flex-shrink: 0;
}

.toolbar {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
  flex-shrink: 0;
}

.rule-spin {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.rule-spin :deep(.n-spin-container),
.rule-spin :deep(.n-spin-content) {
  flex: 1;
  min-height: 0;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.search-input {
  width: 200px;
}

.count-tip {
  color: #888;
  font-size: 13px;
  margin-right: auto;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.badge {
  font-size: 12px;
  padding: 1px 6px;
  border-radius: 4px;
  background: rgba(138, 43, 226, 0.2);
  color: #c9a0ff;
}

.badge.custom {
  background: rgba(0, 193, 60, 0.15);
  color: #6dce8a;
}

.rule-layout {
  display: flex;
  gap: 12px;
  flex: 1;
  min-height: 0;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  overflow: hidden;
}

.group-nav {
  width: 200px;
  flex-shrink: 0;
  height: 100%;
  max-height: 100%;
  overflow-x: hidden;
  overflow-y: auto;
  border-right: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(0, 0, 0, 0.15);
  -webkit-user-select: none;
  user-select: none;
}

.group-nav.is-dragging {
  cursor: grabbing;
}

.group-nav-list {
  min-height: 100%;
  -webkit-user-select: none;
  user-select: none;
}

.group-nav-item {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 10px 12px;
  box-sizing: border-box;
  color: inherit;
  cursor: pointer;
  text-align: left;
  -webkit-user-select: none;
  user-select: none;
}

.group-nav.can-reorder .group-nav-item {
  cursor: grab;
}

.group-nav-item:hover,
.group-nav-item.active {
  background: rgba(138, 43, 226, 0.18);
}

.group-nav-ghost {
  opacity: 0.35;
  background: rgba(138, 43, 226, 0.22);
}

.group-nav-chosen {
  background: rgba(138, 43, 226, 0.28);
}

.group-nav-drag {
  opacity: 0.95;
  cursor: grabbing !important;
  background: rgba(138, 43, 226, 0.35);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
  -webkit-user-select: none !important;
  user-select: none !important;
}

.group-nav-name {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  -webkit-user-select: none;
  user-select: none;
}

.group-nav-count {
  font-size: 12px;
  opacity: 0.7;
  -webkit-user-select: none;
  user-select: none;
}

.group-content {
  flex: 1;
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 0;
  min-height: 0;
  overflow: hidden;
}

.group-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.group-name-input {
  width: 220px;
}

.channel-editor {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

.channel-textarea {
  flex: 1;
  min-height: 0;
  height: 100%;
}

.channel-textarea :deep(.n-input),
.channel-textarea :deep(.n-input-wrapper) {
  height: 100%;
}

.channel-textarea :deep(textarea) {
  height: 100% !important;
  max-height: 100% !important;
  resize: none;
  overflow-y: auto !important;
}

.field-label {
  font-size: 13px;
  opacity: 0.8;
  flex-shrink: 0;
}

.channel-count {
  font-size: 12px;
  color: #888;
}

.remove-dialog-content {
  margin: 0;
  line-height: 1.6;
  opacity: 0.9;
}
</style>

<style>
/* Sortable fallback 拖影可能挂在 body 下，拖拽期间全局禁选 */
body.rule-group-dragging,
body.rule-group-dragging * {
  -webkit-user-select: none !important;
  user-select: none !important;
  cursor: grabbing !important;
}
</style>
