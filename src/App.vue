<template>
  <div id="app" :class="{ fullscreen: isFullscreen }">
    <div class="background-grid"></div>
    
    <header>
      <h1 class="dashboard-title">
        <span style="font-size: 1.5em;">📊</span> 企业实时数据监控大屏
      </h1>
      
      <div class="control-panel">
        <div class="stat-info">
          <span>最后更新: {{ lastUpdate }}</span>
          <span style="margin-left: 20px; color: #00ff00;">
            <span style="font-size: 12px;">●</span> 实时
          </span>
        </div>
        <div class="control-buttons">
          <button class="control-btn" @click="toggleFullscreen">
            {{ isFullscreen ? '退出全屏' : '全屏展示' }}
          </button>
          <button class="control-btn" @click="refreshData">
            刷新数据
          </button>
        </div>
      </div>
    </header>
    
    <main class="dashboard-grid">
      <!-- 数据卡片区域 -->
      <div class="grid-row">
        <div class="data-card" v-for="card in dataCards" :key="card.id">
          <div class="card-title">
            <span>{{ card.icon }}</span>
            <span>{{ card.title }}</span>
          </div>
          <div class="stat-number">{{ card.value }}</div>
          <div class="stat-label">
            <span :style="{ color: card.change >= 0 ? '#00ff00' : '#ff0000' }">
              {{ card.change >= 0 ? '↑' : '↓' }} {{ Math.abs(card.change) }}%
            </span>
            <span style="margin-left: 10px;">较昨日</span>
          </div>
        </div>
      </div>
      
      <!-- 折线图：实时趋势 -->
      <div class="grid-row">
        <div class="data-card" style="grid-column: 1 / -1;">
          <div class="card-title">
            <span>📈</span>
            <span>业务实时趋势</span>
          </div>
          <div class="chart-container">
            <v-chart :option="lineChartOption" ref="lineChart" @click="handleChartClick"></v-chart>
          </div>
        </div>
      </div>
      
      <!-- 柱状图 + 饼图 -->
      <div class="grid-row">
        <div class="data-card">
          <div class="card-title">
            <span>📊</span>
            <span>各部门业绩</span>
          </div>
          <div class="chart-container">
            <v-chart :option="barChartOption" ref="barChart"></v-chart>
          </div>
        </div>
        
        <div class="data-card">
          <div class="card-title">
            <span>🥧</span>
            <span>产品类别占比</span>
          </div>
          <div class="chart-container">
            <v-chart :option="pieChartOption" ref="pieChart"></v-chart>
          </div>
        </div>
      </div>
      
      <!-- 雷达图 + 地图 -->
      <div class="grid-row">
        <div class="data-card">
          <div class="card-title">
            <span>🎯</span>
            <span>多维度评估</span>
          </div>
          <div class="chart-container">
            <v-chart :option="radarChartOption" ref="radarChart"></v-chart>
          </div>
        </div>
        
        <div class="data-card">
          <div class="card-title">
            <span>🗺️</span>
            <span>区域分布</span>
          </div>
          <div class="chart-container">
            <div id="mapChart" ref="mapChart" style="width: 100%; height: 100%;"></div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, reactive } from 'vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import * as echarts from 'echarts'
import chinaMap from './map/china.json'

// 注册中国地图数据
try {
  if (chinaMap && chinaMap.features) {
    echarts.registerMap('china', chinaMap);
    console.log('中国地图数据注册成功');
  } else {
    console.error('中国地图数据格式不正确');
  }
} catch (error) {
  console.error('注册中国地图数据失败:', error);
}
import {
  LineChart,
  BarChart,
  PieChart,
  RadarChart,
  MapChart
} from 'echarts/charts'
import {
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent,
  DatasetComponent,
  TransformComponent,
  VisualMapComponent,
  GeoComponent
} from 'echarts/components'
import {
  CanvasRenderer
} from 'echarts/renderers'

use([
  LineChart,
  BarChart,
  PieChart,
  RadarChart,
  MapChart,
  TitleComponent,
  TooltipComponent,
  LegendComponent,
  GridComponent,
  DatasetComponent,
  TransformComponent,
  VisualMapComponent,
  GeoComponent,
  CanvasRenderer
])

const isFullscreen = ref(false)
const lastUpdate = ref('')
const dataCards = ref([])

// 图表引用
const lineChart = ref(null)
const barChart = ref(null)
const pieChart = ref(null)
const radarChart = ref(null)
const mapChart = ref(null)
let mapChartInstance = null

// 图表配置
const lineChartOption = reactive({
  tooltip: {
    trigger: 'axis',
    backgroundColor: 'rgba(26, 31, 58, 0.9)',
    borderColor: '#00ffff',
    textStyle: { color: '#e0e0e0' }
  },
  legend: {
    data: ['销售额', '访问量', '转化率'],
    textStyle: { color: '#e0e0e0' },
    top: 10
  },
  grid: {
    left: '3%',
    right: '4%',
    bottom: '3%',
    containLabel: true
  },
  xAxis: {
    type: 'category',
    boundaryGap: false,
    data: [],
    axisLabel: { color: '#aaa' },
    axisLine: { lineStyle: { color: '#00ffff' } }
  },
  yAxis: {
    type: 'value',
    axisLabel: { color: '#aaa' },
    axisLine: { lineStyle: { color: '#00ffff' } },
    splitLine: { lineStyle: { color: 'rgba(0, 255, 255, 0.1)' } }
  },
  series: [
    {
      name: '销售额',
      type: 'line',
      stack: 'Total',
      smooth: true,
      lineStyle: { color: '#00ffff', width: 3 },
      areaStyle: { color: 'rgba(0, 255, 255, 0.1)' },
      data: []
    },
    {
      name: '访问量',
      type: 'line',
      stack: 'Total',
      smooth: true,
      lineStyle: { color: '#ff00ff', width: 3 },
      areaStyle: { color: 'rgba(255, 0, 255, 0.1)' },
      data: []
    },
    {
      name: '转化率',
      type: 'line',
      stack: 'Total',
      smooth: true,
      lineStyle: { color: '#00ff00', width: 3 },
      areaStyle: { color: 'rgba(0, 255, 0, 0.1)' },
      data: []
    }
  ]
})

const barChartOption = reactive({
  tooltip: {
    trigger: 'axis',
    backgroundColor: 'rgba(26, 31, 58, 0.9)',
    borderColor: '#00ffff',
    textStyle: { color: '#e0e0e0' }
  },
  xAxis: {
    type: 'category',
    data: ['销售部', '市场部', '技术部', '财务部', '人事部'],
    axisLabel: { color: '#aaa' },
    axisLine: { lineStyle: { color: '#00ffff' } }
  },
  yAxis: {
    type: 'value',
    axisLabel: { color: '#aaa' },
    axisLine: { lineStyle: { color: '#00ffff' } },
    splitLine: { lineStyle: { color: 'rgba(0, 255, 255, 0.1)' } }
  },
  series: [
    {
      data: [],
      type: 'bar',
      itemStyle: {
        color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#00ffff' },
          { offset: 1, color: '#ff00ff' }
        ])
      },
      emphasis: {
        itemStyle: {
          shadowBlur: 10,
          shadowOffsetX: 0,
          shadowColor: 'rgba(0, 255, 255, 0.5)' 
        }
      }
    }
  ]
})

const pieChartOption = reactive({
  tooltip: {
    trigger: 'item',
    backgroundColor: 'rgba(26, 31, 58, 0.9)',
    borderColor: '#00ffff',
    textStyle: { color: '#e0e0e0' }
  },
  legend: {
    orient: 'vertical',
    right: 10,
    top: 'center',
    textStyle: { color: '#e0e0e0' }
  },
  series: [
    {
      name: '产品类别',
      type: 'pie',
      radius: ['40%', '70%'],
      avoidLabelOverlap: false,
      itemStyle: {
        borderRadius: 10,
        borderColor: '#1a1f3a',
        borderWidth: 2
      },
      label: {
        show: false,
        position: 'center'
      },
      emphasis: {
        label: {
          show: true,
          fontSize: 20,
          fontWeight: 'bold',
          color: '#00ffff'
        }
      },
      labelLine: {
        show: false
      },
      data: [
        { value: 1048, name: '电子产品' },
        { value: 735, name: '服装' },
        { value: 580, name: '家居' },
        { value: 484, name: '食品' },
        { value: 300, name: '其他' }
      ]
    }
  ]
})

const radarChartOption = reactive({
  tooltip: {
    trigger: 'axis',
    backgroundColor: 'rgba(26, 31, 58, 0.9)',
    borderColor: '#00ffff',
    textStyle: { color: '#e0e0e0' }
  },
  radar: {
    indicator: [
      { name: '销售额', max: 10000 },
      { name: '利润', max: 5000 },
      { name: '客户数', max: 2000 },
      { name: '满意度', max: 100 },
      { name: '效率', max: 100 },
      { name: '增长率', max: 50 }
    ],
    name: { color: '#00ffff' },
    splitLine: { lineStyle: { color: 'rgba(0, 255, 255, 0.1)' } },
    axisLine: { lineStyle: { color: '#00ffff' } }
  },
  series: [
    {
      name: '业绩指标',
      type: 'radar',
      data: [
        {
          value: [8000, 3500, 1800, 90, 85, 35],
          name: '当前值',
          lineStyle: { color: '#00ffff' },
          areaStyle: { color: 'rgba(0, 255, 255, 0.2)' },
          itemStyle: { color: '#00ffff' }
        },
        {
          value: [7000, 3000, 1500, 85, 80, 30],
          name: '目标值',
          lineStyle: { color: '#ff00ff', type: 'dashed' },
          areaStyle: { color: 'rgba(255, 0, 255, 0.1)' },
          itemStyle: { color: '#ff00ff' }
        }
      ]
    }
  ]
})

const mapChartOption = reactive({
  tooltip: {
    trigger: 'item',
    backgroundColor: 'rgba(26, 31, 58, 0.9)',
    borderColor: '#00ffff',
    textStyle: { color: '#e0e0e0' }
  },
  visualMap: {
    type: 'continuous',
    min: 0,
    max: 1000,
    left: 'left',
    top: 'bottom',
    text: ['高', '低'],
    inRange: {
      color: ['#1a1f3a', '#ff00ff']
    },
    borderColor: '#00ffff',
    textStyle: { color: '#e0e0e0' }
  },
  series: [
    {
      name: '城市数据',
      type: 'map',
      map: 'china',
      roam: true,
      center: [104.114129, 37.550339],
      zoom: 1.2,
      label: {
        show: true,
        color: '#ffffff',
        emphasis: {
          show: true,
          color: '#00ffff'
        }
      },
      itemStyle: {
        normal: {
          areaColor: '#1a1f3a',
          borderColor: '#00ffff'
        },
        emphasis: {
          areaColor: '#2a2f4a',
          shadowBlur: 20,
          shadowColor: 'rgba(0, 255, 255, 0.5)'
        }
      },
      data: [],
      markPoint: {
        data: [
          { name: '北京', value: [116.4074, 39.9042] },
          { name: '上海', value: [121.4737, 31.2304] },
          { name: '广州', value: [113.2644, 23.1291] },
          { name: '深圳', value: [114.0579, 22.5431] },
          { name: '成都', value: [104.0668, 30.5728] }
        ],
        itemStyle: {
          color: '#ff00ff',
          shadowBlur: 10,
          shadowColor: 'rgba(255, 0, 255, 0.5)'
        },
        emphasis: {
          label: {
            show: true,
            color: '#00ffff'
          }
        }
      }
    }
  ]
})

// 初始化数据
function initData() {
  updateDataCards()
  updateLineChart()
  updateBarChart()
  updateMapChart()
  updateLastUpdate()
}

// 更新数据卡片
function updateDataCards() {
  dataCards.value = [
    { id: 1, icon: '💸', title: '总销售额', value: formatNumber(Math.random() * 10000000 + 5000000), change: (Math.random() - 0.5) * 20 },
    { id: 2, icon: '👥', title: '活跃用户', value: formatNumber(Math.random() * 50000 + 10000), change: (Math.random() - 0.5) * 15 },
    { id: 3, icon: '📈', title: '转化率', value: (Math.random() * 10 + 5).toFixed(2) + '%', change: (Math.random() - 0.5) * 5 },
    { id: 4, icon: '⏱️', title: '响应时间', value: (Math.random() * 500 + 100).toFixed(0) + 'ms', change: (Math.random() - 0.5) * 20 }
  ]
}

// 更新折线图
function updateLineChart() {
  const hours = []
  const sales = []
  const visits = []
  const conversion = []
  
  for (let i = 0; i < 24; i++) {
    hours.push(`${i}:00`)
    sales.push(Math.random() * 1000 + 500)
    visits.push(Math.random() * 2000 + 1000)
    conversion.push(Math.random() * 10 + 5)
  }
  
  lineChartOption.xAxis.data = hours
  lineChartOption.series[0].data = sales
  lineChartOption.series[1].data = visits
  lineChartOption.series[2].data = conversion
}

// 更新柱状图
function updateBarChart() {
  barChartOption.series[0].data = [
    Math.random() * 1000 + 500,
    Math.random() * 800 + 400,
    Math.random() * 600 + 300,
    Math.random() * 400 + 200,
    Math.random() * 200 + 100
  ]
}

// 初始化地图
function initMapChart() {
  if (mapChart.value) {
    mapChartInstance = echarts.init(mapChart.value)
    mapChartInstance.setOption(mapChartOption)
  }
}

// 更新地图数据
function updateMapChart() {
  const cities = [
    { name: '北京', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '上海', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '广州', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '深圳', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '杭州', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '成都', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '武汉', value: Math.floor(Math.random() * 1000) + 100 },
    { name: '重庆', value: Math.floor(Math.random() * 1000) + 100 }
  ]
  
  mapChartOption.series[0].data = cities
  
  if (mapChartInstance) {
    mapChartInstance.setOption(mapChartOption)
  }
}

// 更新最后更新时间
function updateLastUpdate() {
  const now = new Date()
  lastUpdate.value = now.toLocaleTimeString()
}

// 格式化数字
function formatNumber(num) {
  if (num >= 1000000) {
    return (num / 1000000).toFixed(2) + 'M'
  } else if (num >= 1000) {
    return (num / 1000).toFixed(2) + 'K'
  }
  return num.toFixed(0)
}

// 切换全屏
function toggleFullscreen() {
  const elem = document.documentElement
  if (!isFullscreen.value) {
    if (elem.requestFullscreen) {
      elem.requestFullscreen()
    } else if (elem.webkitRequestFullscreen) {
      elem.webkitRequestFullscreen()
    } else if (elem.msRequestFullscreen) {
      elem.msRequestFullscreen()
    }
  } else {
    if (document.exitFullscreen) {
      document.exitFullscreen()
    } else if (document.webkitExitFullscreen) {
      document.webkitExitFullscreen()
    } else if (document.msExitFullscreen) {
      document.msExitFullscreen()
    }
  }
}

// 处理全屏变化
function handleFullscreenChange() {
  isFullscreen.value = !!(document.fullscreenElement || 
    document.webkitFullscreenElement || 
    document.msFullscreenElement)
}

// 刷新数据
function refreshData() {
  initData()
}

// 处理图表点击
function handleChartClick(params) {
  console.log('图表点击:', params)
  // 可以在这里实现图表之间的交互联动
  if (params.seriesName === '销售额') {
    console.log('点击了销售额数据')
  }
}

let updateInterval = null

onMounted(() => {
  // 初始化地图
  initMapChart()
  
  // 初始化数据
  initData()
  
  // 每5秒自动更新数据
  updateInterval = setInterval(() => {
    updateDataCards()
    updateLineChart()
    updateBarChart()
    updateMapChart()
    updateLastUpdate()
  }, 5000)
  
  // 监听全屏变化
  document.addEventListener('fullscreenchange', handleFullscreenChange)
  document.addEventListener('webkitfullscreenchange', handleFullscreenChange)
  document.addEventListener('msfullscreenchange', handleFullscreenChange)
  
  // 自适应窗口大小
  window.addEventListener('resize', () => {
    setTimeout(() => {
      lineChart.value?.resize()
      barChart.value?.resize()
      pieChart.value?.resize()
      radarChart.value?.resize()
      if (mapChartInstance) {
        mapChartInstance.resize()
      }
    }, 100);
  })
})

onUnmounted(() => {
  if (updateInterval) {
    clearInterval(updateInterval)
  }
  
  document.removeEventListener('fullscreenchange', handleFullscreenChange)
  document.removeEventListener('webkitfullscreenchange', handleFullscreenChange)
  document.removeEventListener('msfullscreenchange', handleFullscreenChange)
  
  window.removeEventListener('resize', () => {
    lineChart.value?.resize()
    barChart.value?.resize()
    pieChart.value?.resize()
    radarChart.value?.resize()
    if (mapChartInstance) {
      mapChartInstance.resize()
    }
  })
  
  // 销毁地图实例
  if (mapChartInstance) {
    mapChartInstance.dispose()
  }
})
</script>

<style scoped>
/* 组件内样式可以覆盖全局样式 */
</style>