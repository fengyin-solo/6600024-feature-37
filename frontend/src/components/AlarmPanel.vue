<template>
  <div class="alarm-panel" :class="{ 'alarm-panel-mobile': isMobile }">
    <div class="alarm-header">
      <h3 class="text-lg font-bold text-yellow-400">报警事件</h3>
      <el-button
        type="danger"
        size="small"
        text
        @click="store.clearAlarms()"
        v-if="store.alarms.length > 0"
      >
        清空
      </el-button>
    </div>

    <div class="alarm-stats" :class="{ 'alarm-stats-mobile': isMobile }">
      <el-tag type="danger" size="small">严重: {{ criticalCount }}</el-tag>
      <el-tag type="warning" size="small">活跃: {{ store.activeAlarmsCount }}</el-tag>
      <el-tag type="info" size="small">总计: {{ store.alarms.length }}</el-tag>
    </div>

    <div class="alarm-list" :class="{ 'alarm-list-mobile': isMobile }">
      <div
        v-for="alarm in store.alarms"
        :key="alarm.id"
        class="alarm-item"
        :class="{
          'alarm-critical': alarm.severity === 'Critical',
          'alarm-high': alarm.severity === 'High',
          'alarm-medium': alarm.severity === 'Medium',
          'alarm-acknowledged': alarm.acknowledged
        }"
      >
        <div class="alarm-item-header">
          <el-tag
            :type="getSeverityType(alarm.severity)"
            size="small"
            effect="dark"
          >
            {{ getSeverityLabel(alarm.severity) }}
          </el-tag>
          <span class="alarm-time">{{ formatTime(alarm.timestamp) }}</span>
        </div>
        <div class="alarm-item-body">
          <span class="alarm-node">{{ alarm.nodeName }}</span>
          <p class="alarm-message">{{ alarm.message }}</p>
        </div>
        <el-button
          v-if="!alarm.acknowledged"
          type="primary"
          size="small"
          :class="{ 'ack-btn-mobile': isMobile }"
          @click="acknowledgeWithFeedback(alarm.id)"
        >
          {{ isMobile ? '确认报警' : '确认' }}
        </el-button>
      </div>

      <div v-if="store.alarms.length === 0" class="no-alarms" :class="{ 'no-alarms-mobile': isMobile }">
        <el-empty description="暂无报警" :image-size="isMobile ? 80 : 60" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { ElMessage } from 'element-plus'
import { useOpcuaStore } from '../store/opcua'
import type { AlarmEvent } from '../types'

const store = useOpcuaStore()
const isMobile = ref(false)

const criticalCount = computed(() =>
  store.alarms.filter(a => a.severity === 'Critical' && !a.acknowledged).length
)

function checkMobile() {
  isMobile.value = window.innerWidth <= 768
}

function acknowledgeWithFeedback(id: string) {
  store.acknowledgeAlarm(id)
  ElMessage.success('报警已确认')
  if (navigator.vibrate) {
    navigator.vibrate(30)
  }
}

function getSeverityType(severity: AlarmEvent['severity']) {
  switch (severity) {
    case 'Critical': return 'danger'
    case 'High': return 'danger'
    case 'Medium': return 'warning'
    case 'Low': return 'info'
    case 'Info': return 'info'
  }
}

function getSeverityLabel(severity: AlarmEvent['severity']) {
  switch (severity) {
    case 'Critical': return '严重'
    case 'High': return '高'
    case 'Medium': return '中'
    case 'Low': return '低'
    case 'Info': return '信息'
  }
}

function formatTime(timestamp: number): string {
  const date = new Date(timestamp)
  return date.toLocaleTimeString('zh-CN', { hour12: false })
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
.alarm-panel {
  padding: 12px;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.alarm-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.alarm-stats {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.alarm-list {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.alarm-item {
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(71, 85, 105, 0.5);
  border-radius: 6px;
  padding: 10px;
  border-left: 3px solid #64748b;
}

.alarm-critical {
  border-left-color: #ef4444;
  background: rgba(239, 68, 68, 0.08);
}

.alarm-high {
  border-left-color: #f97316;
  background: rgba(249, 115, 22, 0.05);
}

.alarm-medium {
  border-left-color: #eab308;
  background: rgba(234, 179, 8, 0.05);
}

.alarm-acknowledged {
  opacity: 0.5;
}

.alarm-item-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.alarm-time {
  font-size: 11px;
  color: #64748b;
  font-family: monospace;
}

.alarm-node {
  font-size: 12px;
  color: #94a3b8;
  font-weight: 500;
}

.alarm-message {
  font-size: 13px;
  color: #cbd5e1;
  margin-top: 4px;
}

.no-alarms {
  display: flex;
  justify-content: center;
  padding-top: 40px;
}

/* ===== 移动端报警面板样式 ===== */
.alarm-panel-mobile {
  padding: 12px;
  padding-bottom: 20px;
}

.alarm-panel-mobile .alarm-header {
  margin-bottom: 16px;
}

.alarm-panel-mobile .alarm-header h3 {
  font-size: 18px;
}

.alarm-stats-mobile {
  gap: 6px;
  margin-bottom: 16px;
}

.alarm-list-mobile {
  gap: 12px;
}

.alarm-panel-mobile .alarm-item {
  padding: 14px;
  border-radius: 10px;
  border-left-width: 4px;
}

.alarm-panel-mobile .alarm-item-header {
  margin-bottom: 8px;
}

.alarm-panel-mobile .alarm-message {
  font-size: 14px;
  line-height: 1.5;
  margin-top: 6px;
}

.alarm-panel-mobile .alarm-node {
  font-size: 13px;
}

.ack-btn-mobile {
  width: 100%;
  margin-top: 10px;
  --el-button-text-color: #22d3ee;
  font-size: 14px;
  padding: 8px 16px;
  border: 1px solid rgba(34, 211, 238, 0.3);
  border-radius: 8px;
  background: rgba(34, 211, 238, 0.08);
}

.no-alarms-mobile {
  padding-top: 80px;
}
</style>
