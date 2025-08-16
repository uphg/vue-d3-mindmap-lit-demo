<template>
  <div class="mindmap-container">
    <div class="controls">
      <div class="control-group">
        <label>边框颜色:</label>
        <input type="color" v-model="nodeStyles.strokeColor" @change="updateNodeStyles" />
      </div>
      <div class="control-group">
        <label>文本颜色:</label>
        <input type="color" v-model="nodeStyles.textColor" @change="updateNodeStyles" />
      </div>
      <div class="control-group">
        <label>背景颜色:</label>
        <input type="color" v-model="nodeStyles.fillColor" @change="updateNodeStyles" />
      </div>
      <div class="control-group">
        <button @click="loadAsyncData" :disabled="loading">
          {{ loading ? '加载中...' : '异步加载数据' }}
        </button>
      </div>
    </div>
    <div ref="mindmapRef" class="mindmap-svg"></div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick } from 'vue'
import * as d3 from 'd3'

const props = defineProps({
  data: {
    type: Object,
    default: () => ({
      name: '根节点',
      children: [
        { name: '子节点1', children: [{ name: '孙子节点1' }] },
        { name: '子节点2', children: [{ name: '孙子节点2' }] }
      ]
    })
  }
})

const emit = defineEmits(['nodeClick', 'asyncLoad'])

const mindmapRef = ref(null)
const loading = ref(false)
const nodeStyles = ref({
  strokeColor: '#333',
  textColor: '#333',
  fillColor: '#fff'
})

let svg = null
let g = null
let zoom = null

// 创建思维导图
const createMindMap = async () => {
  if (!mindmapRef.value) return

  // 清除现有内容
  d3.select(mindmapRef.value).selectAll('*').remove()

  const width = 800
  const height = 600
  const margin = { top: 20, right: 120, bottom: 20, left: 120 }

  svg = d3.select(mindmapRef.value)
    .append('svg')
    .attr('width', width)
    .attr('height', height)
    .style('border', '1px solid #ccc')

  // 添加缩放功能
  zoom = d3.zoom()
    .scaleExtent([0.1, 3])
    .on('zoom', (event) => {
      g.attr('transform', event.transform)
    })

  svg.call(zoom)

  g = svg.append('g')
    .attr('transform', `translate(${margin.left},${margin.top})`)

  // 创建布局
  const treeLayout = d3.tree()
    .size([height - margin.top - margin.bottom, width - margin.left - margin.right])

  const root = d3.hierarchy(props.data)
  treeLayout(root)

  // 绘制连线
  const links = g.selectAll('.link')
    .data(root.links())
    .enter()
    .append('path')
    .attr('class', 'link')
    .attr('d', d3.linkHorizontal()
      .x(d => d.y)
      .y(d => d.x)
    )
    .attr('fill', 'none')
    .attr('stroke', '#999')
    .attr('stroke-width', 2)

  // 绘制节点
  const nodes = g.selectAll('.node')
    .data(root.descendants())
    .enter()
    .append('g')
    .attr('class', 'node')
    .attr('transform', d => `translate(${d.y},${d.x})`)
    .style('cursor', 'pointer')
    .on('click', (event, d) => {
      emit('nodeClick', d.data)
    })

  // 节点矩形
  nodes.append('rect')
    .attr('width', d => Math.max(d.data.name.length * 8, 60))
    .attr('height', 30)
    .attr('x', d => -Math.max(d.data.name.length * 8, 60) / 2)
    .attr('y', -15)
    .attr('rx', 5)
    .attr('ry', 5)
    .attr('fill', nodeStyles.value.fillColor)
    .attr('stroke', nodeStyles.value.strokeColor)
    .attr('stroke-width', 2)

  // 节点文本
  nodes.append('text')
    .attr('dy', 5)
    .attr('text-anchor', 'middle')
    .attr('fill', nodeStyles.value.textColor)
    .text(d => d.data.name)

  // 异步加载指示器
  nodes.filter(d => d.data.hasChildren && !d.data.children)
    .append('circle')
    .attr('cx', d => Math.max(d.data.name.length * 8, 60) / 2 + 10)
    .attr('cy', 0)
    .attr('r', 5)
    .attr('fill', '#ff9800')
    .style('cursor', 'pointer')
    .on('click', async (event, d) => {
      event.stopPropagation()
      await loadNodeChildren(d)
    })
}

// 更新节点样式
const updateNodeStyles = () => {
  if (!g) return

  g.selectAll('.node rect')
    .attr('fill', nodeStyles.value.fillColor)
    .attr('stroke', nodeStyles.value.strokeColor)

  g.selectAll('.node text')
    .attr('fill', nodeStyles.value.textColor)
}

// 异步加载节点子数据
const loadNodeChildren = async (node) => {
  if (loading.value) return
  
  loading.value = true
  try {
    const childrenData = await fetchNodeChildren(node.data.id || node.data.name)
    
    // 更新数据
    if (!node.data.children) {
      node.data.children = []
    }
    node.data.children.push(...childrenData)
    
    // 重新渲染
    await nextTick()
    await createMindMap()
  } catch (error) {
    console.error('加载子节点失败:', error)
  } finally {
    loading.value = false
  }
}

// 模拟异步数据加载
const fetchNodeChildren = async (nodeId) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      const mockData = [
        { name: `${nodeId}的子节点1` },
        { name: `${nodeId}的子节点2` },
        { name: `${nodeId}的子节点3` }
      ]
      resolve(mockData)
    }, 1000)
  })
}

// 加载异步数据
const loadAsyncData = async () => {
  loading.value = true
  try {
    emit('asyncLoad')
    // 这里可以触发父组件进行异步数据加载
  } finally {
    loading.value = false
  }
}

// 监听数据变化
watch(() => props.data, async () => {
  await nextTick()
  await createMindMap()
}, { deep: true })

onMounted(async () => {
  await createMindMap()
})

// 暴露方法给父组件
defineExpose({
  createMindMap,
  loadAsyncData
})
</script>

<style scoped>
.mindmap-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.controls {
  display: flex;
  gap: 20px;
  padding: 10px;
  background: #f5f5f5;
  border-bottom: 1px solid #ddd;
}

.control-group {
  display: flex;
  align-items: center;
  gap: 5px;
}

.control-group label {
  font-size: 14px;
  font-weight: bold;
}

.control-group input[type="color"] {
  width: 30px;
  height: 30px;
  border: none;
  border-radius: 3px;
  cursor: pointer;
}

.control-group button {
  padding: 5px 10px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 3px;
  cursor: pointer;
}

.control-group button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.mindmap-svg {
  flex: 1;
  overflow: auto;
}
</style>