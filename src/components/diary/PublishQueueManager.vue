<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useUserStore } from '@/stores/user'
import { useDiaryStore } from '@/stores/diary'
import { globalTimeline } from '@/engine/Timeline'
import type { PublishQueue, PublishQueueItem, Diary } from '@/types'
import { DiaryState, STATE_NAMES, STATE_COLORS } from '@/types'

const emit = defineEmits<{
  close: []
}>()

const userStore = useUserStore()
const diaryStore = useDiaryStore()

const showCreateQueueModal = ref(false)
const showAddDiaryModal = ref(false)
const selectedQueueId = ref<string | null>(null)
const newQueueName = ref('')
const newQueueDescription = ref('')
const newQueueInterval = ref(100)
const enableInterval = ref(false)
const currentTime = ref(globalTimeline.getTime())

const queues = computed(() => diaryStore.currentUserPublishQueues)

const selectedQueue = computed<PublishQueue | undefined>(() => {
  if (!selectedQueueId.value) return undefined
  return diaryStore.getPublishQueueById(selectedQueueId.value)
})

const sortedItems = computed<PublishQueueItem[]>(() => {
  if (!selectedQueueId.value) return []
  return diaryStore.getSortedQueueItems(selectedQueueId.value)
})

const availableDiaries = computed<Diary[]>(() => {
  if (!userStore.currentUserId) return []
  return diaryStore.getDiariesAvailableForQueue(userStore.currentUserId)
})

const pendingCount = computed(() => {
  if (!selectedQueue.value) return 0
  return selectedQueue.value.items.filter(i => i.status === 'pending' || i.status === 'scheduled').length
})

const publishedCount = computed(() => {
  if (!selectedQueue.value) return 0
  return selectedQueue.value.items.filter(i => i.status === 'published').length
})

function formatTime(timestamp: number | null): string {
  if (timestamp === null) return '未设定'
  const diff = timestamp - currentTime.value
  if (diff <= 0) return '已到达'
  return `+${Math.floor(diff)} 单位`
}

function getDiaryById(diaryId: string): Diary | undefined {
  return diaryStore.getDiaryById(diaryId)
}

function getItemStatusText(item: PublishQueueItem): string {
  switch (item.status) {
    case 'pending': return '等待中'
    case 'scheduled': return '已排程'
    case 'published': return '已发布'
    case 'cancelled': return '已取消'
    default: return item.status
  }
}

function getItemStatusColor(item: PublishQueueItem): string {
  switch (item.status) {
    case 'pending': return '#94a3b8'
    case 'scheduled': return '#60a5fa'
    case 'published': return '#39ff14'
    case 'cancelled': return '#6b7280'
    default: return '#ffffff'
  }
}

function selectQueue(queueId: string) {
  selectedQueueId.value = queueId
}

function handleCreateQueue() {
  if (!userStore.currentUserId || !newQueueName.value.trim()) return
  
  diaryStore.createPublishQueue(
    userStore.currentUserId,
    newQueueName.value.trim(),
    newQueueDescription.value.trim() || null,
    enableInterval.value ? newQueueInterval.value : null
  )
  
  newQueueName.value = ''
  newQueueDescription.value = ''
  newQueueInterval.value = 100
  enableInterval.value = false
  showCreateQueueModal.value = false
}

function handleDeleteQueue(queueId: string) {
  if (!confirm('确定删除此发布队列吗？队列中的待发布日记将取消排程。')) return
  if (selectedQueueId.value === queueId) {
    selectedQueueId.value = null
  }
  diaryStore.deletePublishQueue(queueId)
}

function handleToggleQueueActive(queueId: string) {
  const queue = diaryStore.getPublishQueueById(queueId)
  if (!queue) return
  diaryStore.updatePublishQueue(queueId, { isActive: !queue.isActive })
}

function handleAddDiaryToQueue(diaryId: string) {
  if (!selectedQueueId.value || !selectedQueue.value) return
  
  const pendingItems = selectedQueue.value.items.filter(
    i => i.status !== 'published' && i.status !== 'cancelled'
  )
  
  if (selectedQueue.value.intervalBetweenItems && pendingItems.length === 0) {
    const initialTime = globalTimeline.getTime() + 50
    diaryStore.addDiaryToQueue(selectedQueueId.value, diaryId, initialTime)
  } else {
    diaryStore.addDiaryToQueue(selectedQueueId.value, diaryId)
  }
}

function handleRemoveFromQueue(diaryId: string) {
  if (!selectedQueueId.value) return
  diaryStore.removeDiaryFromQueue(selectedQueueId.value, diaryId)
}

function handleMoveUp(diaryId: string) {
  if (!selectedQueue.value) return
  const item = selectedQueue.value.items.find(i => i.diaryId === diaryId)
  if (!item || item.order === 0) return
  diaryStore.reorderQueueItem(selectedQueueId.value!, diaryId, item.order - 1)
}

function handleMoveDown(diaryId: string) {
  if (!selectedQueue.value) return
  const item = selectedQueue.value.items.find(i => i.diaryId === diaryId)
  if (!item) return
  const maxOrder = selectedQueue.value.items.length - 1
  if (item.order >= maxOrder) return
  diaryStore.reorderQueueItem(selectedQueueId.value!, diaryId, item.order + 1)
}

function handlePublishNow(diaryId: string) {
  if (!selectedQueueId.value) return
  if (!confirm('确定立即发布这篇日记吗？')) return
  diaryStore.publishQueueItemNow(selectedQueueId.value, diaryId)
}

function handleCancelItem(diaryId: string) {
  if (!selectedQueueId.value) return
  diaryStore.cancelQueueItem(selectedQueueId.value, diaryId)
}

function handleSetPublishTime(diaryId: string, offset: number) {
  if (!selectedQueueId.value) return
  const publishAt = globalTimeline.getTime() + offset
  diaryStore.setQueueItemPublishTime(selectedQueueId.value, diaryId, publishAt)
}

function clearPublishTime(diaryId: string) {
  if (!selectedQueueId.value) return
  diaryStore.setQueueItemPublishTime(selectedQueueId.value, diaryId, null)
}

let timeInterval: number | null = null

onMounted(() => {
  timeInterval = window.setInterval(() => {
    currentTime.value = globalTimeline.getTime()
  }, 500)
  
  if (queues.value.length > 0 && !selectedQueueId.value) {
    selectedQueueId.value = queues.value[0].id
  }
})

onUnmounted(() => {
  if (timeInterval) {
    clearInterval(timeInterval)
  }
})

watch(queues, (newQueues) => {
  if (newQueues.length > 0 && !selectedQueueId.value) {
    selectedQueueId.value = newQueues[0].id
  }
  if (selectedQueueId.value && !newQueues.find(q => q.id === selectedQueueId.value)) {
    selectedQueueId.value = newQueues.length > 0 ? newQueues[0].id : null
  }
})
</script>

<template>
  <div class="fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-4">
    <div class="bg-gray-900 rounded-lg border-2 border-blue-500 w-full max-w-6xl max-h-[90vh] overflow-hidden flex flex-col">
      <div class="p-4 border-b border-gray-700 flex items-center justify-between">
        <div>
          <h2 class="font-vt323 text-2xl text-blue-400 glow-text">
            📋 时段预约发布管理
          </h2>
          <p class="text-gray-400 font-vt323 text-sm mt-1">
            为多篇待发布日记排队设定时间，按顺序自动公开
          </p>
        </div>
        <button
          class="text-gray-400 hover:text-white text-2xl"
          @click="emit('close')"
        >
          ✕
        </button>
      </div>

      <div class="flex flex-1 overflow-hidden">
        <div class="w-72 border-r border-gray-700 overflow-y-auto bg-gray-900/50">
          <div class="p-3 border-b border-gray-700">
            <button
              class="w-full btn-pixel text-blue-400 border-blue-400 text-sm"
              @click="showCreateQueueModal = true"
            >
              ➕ 新建发布队列
            </button>
          </div>
          
          <div class="p-2">
            <div v-if="queues.length === 0" class="text-center py-8">
              <div class="text-4xl mb-2">📭</div>
              <p class="text-gray-500 font-vt323 text-sm">暂无发布队列</p>
            </div>
            
            <div v-else class="space-y-2">
              <div
                v-for="queue in queues"
                :key="queue.id"
                class="p-3 rounded cursor-pointer border-2 transition-all"
                :class="[
                  selectedQueueId === queue.id
                    ? 'bg-blue-500/10 border-blue-500'
                    : 'bg-gray-800/50 border-gray-700 hover:border-gray-500'
                ]"
                @click="selectQueue(queue.id)"
              >
                <div class="flex items-center justify-between mb-1">
                  <span class="font-vt323 text-white truncate flex-1">
                    {{ queue.name }}
                  </span>
                  <span
                    class="text-xs px-1.5 py-0.5 rounded font-vt323 ml-2"
                    :class="queue.isActive ? 'bg-green-500/20 text-green-400' : 'bg-gray-600/30 text-gray-400'"
                  >
                    {{ queue.isActive ? '▶ 运行' : '⏸ 暂停' }}
                  </span>
                </div>
                <div class="flex items-center gap-2 text-xs text-gray-400 font-vt323">
                  <span>📝 {{ queue.items.length }} 篇</span>
                  <span v-if="queue.intervalBetweenItems" class="text-blue-400">
                    间隔 +{{ queue.intervalBetweenItems }}
                  </span>
                </div>
                <div v-if="queue.description" class="text-xs text-gray-500 font-vt323 mt-1 truncate">
                  {{ queue.description }}
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="flex-1 overflow-y-auto">
          <div v-if="!selectedQueue" class="h-full flex items-center justify-center">
            <div class="text-center">
              <div class="text-6xl mb-4">📋</div>
              <p class="text-gray-500 font-vt323">选择或创建一个发布队列</p>
            </div>
          </div>

          <div v-else class="p-4 space-y-4">
            <div class="flex items-center justify-between flex-wrap gap-2">
              <div>
                <h3 class="font-vt323 text-xl text-white">
                  {{ selectedQueue.name }}
                </h3>
                <p v-if="selectedQueue.description" class="text-gray-400 font-vt323 text-sm">
                  {{ selectedQueue.description }}
                </p>
              </div>
              <div class="flex items-center gap-2">
                <span class="font-vt323 text-sm text-gray-400">
                  当前虚拟时间: <span class="text-blue-400">{{ Math.floor(currentTime) }}</span>
                </span>
                <button
                  class="btn-pixel text-sm"
                  :class="selectedQueue.isActive ? 'text-green-400 border-green-400' : 'text-gray-400 border-gray-600'"
                  @click="handleToggleQueueActive(selectedQueue.id)"
                >
                  {{ selectedQueue.isActive ? '⏸ 暂停队列' : '▶ 启动队列' }}
                </button>
                <button
                  class="btn-pixel text-sm text-blue-400 border-blue-400"
                  @click="showAddDiaryModal = true"
                >
                  ➕ 添加日记
                </button>
                <button
                  class="btn-pixel text-sm text-red-400 border-red-400"
                  @click="handleDeleteQueue(selectedQueue.id)"
                >
                  🗑️ 删除队列
                </button>
              </div>
            </div>

            <div class="grid grid-cols-3 gap-3">
              <div class="p-3 rounded bg-gray-800/50 border border-gray-700">
                <div class="font-vt323 text-2xl text-blue-400">{{ selectedQueue.items.length }}</div>
                <div class="text-gray-400 font-vt323 text-sm">总日记数</div>
              </div>
              <div class="p-3 rounded bg-gray-800/50 border border-gray-700">
                <div class="font-vt323 text-2xl text-diary-fresh">{{ pendingCount }}</div>
                <div class="text-gray-400 font-vt323 text-sm">待发布</div>
              </div>
              <div class="p-3 rounded bg-gray-800/50 border border-gray-700">
                <div class="font-vt323 text-2xl text-green-400">{{ publishedCount }}</div>
                <div class="text-gray-400 font-vt323 text-sm">已发布</div>
              </div>
            </div>

            <div class="p-3 rounded bg-blue-500/10 border border-blue-500/30">
              <p class="font-vt323 text-blue-400 text-sm">
                ⏱️ 自动排程间隔: 
                <span v-if="selectedQueue.intervalBetweenItems" class="text-white">
                  每篇日记间隔 +{{ selectedQueue.intervalBetweenItems }} 时间单位
                </span>
                <span v-else class="text-yellow-400">
                  未启用（建议在创建队列时设置间隔以自动排程）
                </span>
              </p>
              <p class="text-gray-400 font-vt323 text-xs mt-1">
                <span v-if="selectedQueue.intervalBetweenItems">
                  ✨ 调整排队顺序后，所有日记的发布时间会按新次序自动重新计算
                </span>
                <span v-else>
                  可在队列设置中启用自动间隔，或手动为每篇日记设置发布时间
                </span>
              </p>
            </div>

            <div class="ascii-divider">
              ----------------------------------------------------------------
            </div>

            <div v-if="sortedItems.length > 0" class="flex items-center justify-between text-xs font-vt323 text-gray-400 px-1">
              <span>📋 发布队列（从上到下按顺序发布）</span>
              <span v-if="selectedQueue.intervalBetweenItems" class="text-blue-400">
                🔄 排序后时间自动更新
              </span>
            </div>

            <div v-if="sortedItems.length === 0" class="text-center py-12">
              <div class="text-5xl mb-4">📝</div>
              <p class="text-gray-500 font-vt323 mb-4">队列为空</p>
              <button
                class="btn-pixel text-blue-400 border-blue-400"
                @click="showAddDiaryModal = true"
              >
                ➕ 添加第一篇日记
              </button>
            </div>

            <div v-else class="space-y-2">
              <div
                v-for="(item, index) in sortedItems"
                :key="item.id"
                class="p-3 rounded border-2 bg-gray-800/50 transition-all"
                :class="{
                  'border-gray-700': item.status === 'cancelled',
                  'border-green-500/30': item.status === 'published',
                  'border-blue-500/30': item.status === 'scheduled',
                  'border-gray-600': item.status === 'pending'
                }"
              >
                <div class="flex items-center gap-3">
                  <div class="flex flex-col items-center gap-1">
                    <div class="w-10 h-10 rounded bg-blue-500/20 border-2 border-blue-500 flex items-center justify-center">
                      <span class="font-vt323 text-xl text-blue-400">
                        {{ index + 1 }}
                      </span>
                    </div>
                    <div class="flex gap-1">
                      <button
                        class="w-8 h-7 flex items-center justify-center rounded text-sm font-vt323 transition-all"
                        :class="[
                          index === 0 || item.status === 'published' || item.status === 'cancelled'
                            ? 'bg-gray-800 text-gray-600 cursor-not-allowed'
                            : 'bg-gray-700 text-blue-400 hover:bg-blue-500/30 hover:text-blue-300 border border-gray-600 hover:border-blue-500'
                        ]"
                        :disabled="index === 0 || item.status === 'published' || item.status === 'cancelled'"
                        @click="handleMoveUp(item.diaryId)"
                        title="上移"
                      >
                        ↑
                      </button>
                      <button
                        class="w-8 h-7 flex items-center justify-center rounded text-sm font-vt323 transition-all"
                        :class="[
                          index === sortedItems.length - 1 || item.status === 'published' || item.status === 'cancelled'
                            ? 'bg-gray-800 text-gray-600 cursor-not-allowed'
                            : 'bg-gray-700 text-blue-400 hover:bg-blue-500/30 hover:text-blue-300 border border-gray-600 hover:border-blue-500'
                        ]"
                        :disabled="index === sortedItems.length - 1 || item.status === 'published' || item.status === 'cancelled'"
                        @click="handleMoveDown(item.diaryId)"
                        title="下移"
                      >
                        ↓
                      </button>
                    </div>
                  </div>

                  <div class="flex-1 min-w-0">
                    <div class="flex items-center gap-2 mb-1">
                      <h4 class="font-vt323 text-white truncate">
                        {{ getDiaryById(item.diaryId)?.title || '未知日记' }}
                      </h4>
                      <span
                        class="text-xs px-1.5 py-0.5 rounded font-vt323 whitespace-nowrap"
                        :style="{ color: getItemStatusColor(item), borderColor: getItemStatusColor(item), backgroundColor: getItemStatusColor(item) + '20' }"
                        class="border"
                      >
                        {{ getItemStatusText(item) }}
                      </span>
                      <span
                        v-if="getDiaryById(item.diaryId)"
                        class="text-xs px-1.5 py-0.5 rounded font-vt323 border"
                        :style="{ 
                          color: STATE_COLORS[getDiaryById(item.diaryId)!.state], 
                          borderColor: STATE_COLORS[getDiaryById(item.diaryId)!.state] 
                        }"
                      >
                        {{ STATE_NAMES[getDiaryById(item.diaryId)!.state] }}
                      </span>
                    </div>
                    <div class="flex items-center gap-3 text-sm font-vt323">
                      <span class="text-gray-400">
                        📅 发布时间: 
                        <span :class="item.publishAt ? 'text-blue-400' : 'text-gray-500'">
                          {{ formatTime(item.publishAt) }}
                        </span>
                      </span>
                      <span v-if="item.publishedAt" class="text-green-400">
                        ✓ 已发布于 +{{ Math.floor(item.publishedAt) }}
                      </span>
                    </div>
                  </div>

                  <div class="flex items-center gap-1">
                    <template v-if="item.status !== 'published' && item.status !== 'cancelled'">
                      <div class="flex items-center gap-1 mr-2">
                        <input
                          type="number"
                          class="w-20 bg-gray-900 border border-gray-600 rounded px-2 py-1 text-white font-vt323 text-sm"
                          placeholder="偏移量"
                          :disabled="item.status === 'published'"
                          @change="(e) => handleSetPublishTime(item.diaryId, parseInt((e.target as HTMLInputElement).value) || 0)"
                        />
                        <button
                          v-if="item.publishAt"
                          class="btn-pixel text-xs text-gray-400 border-gray-600"
                          @click="clearPublishTime(item.diaryId)"
                        >
                          清除
                        </button>
                      </div>
                      <button
                        class="btn-pixel text-xs text-green-400 border-green-400"
                        @click="handlePublishNow(item.diaryId)"
                      >
                        ⚡ 立即发布
                      </button>
                      <button
                        class="btn-pixel text-xs text-yellow-400 border-yellow-400"
                        @click="handleCancelItem(item.diaryId)"
                      >
                        ✕ 取消
                      </button>
                      <button
                        class="btn-pixel text-xs text-red-400 border-red-400"
                        @click="handleRemoveFromQueue(item.diaryId)"
                      >
                        🗑️ 移除
                      </button>
                    </template>
                    <template v-else>
                      <button
                        v-if="item.status === 'cancelled'"
                        class="btn-pixel text-xs text-red-400 border-red-400"
                        @click="handleRemoveFromQueue(item.diaryId)"
                      >
                        🗑️ 移除
                      </button>
                    </template>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-if="showCreateQueueModal" class="fixed inset-0 bg-black/80 z-60 flex items-center justify-center p-4">
        <div class="bg-gray-900 rounded-lg border-2 border-blue-500 w-full max-w-md">
          <div class="p-6">
            <h3 class="font-vt323 text-xl text-blue-400 mb-4">➕ 新建发布队列</h3>
            <div class="space-y-4">
              <div>
                <label class="block font-vt323 text-blue-400 mb-1">队列名称</label>
                <input
                  v-model="newQueueName"
                  type="text"
                  class="w-full bg-gray-800 border-2 border-gray-700 rounded px-3 py-2 text-white font-vt323 outline-none focus:border-blue-500 transition-colors"
                  placeholder="例如：每周连载"
                  maxlength="30"
                />
              </div>
              <div>
                <label class="block font-vt323 text-blue-400 mb-1">描述（可选）</label>
                <textarea
                  v-model="newQueueDescription"
                  class="w-full bg-gray-800 border-2 border-gray-700 rounded px-3 py-2 text-white font-vt323 outline-none focus:border-blue-500 transition-colors resize-none"
                  placeholder="简要描述这个队列的用途..."
                  rows="2"
                  maxlength="100"
                ></textarea>
              </div>
              <div>
                <label class="flex items-center gap-2 cursor-pointer mb-2">
                  <input
                    type="checkbox"
                    v-model="enableInterval"
                    class="w-4 h-4 accent-blue-500"
                  />
                  <span class="font-vt323 text-blue-400">⏱️ 启用自动排程间隔</span>
                </label>
                <div v-if="enableInterval" class="flex items-center gap-2 ml-6">
                  <input
                    type="range"
                    v-model.number="newQueueInterval"
                    :min="10"
                    :max="1000"
                    class="flex-1 accent-blue-500"
                  />
                  <span class="font-vt323 text-sm text-gray-300 w-28">
                    每篇间隔 +{{ newQueueInterval }}
                  </span>
                </div>
                <p v-if="enableInterval" class="text-gray-500 text-xs font-vt323 ml-6 mt-1">
                  为任意一篇日记设定时间后，其余日记将按此间隔自动计算
                </p>
              </div>
            </div>
            <div class="flex gap-3 justify-end mt-6">
              <button
                class="btn-pixel text-gray-400 border-gray-600"
                @click="showCreateQueueModal = false"
              >
                取消
              </button>
              <button
                class="btn-pixel text-blue-400 border-blue-400"
                :disabled="!newQueueName.trim()"
                @click="handleCreateQueue"
              >
                创建队列
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-if="showAddDiaryModal" class="fixed inset-0 bg-black/80 z-60 flex items-center justify-center p-4">
        <div class="bg-gray-900 rounded-lg border-2 border-blue-500 w-full max-w-2xl max-h-[80vh] overflow-hidden flex flex-col">
          <div class="p-4 border-b border-gray-700 flex items-center justify-between">
            <h3 class="font-vt323 text-xl text-blue-400">➕ 添加日记到队列</h3>
            <button
              class="text-gray-400 hover:text-white text-xl"
              @click="showAddDiaryModal = false"
            >
              ✕
            </button>
          </div>
          <div class="flex-1 overflow-y-auto p-4">
            <div v-if="availableDiaries.length === 0" class="text-center py-12">
              <div class="text-5xl mb-4">📭</div>
              <p class="text-gray-500 font-vt323">没有可添加的日记</p>
              <p class="text-gray-600 font-vt323 text-sm mt-1">所有日记都已在队列中或已死亡</p>
            </div>
            <div v-else class="space-y-2">
              <div
                v-for="diary in availableDiaries"
                :key="diary.id"
                class="p-3 rounded bg-gray-800/50 border border-gray-700 hover:border-blue-500 transition-colors flex items-center justify-between"
              >
                <div class="min-w-0 flex-1">
                  <div class="flex items-center gap-2 mb-1">
                    <h4 class="font-vt323 text-white truncate">{{ diary.title }}</h4>
                    <span
                      class="text-xs px-1.5 py-0.5 rounded font-vt323 border"
                      :style="{ color: STATE_COLORS[diary.state], borderColor: STATE_COLORS[diary.state] }"
                    >
                      {{ STATE_NAMES[diary.state] }}
                    </span>
                  </div>
                  <p class="text-gray-400 font-vt323 text-xs truncate">
                    {{ diary.content.text.slice(0, 80) }}{{ diary.content.text.length > 80 ? '...' : '' }}
                  </p>
                </div>
                <button
                  class="btn-pixel text-blue-400 border-blue-400 text-sm ml-3"
                  @click="handleAddDiaryToQueue(diary.id)"
                >
                  添加
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
