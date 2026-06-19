<template>
  <div class="data-dashboard" :class="{ 'dashboard-mobile': isMobile }">
    <!-- 仪表盘区域 -->
    <div class="gauges-section" :class="{ 'gauges-section-mobile': isMobile }">
      <h3 class="section-title" :class="{ 'section-title-mobile': isMobile }">实时仪表</h3>
      <div class="gauges-grid" :class="{ 'gauges-grid-mobile': isMobile }">
        <!-- 温度仪表 -->
        <div class="gauge-card" :class="{ 'gauge-card-mobile': isMobile }">
          <div class="gauge-label" :class="{ 'gauge-label-mobile': isMobile }">温度</div>
          <div class="gauge-value" :class="[getTempClass(temperature), isMobile ? 'gauge-value-mobile' : '']">
            {{ temperature.toFixed(1) }}
            <span class="gauge-unit" :class="{ 'gauge-unit-mobile': isMobile }">°C</span>
          </div>
          <el-progress
            :percentage="Math.min((temperature / 50) * 100, 100)"
            :color="getTempColor(temperature)"
            :stroke-width="isMobile ? 10 : 8"
          />
          <div class="gauge-quality">
            <span class="quality-dot" :class="getQualityClass('temp_sensor')"></span>
            {{ getNodeQuality('temp_sensor') }}
          </div>
        </div>

        <!-- 压力表 -->
        <div class="gauge-card" :class="{ 'gauge-card-mobile': isMobile }">
          <div class="gauge-label" :class="{ 'gauge-label-mobile': isMobile }">压力</div>
          <div class="gauge-value" :class="[getPressureClass(pressure), isMobile ? 'gauge-value-mobile' : '']">
            {{ pressure.toFixed(2) }}
            <span class="gauge-unit" :class="{ 'gauge-unit-mobile': isMobile }">MPa</span>
          </div>
          <el-progress
            :percentage="Math.min((pressure / 6) * 100, 100)"
            :color="getPressureColor(pressure)"
            :stroke-width="isMobile ? 10 : 8"
          />
          <div class="gauge-quality">
            <span class="quality-dot" :class="getQualityClass('pressure_transmitter')"></span>
            {{ getNodeQuality('pressure_transmitter') }}
          </div>
        </div>

        <!-- 流量计 -->
        <div class="gauge-card" :class="{ 'gauge-card-mobile': isMobile }">
          <div class="gauge-label" :class="{ 'gauge-label-mobile': isMobile }">流量</div>
          <div class="gauge-value text-blue-400" :class="{ 'gauge-value-mobile': isMobile }">
            {{ flow.toFixed(1) }}
            <span class="gauge-unit" :class="{ 'gauge-unit-mobile': isMobile }">L/min</span>
          </div>
          <el-progress
            :percentage="Math.min((flow / 300) * 100, 100)"
            color="#60a5fa"
            :stroke-width="isMobile ? 10 : 8"
          />
          <div class="gauge-quality">
            <span class="quality-dot" :class="getQualityClass('flow_meter')"></span>
            {{ getNodeQuality('flow_meter') }}
          </div>
        </div>

        <!-- 阀门开度 -->
        <div class="gauge-card" :class="{ 'gauge-card-mobile': isMobile }">
          <div class="gauge-label" :class="{ 'gauge-label-mobile': isMobile }">阀门开度</div>
          <div class="gauge-value text-purple-400" :class="{ 'gauge-value-mobile': isMobile }">
            {{ valvePosition.toFixed(0) }}
            <span class="gauge-unit" :class="{ 'gauge-unit-mobile': isMobile }">%</span>
          </div>
          <el-progress
            :percentage="valvePosition"
            color="#a78bfa"
            :stroke-width="isMobile ? 10 : 8"
          />
          <div class="gauge-quality">
            <span class="quality-dot" :class="getQualityClass('valve_position')"></span>
            {{ getNodeQuality('valve_position') }}
          </div>
        </div>

        <!-- 电机转速 -->
        <div class="gauge-card" :class="{ 'gauge-card-mobile': isMobile }">
          <div class="gauge-label" :class="{ 'gauge-label-mobile': isMobile }">电机转速</div>
          <div class="gauge-value" :class="[getSpeedClass(motorSpeed), isMobile ? 'gauge-value-mobile' : '']">
            {{ motorSpeed }}
            <span class="gauge-unit" :class="{ 'gauge-unit-mobile': isMobile }">RPM</span>
          </div>
          <el-progress
            :percentage="Math.min((motorSpeed / 2000) * 100, 100)"
            :color="getSpeedColor(motorSpeed)"
            :stroke-width="isMobile ? 10 : 8"
          />
          <div class="gauge-quality">
            <span class="quality-dot" :class="getQualityClass('motor_speed')"></span>
            {{ getNodeQuality('motor_speed') }}
          </div>
        </div>

        <!-- 泵状态 -->
        <div class="gauge-card" :class="{ 'gauge-card-mobile': isMobile }">
          <div class="gauge-label" :class="{ 'gauge-label-mobile': isMobile }">泵运行状态</div>
          <div class="gauge-value" :class="[pumpStatus ? 'text-green-400' : 'text-red-400', isMobile ? 'gauge-value-mobile' : '']">
            {{ pumpStatus ? '运行中' : '已停止' }}
          </div>
          <div class="pump-indicator" :class="[pumpStatus ? 'pump-on' : 'pump-off', isMobile ? 'pump-indicator-mobile' : '']">
            <el-icon :size="isMobile ? 40 : 32"><CircleCheckFilled v-if="pumpStatus" /><CircleCloseFilled v-else /></el-icon>
          </div>
          <div class="gauge-quality">
            <span class="quality-dot" :class="getQualityClass('pump_status')"></span>
            {{ getNodeQuality('pump_status') }}
          </div>
        </div>
      </div>
    </div>

    <!-- 趋势图区域 -->
    <div class="charts-section" :class="{ 'charts-section-mobile': isMobile }">
      <h3 class="section-title" :class="{ 'section-title-mobile': isMobile }">关键趋势</h3>
      <div class="charts-grid" :class="{ 'charts-grid-mobile': isMobile }">
        <div class="chart-card" :class="{ 'chart-card-mobile': isMobile }">
          <v-chart :option="tempChartOption" autoresize class="chart" :class="{ 'chart-mobile': isMobile }" />
        </div>
        <div class="chart-card" :class="{ 'chart-card-mobile': isMobile }">
          <v-chart :option="pressureChartOption" autoresize class="chart" :class="{ 'chart-mobile': isMobile }" />
        </div>
        <div class="chart-card" :class="{ 'chart-card-mobile': isMobile }">
          <v-chart :option="flowChartOption" autoresize class="chart" :class="{ 'chart-mobile': isMobile }" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart } from 'echarts/charts'
import { GridComponent, TooltipComponent, TitleComponent } from 'echarts/components'
import { CircleCheckFilled, CircleCloseFilled } from '@element-plus/icons-vue'
import { useOpcuaStore } from '../store/opcua'

use([CanvasRenderer, LineChart, GridComponent, TooltipComponent, TitleComponent])

const store = useOpcuaStore()
const isMobile = ref(false)

function checkMobile() {
  isMobile.value = window.innerWidth <= 768
}

// 获取节点当前值
function getNodeValue(nodeId: string): number | boolean {
  const data = store.realTimeData.get(nodeId)
  if (data) return data.value as number | boolean
  const node = findNodeById(nodeId)
  return node?.value ?? 0
}

function getNodeQuality(nodeId: string): string {
  const data = store.realTimeData.get(nodeId)
  if (data) return data.quality
  const node = findNodeById(nodeId)
  return node?.quality ?? 'Unknown'
}

function findNodeById(id: string) {
  function search(nodes: any[]): any {
    for (const node of nodes) {
      if (node.id === id) return node
      if (node.children) {
        const found = search(node.children)
        if (found) return found
      }
    }
    return null
  }
  return search(store.nodeTree)
}

function getQualityClass(nodeId: string): string {
  const quality = getNodeQuality(nodeId)
  return quality === 'Good' ? 'quality-good' : quality === 'Bad' ? 'quality-bad' : 'quality-uncertain'
}

// 实时数值
const temperature = computed(() => getNodeValue('temp_sensor') as number || 25)
const pressure = computed(() => getNodeValue('pressure_transmitter') as number || 3.5)
const flow = computed(() => getNodeValue('flow_meter') as number || 150)
const valvePosition = computed(() => getNodeValue('valve_position') as number || 75)
const motorSpeed = computed(() => getNodeValue('motor_speed') as number || 1480)
const pumpStatus = computed(() => getNodeValue('pump_status') as boolean)

// 温度和颜色判断
function getTempClass(val: number) {
  if (val > 30) return 'text-red-400'
  if (val > 28) return 'text-yellow-400'
  return 'text-green-400'
}

function getTempColor(val: number) {
  if (val > 30) return '#f56c6c'
  if (val > 28) return '#e6a23c'
  return '#67c23a'
}

function getPressureClass(val: number) {
  if (val > 4.5) return 'text-red-400'
  if (val > 4.0) return 'text-yellow-400'
  return 'text-cyan-400'
}

function getPressureColor(val: number) {
  if (val > 4.5) return '#f56c6c'
  if (val > 4.0) return '#e6a23c'
  return '#06b6d4'
}

function getSpeedClass(val: number) {
  if (val > 1600) return 'text-red-400'
  if (val > 1550) return 'text-yellow-400'
  return 'text-emerald-400'
}

function getSpeedColor(val: number) {
  if (val > 1600) return '#f56c6c'
  if (val > 1550) return '#e6a23c'
  return '#34d399'
}

// 构建趋势图
function buildChartOption(title: string, nodeId: string, color: string, unit: string) {
  const history = store.dataHistory.get(nodeId) || []
  const data = history.map(h => [h.timestamp, h.value])

  const mobile = isMobile.value

  return {
    title: {
      text: title,
      textStyle: { color: '#e0e0e0', fontSize: mobile ? 15 : 14, fontWeight: 600 },
      left: 'center',
      top: mobile ? 8 : 5
    },
    tooltip: {
      trigger: 'axis' as const,
      textStyle: { fontSize: mobile ? 13 : 12 }
    },
    grid: {
      left: mobile ? 48 : 60,
      right: mobile ? 16 : 20,
      top: mobile ? 38 : 40,
      bottom: mobile ? 24 : 30
    },
    xAxis: {
      type: 'time' as const,
      axisLabel: {
        color: '#999',
        formatter: mobile ? '{HH}:{mm}' : '{HH}:{mm}:{ss}',
        fontSize: mobile ? 10 : 11
      },
      axisLine: { lineStyle: { color: '#444' } }
    },
    yAxis: {
      type: 'value' as const,
      axisLabel: {
        color: '#999',
        formatter: `{value}`,
        fontSize: mobile ? 10 : 11
      },
      splitLine: { lineStyle: { color: '#333' } }
    },
    series: [{
      type: 'line',
      data,
      smooth: true,
      lineStyle: { color, width: mobile ? 2.5 : 2 },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: color + (mobile ? '55' : '40') },
            { offset: 1, color: color + '05' }
          ]
        }
      },
      symbol: 'none'
    }]
  }
}

const tempChartOption = computed(() => buildChartOption('温度趋势', 'temp_sensor', '#67c23a', '°C'))
const pressureChartOption = computed(() => buildChartOption('压力趋势', 'pressure_transmitter', '#06b6d4', 'MPa'))
const flowChartOption = computed(() => buildChartOption('流量趋势', 'flow_meter', '#60a5fa', 'L/min'))

onMounted(() => {
  checkMobile()
  window.addEventListener('resize', checkMobile)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
})
</script>

<style scoped>
.data-dashboard {
  height: 100%;
  overflow-y: auto;
  padding: 12px;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #22d3ee;
  margin-bottom: 12px;
  padding-left: 8px;
  border-left: 3px solid #06b6d4;
}

.gauges-section {
  margin-bottom: 20px;
}

.gauges-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.gauge-card {
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(71, 85, 105, 0.5);
  border-radius: 8px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.gauge-label {
  font-size: 13px;
  color: #94a3b8;
  font-weight: 500;
}

.gauge-value {
  font-size: 28px;
  font-weight: bold;
  font-family: 'Courier New', monospace;
}

.gauge-unit {
  font-size: 14px;
  color: #64748b;
  font-weight: normal;
}

.gauge-quality {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #64748b;
}

.quality-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
}

.quality-good { background: #67c23a; }
.quality-bad { background: #f56c6c; }
.quality-uncertain { background: #e6a23c; }

.pump-indicator {
  display: flex;
  justify-content: center;
  padding: 8px 0;
}

.pump-on { color: #67c23a; }
.pump-off { color: #f56c6c; }

.charts-section {
  margin-top: 16px;
}

.charts-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.chart-card {
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(71, 85, 105, 0.5);
  border-radius: 8px;
  padding: 12px;
}

.chart {
  height: 220px;
  width: 100%;
}

@media (max-width: 1200px) {
  .gauges-grid { grid-template-columns: repeat(2, 1fr); }
  .charts-grid { grid-template-columns: 1fr; }
}

/* ===== 移动端仪表盘样式 ===== */
.dashboard-mobile {
  padding: 12px;
  padding-bottom: 24px;
}

.gauges-section-mobile {
  margin-bottom: 24px;
}

.section-title-mobile {
  font-size: 18px;
  margin-bottom: 16px;
  padding-left: 10px;
  border-left-width: 4px;
}

.gauges-grid-mobile {
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.gauge-card-mobile {
  padding: 14px 12px;
  border-radius: 12px;
  gap: 10px;
}

.gauge-label-mobile {
  font-size: 13px;
}

.gauge-value-mobile {
  font-size: 26px;
  line-height: 1.1;
}

.gauge-unit-mobile {
  font-size: 13px;
}

.pump-indicator-mobile {
  padding: 10px 0;
}

.charts-section-mobile {
  margin-top: 24px;
}

.charts-grid-mobile {
  grid-template-columns: 1fr;
  gap: 14px;
}

.chart-card-mobile {
  padding: 10px 8px 8px;
  border-radius: 12px;
}

.chart-mobile {
  height: 200px;
}
</style>
