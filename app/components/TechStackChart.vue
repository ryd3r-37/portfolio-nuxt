
<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = defineProps({
  data: {
    type: Array,
    required: true
  }
})

const chartElement = ref(null)

let echartsModule = null
let chartInstance = null
let resizeObserver = null
let windowResizeHandler = null

function renderChart() {
  if (!chartInstance) return

  chartInstance.setOption({
    backgroundColor: 'transparent',
    animationDuration: 650,

    grid: {
      top: 20,
      right: 35,
      bottom: 25,
      left: 15,
      containLabel: true
    },

    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'shadow' },
      backgroundColor: '#141416',
      borderColor: '#ff3b3b',
      textStyle: { color: '#eeeeee' }
    },

    xAxis: {
      type: 'value',
      minInterval: 1,
      axisLabel: { color: '#999999' },
      splitLine: {
        lineStyle: { color: '#292929', type: 'dashed' }
      }
    },

    yAxis: {
      type: 'category',
      data: props.data.map(item => item.category),
      axisLabel: {
        color: '#dddddd',
        fontSize: 11,
        width: 155,
        overflow: 'truncate'
      },
      axisLine: { show: false },
      axisTick: { show: false }
    },

    series: [{
      name: 'Technologies',
      type: 'bar',
      data: props.data.map(item => item.count),
      barMaxWidth: 26,
      itemStyle: {
        color: '#ff3b3b',
        borderRadius: [0, 6, 6, 0]
      },
      label: {
        show: true,
        position: 'right',
        color: '#ffffff'
      }
    }]
  }, true)
}

onMounted(async () => {
  try {
    echartsModule = await import('echarts')

    if (!chartElement.value) return

    chartInstance = echartsModule.init(
      chartElement.value,
      null,
      { renderer: 'canvas' }
    )

    renderChart()

    if (typeof ResizeObserver !== 'undefined') {
      resizeObserver = new ResizeObserver(() => {
        chartInstance?.resize()
      })

      resizeObserver.observe(chartElement.value)
    } else {
      windowResizeHandler = () => chartInstance?.resize()
      window.addEventListener('resize', windowResizeHandler)
    }
  } catch (error) {
    console.error('Unable to initialize the tech-stack chart:', error)
  }
})

watch(
  () => props.data,
  () => renderChart(),
  { deep: true }
)

onBeforeUnmount(() => {
  resizeObserver?.disconnect()

  if (windowResizeHandler) {
    window.removeEventListener('resize', windowResizeHandler)
  }

  chartInstance?.dispose()
  chartInstance = null
})
</script>

<template>
  <ContentCard class="space-y-5 p-6 md:p-8">
    <div class="flex flex-col justify-between gap-2 sm:flex-row sm:items-end">
      <div>
        <p class="mb-1 text-xs font-mono font-bold uppercase tracking-widest text-[#ff7777]">
          Portfolio Inventory
        </p>
        <h2 class="text-xl font-bold text-white">
          Technology Breakdown
        </h2>
      </div>

      <p class="text-[11px] text-[#888888]">
        Actual technologies listed by category
      </p>
    </div>

    <div
      ref="chartElement"
      class="h-64 w-full"
      role="img"
      aria-label="Bar chart showing the number of technologies in each portfolio category"
    ></div>

    <p class="text-[11px] leading-relaxed text-[#777777]">
      This chart summarizes the actual technology entries displayed
      on this page. It does not represent proficiency ratings.
    </p>
  </ContentCard>
</template>
