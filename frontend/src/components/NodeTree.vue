<template>
  <div class="node-tree-container" :class="{ 'node-tree-mobile': isMobile }">
    <div class="tree-header" :class="{ 'tree-header-mobile': isMobile }">
      <h3 class="text-lg font-bold text-cyan-400" :class="{ 'mobile-title': isMobile }">
        {{ isMobile ? '节点列表' : 'OPC-UA 节点树' }}
      </h3>
      <el-tag :type="store.isConnected ? 'success' : 'danger'" size="small">
        {{ store.isConnected ? '已连接' : '未连接' }}
      </el-tag>
    </div>

    <el-tree
      :data="store.nodeTree"
      :props="treeProps"
      node-key="id"
      highlight-current
      :default-expand-all="!isMobile"
      :expand-on-click-node="false"
      @node-click="handleNodeClick"
      class="dark-tree"
      :class="{ 'dark-tree-mobile': isMobile }"
    >
      <template #default="{ node, data }">
        <span class="custom-tree-node" :class="{ 'custom-tree-node-mobile': isMobile }">
          <el-icon v-if="data.type === 'Object'" class="text-yellow-400" :size="isMobile ? 18 : 14">
            <Folder />
          </el-icon>
          <el-icon v-else-if="data.type === 'Variable'" class="text-green-400" :size="isMobile ? 18 : 14">
            <DataLine />
          </el-icon>
          <span class="node-label" :class="{ 'node-label-mobile': isMobile }">{{ data.name }}</span>
          <el-tag
            v-if="data.type === 'Variable' && data.quality"
            :type="data.quality === 'Good' ? 'success' : data.quality === 'Bad' ? 'danger' : 'warning'"
            size="small"
            class="quality-tag"
          >
            {{ data.quality }}
          </el-tag>
          <span v-if="data.type === 'Variable' && data.value !== undefined" class="node-value" :class="{ 'node-value-mobile': isMobile }">
            {{ data.value }}{{ data.unit ? ' ' + data.unit : '' }}
          </span>
        </span>
      </template>
    </el-tree>

    <!-- 节点详情面板 -->
    <div v-if="store.selectedNode" class="node-detail-panel" :class="{ 'node-detail-mobile': isMobile }">
      <el-divider v-if="!isMobile" />
      <div v-else class="mobile-detail-divider"></div>
      <h4 class="text-sm font-bold text-cyan-300 mb-2" :class="{ 'mobile-detail-title': isMobile }">节点详情</h4>
      <el-descriptions
        :column="1"
        :size="isMobile ? 'default' : 'small'"
        border
        class="dark-descriptions"
        :class="{ 'dark-descriptions-mobile': isMobile }"
      >
        <el-descriptions-item label="名称">{{ store.selectedNode.name }}</el-descriptions-item>
        <el-descriptions-item label="Node ID" class="mono-text">{{ store.selectedNode.nodeId }}</el-descriptions-item>
        <el-descriptions-item label="类型">
          <el-tag size="small">{{ store.selectedNode.type }}</el-tag>
        </el-descriptions-item>
        <el-descriptions-item v-if="store.selectedNode.dataType" label="数据类型">
          {{ store.selectedNode.dataType }}
        </el-descriptions-item>
        <el-descriptions-item v-if="store.selectedNode.value !== undefined" label="当前值">
          <span class="text-green-400 font-mono" :class="{ 'mobile-value': isMobile }">
            {{ store.selectedNode.value }}{{ store.selectedNode.unit ? ' ' + store.selectedNode.unit : '' }}
          </span>
        </el-descriptions-item>
        <el-descriptions-item v-if="store.selectedNode.quality" label="质量码">
          <el-tag
            :type="store.selectedNode.quality === 'Good' ? 'success' : 'danger'"
            size="small"
          >
            {{ store.selectedNode.quality }}
          </el-tag>
        </el-descriptions-item>
        <el-descriptions-item v-if="store.selectedNode.description" label="描述">
          {{ store.selectedNode.description }}
        </el-descriptions-item>
      </el-descriptions>

      <div class="action-buttons" :class="{ 'action-buttons-mobile': isMobile }">
        <el-button
          v-if="store.selectedNode.type === 'Variable'"
          :type="isSubscribed ? 'warning' : 'primary'"
          :size="isMobile ? 'default' : 'small'"
          @click="handleSubscribe"
        >
          {{ isSubscribed ? '取消订阅' : '订阅' }}
        </el-button>
        <el-button
          v-if="store.selectedNode.type === 'Variable'"
          type="info"
          :size="isMobile ? 'default' : 'small'"
          @click="handleReadValue"
        >
          读取数据
        </el-button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { Folder, DataLine } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import { useOpcuaStore } from '../store/opcua'
import type { OPCUANode } from '../types'

const store = useOpcuaStore()
const isMobile = ref(false)

const treeProps = {
  children: 'children',
  label: 'name'
}

const isSubscribed = computed(() => {
  if (!store.selectedNode) return false
  return store.subscriptions.has(store.selectedNode.id)
})

function checkMobile() {
  isMobile.value = window.innerWidth <= 768
}

function handleNodeClick(data: OPCUANode) {
  store.selectNode(data)
}

function handleSubscribe() {
  if (!store.selectedNode) return
  if (isSubscribed.value) {
    store.removeSubscription(store.selectedNode.id)
    ElMessage.success(`已取消订阅: ${store.selectedNode.name}`)
  } else {
    store.addSubscription(store.selectedNode.id)
    ElMessage.success(`已订阅: ${store.selectedNode.name}`)
  }
  if (navigator.vibrate) {
    navigator.vibrate(20)
  }
}

function handleReadValue() {
  if (!store.selectedNode) return
  ElMessage.success(`${store.selectedNode.name} = ${store.selectedNode.value} ${store.selectedNode.unit || ''}`)
  if (navigator.vibrate) {
    navigator.vibrate(20)
  }
}

onMounted(() => {
  checkMobile()
  window.addEventListener('resize', checkMobile)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
})
</script>

<style scoped>
.node-tree-container {
  height: 100%;
  overflow-y: auto;
  padding: 12px;
}

.tree-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.custom-tree-node {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  flex: 1;
  overflow: hidden;
}

.node-label {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  flex: 1;
}

.quality-tag {
  margin-left: 4px;
  flex-shrink: 0;
}

.node-value {
  margin-left: auto;
  font-family: monospace;
  font-size: 12px;
  color: #67c23a;
  padding-left: 8px;
  white-space: nowrap;
  flex-shrink: 0;
}

.node-detail-panel {
  padding: 8px 0;
}

.action-buttons {
  margin-top: 12px;
  display: flex;
  gap: 8px;
}

:deep(.el-tree) {
  background: transparent !important;
  color: #e0e0e0 !important;
}

:deep(.el-tree-node__content:hover) {
  background: rgba(6, 182, 212, 0.1) !important;
}

:deep(.el-tree-node.is-current > .el-tree-node__content) {
  background: rgba(6, 182, 212, 0.2) !important;
}

:deep(.el-descriptions) {
  --el-descriptions-item-bordered-label-background: #1f2937;
}

/* ===== 移动端节点树样式 ===== */
.node-tree-mobile {
  padding: 12px;
  padding-bottom: 24px;
}

.tree-header-mobile {
  margin-bottom: 16px;
  padding: 4px 0;
}

.tree-header-mobile .mobile-title {
  font-size: 18px;
}

:deep(.dark-tree-mobile .el-tree-node__content) {
  height: 48px !important;
  padding: 0 8px !important;
}

:deep(.dark-tree-mobile .el-tree-node__expand-icon) {
  font-size: 18px !important;
  padding: 4px !important;
  margin-right: 4px !important;
}

.custom-tree-node-mobile {
  gap: 10px;
  font-size: 15px;
  padding: 8px 0;
  align-items: center;
}

.node-label-mobile {
  font-size: 15px;
}

.node-value-mobile {
  font-size: 14px;
  padding-left: 6px;
  font-weight: 600;
}

.node-detail-mobile {
  margin-top: 16px;
  padding: 16px 12px;
  background: rgba(30, 41, 59, 0.6);
  border-radius: 12px;
  border: 1px solid rgba(71, 85, 105, 0.5);
}

.mobile-detail-divider {
  height: 2px;
  background: linear-gradient(90deg, transparent, rgba(34, 211, 238, 0.3), transparent);
  margin-bottom: 16px;
}

.mobile-detail-title {
  font-size: 16px !important;
  margin-bottom: 12px !important;
}

:deep(.dark-descriptions-mobile) {
  font-size: 14px;
}

:deep(.dark-descriptions-mobile .el-descriptions__label) {
  width: 90px;
  font-size: 13px;
  padding: 12px 10px;
}

:deep(.dark-descriptions-mobile .el-descriptions__content) {
  padding: 12px 10px;
  font-size: 14px;
}

.mobile-value {
  font-size: 18px !important;
  font-weight: 700;
}

.mono-text {
  font-family: 'Courier New', monospace;
  word-break: break-all;
}

.action-buttons-mobile {
  margin-top: 16px;
  flex-direction: column;
  gap: 10px;
}

.action-buttons-mobile .el-button {
  width: 100%;
  padding: 12px 20px;
  font-size: 15px;
  border-radius: 10px;
}
</style>
