<template>
  <div class="app-container" :class="{ 'is-mobile': isMobile }">
    <!-- 顶部导航栏 -->
    <header class="app-header">
      <div class="header-left">
        <el-icon :size="isMobile ? 20 : 24" class="text-cyan-400"><Monitor /></el-icon>
        <h1 class="app-title" :class="{ 'app-title-mobile': isMobile }">
          {{ isMobile ? '巡检系统' : 'OPC-UA 工业节点浏览与数据采集' }}
        </h1>
      </div>
      <div class="header-right">
        <el-badge :value="store.activeAlarmsCount" :max="99" class="alarm-badge" @click="goToAlarmTab">
          <el-icon :size="isMobile ? 18 : 20" class="text-yellow-400"><Bell /></el-icon>
        </el-badge>
        <el-tag v-if="!isMobile" :type="store.isConnected ? 'success' : 'danger'" class="status-tag">
          <el-icon><CircleCheck v-if="store.isConnected" /><CircleClose v-else /></el-icon>
          {{ store.isConnected ? '在线' : '离线' }}
        </el-tag>
        <el-dot v-else :type="store.isConnected ? 'success' : 'danger'" />
        <el-button
          v-if="!isMobile"
          :type="store.isConnected ? 'danger' : 'success'"
          size="small"
          @click="toggleConnection"
        >
          {{ store.isConnected ? '断开' : '连接' }}
        </el-button>
      </div>
    </header>

    <!-- 桌面端: 三栏布局 -->
    <div v-if="!isMobile" class="app-main">
      <aside class="left-panel">
        <NodeTree />
      </aside>
      <main class="center-panel">
        <DataDashboard />
      </main>
      <aside class="right-panel">
        <AlarmPanel />
      </aside>
    </div>

    <!-- 移动端: 单视图 + 底部Tab -->
    <div v-else class="mobile-main">
      <div v-show="activeTab === 'nodes'" class="mobile-panel">
        <NodeTree />
      </div>
      <div v-show="activeTab === 'dashboard'" class="mobile-panel">
        <DataDashboard />
      </div>
      <div v-show="activeTab === 'alarms'" class="mobile-panel">
        <AlarmPanel />
      </div>
    </div>

    <!-- 移动端底部Tab导航 -->
    <nav v-if="isMobile" class="mobile-tabbar">
      <div
        class="mobile-tab-item"
        :class="{ active: activeTab === 'nodes' }"
        @click="activeTab = 'nodes'"
      >
        <el-icon :size="22"><FolderOpened /></el-icon>
        <span class="tab-label">节点</span>
      </div>
      <div
        class="mobile-tab-item"
        :class="{ active: activeTab === 'dashboard' }"
        @click="activeTab = 'dashboard'"
      >
        <el-icon :size="22"><DataAnalysis /></el-icon>
        <span class="tab-label">趋势</span>
      </div>
      <div
        class="mobile-tab-item"
        :class="{ active: activeTab === 'alarms' }"
        @click="activeTab = 'alarms'"
      >
        <el-badge :value="store.activeAlarmsCount" :max="99" :hidden="store.activeAlarmsCount === 0">
          <el-icon :size="22"><Warning /></el-icon>
        </el-badge>
        <span class="tab-label">报警</span>
      </div>
    </nav>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { Monitor, Bell, CircleCheck, CircleClose, FolderOpened, DataAnalysis, Warning } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import { useOpcuaStore } from './store/opcua'
import NodeTree from './components/NodeTree.vue'
import DataDashboard from './components/DataDashboard.vue'
import AlarmPanel from './components/AlarmPanel.vue'

const store = useOpcuaStore()
const updateTimer = ref<number | null>(null)
const isMobile = ref(false)
const activeTab = ref<'nodes' | 'dashboard' | 'alarms'>('dashboard')

const criticalCount = computed(() =>
  store.alarms.filter(a => a.severity === 'Critical' && !a.acknowledged).length
)

function checkMobile() {
  isMobile.value = window.innerWidth <= 768
}

function goToAlarmTab() {
  if (isMobile.value) {
    activeTab.value = 'alarms'
  }
}

function toggleConnection() {
  if (store.isConnected) {
    store.disconnect()
    if (updateTimer.value) {
      clearInterval(updateTimer.value)
      updateTimer.value = null
    }
    ElMessage.warning('已断开 OPC-UA 连接')
  } else {
    store.connect()
    startSimulation()
    ElMessage.success('已连接 OPC-UA 服务器')
  }
}

function startSimulation() {
  updateTimer.value = window.setInterval(() => {
    store.simulateDataUpdate()
  }, 1000)
}

onMounted(() => {
  checkMobile()
  window.addEventListener('resize', checkMobile)
  store.connect()
  startSimulation()
})

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
  if (updateTimer.value) {
    clearInterval(updateTimer.value)
  }
})
</script>

<style scoped>
.app-container {
  height: 100vh;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  background: #0f172a;
  overflow: hidden;
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  height: 56px;
  background: rgba(15, 23, 42, 0.95);
  border-bottom: 1px solid rgba(71, 85, 105, 0.5);
  flex-shrink: 0;
  z-index: 10;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.app-title {
  font-size: 18px;
  font-weight: bold;
  background: linear-gradient(90deg, #06b6d4, #22d3ee);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.app-title-mobile {
  font-size: 16px;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.status-tag {
  display: flex;
  align-items: center;
  gap: 4px;
}

.app-main {
  flex: 1;
  display: flex;
  overflow: hidden;
}

.left-panel {
  width: 320px;
  background: rgba(30, 41, 59, 0.6);
  border-right: 1px solid rgba(71, 85, 105, 0.5);
  overflow-y: auto;
  flex-shrink: 0;
}

.center-panel {
  flex: 1;
  overflow-y: auto;
  background: #0f172a;
}

.right-panel {
  width: 340px;
  background: rgba(30, 41, 59, 0.6);
  border-left: 1px solid rgba(71, 85, 105, 0.5);
  overflow-y: auto;
  flex-shrink: 0;
}

.alarm-badge {
  cursor: pointer;
}

/* ===== 移动端样式 ===== */
.is-mobile .app-header {
  padding: 0 12px;
  height: 48px;
}

.is-mobile .header-right {
  gap: 12px;
}

.mobile-main {
  flex: 1;
  overflow: hidden;
  display: flex;
}

.mobile-panel {
  flex: 1;
  overflow-y: auto;
  height: 100%;
}

/* 底部Tab导航 */
.mobile-tabbar {
  display: flex;
  height: 60px;
  background: rgba(15, 23, 42, 0.98);
  border-top: 1px solid rgba(71, 85, 105, 0.5);
  flex-shrink: 0;
  padding-bottom: env(safe-area-inset-bottom);
}

.mobile-tab-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  color: #64748b;
  cursor: pointer;
  transition: color 0.2s;
  padding: 6px 0;
}

.mobile-tab-item.active {
  color: #22d3ee;
}

.tab-label {
  font-size: 11px;
  font-weight: 500;
}
</style>
