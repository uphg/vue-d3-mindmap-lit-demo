<template>
  <div class="mindmap-demo">
    <h1>思维导图预览 Demo</h1>
    
    <div class="demo-section">
      <h2>功能说明</h2>
      <ul>
        <li>节点支持调节边框颜色、文本颜色、背景颜色</li>
        <li>节点支持异步加载子节点数据</li>
        <li>支持缩放和拖拽操作</li>
        <li>点击橙色圆点可异步加载子节点</li>
      </ul>
    </div>

    <MindMapViewer 
      :data="mindMapData" 
      @nodeClick="handleNodeClick"
      @asyncLoad="handleAsyncLoad"
      ref="mindmapViewer"
    />

    <div class="demo-actions">
      <button @click="resetData">重置数据</button>
      <button @click="loadSampleData">加载示例数据</button>
      <button @click="addRandomNode">添加随机节点</button>
    </div>

    <div class="info-panel" v-if="selectedNode">
      <h3>选中节点信息</h3>
      <p><strong>名称:</strong> {{ selectedNode.name }}</p>
      <p v-if="selectedNode.description">
        <strong>描述:</strong> {{ selectedNode.description }}
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import MindMapViewer from '@/components/MindMapViewer.vue'

const mindmapViewer = ref(null)
const selectedNode = ref(null)

// 初始思维导图数据
const mindMapData = reactive({
  name: '项目思维导图',
  description: '这是一个示例思维导图',
  hasChildren: true,
  children: [
    {
      name: '前端技术',
      description: 'Vue3 + D3.js 技术栈',
      hasChildren: true,
      children: [
        { name: 'Vue3 Composition API', description: '使用 Composition API 构建组件' },
        { name: 'D3.js v7', description: '数据可视化库' },
        { name: '响应式设计', description: '支持颜色主题切换' }
      ]
    },
    {
      name: '功能特性',
      description: '思维导图核心功能',
      hasChildren: true,
      children: [
        { name: '节点样式', description: '支持自定义节点颜色' },
        { name: '异步加载', description: '支持动态加载子节点' },
        { name: '交互操作', description: '缩放、拖拽、点击等' }
      ]
    },
    {
      name: '使用示例',
      description: '如何使用这个组件',
      hasChildren: true
    }
  ]
})

// 处理节点点击事件
const handleNodeClick = (node) => {
  selectedNode.value = node
  console.log('点击节点:', node)
}

// 处理异步加载事件
const handleAsyncLoad = async () => {
  console.log('开始异步加载数据...')
  // 这里可以触发实际的异步数据加载
}

// 重置数据
const resetData = () => {
  mindMapData.name = '项目思维导图'
  mindMapData.description = '这是一个示例思维导图'
  mindMapData.children = [
    {
      name: '前端技术',
      description: 'Vue3 + D3.js 技术栈',
      children: [
        { name: 'Vue3 Composition API' },
        { name: 'D3.js v7' }
      ]
    }
  ]
  selectedNode.value = null
}

// 加载示例数据
const loadSampleData = async () => {
  const sampleData = {
    name: '完整示例',
    description: '包含所有功能的完整示例',
    children: [
      {
        name: '技术架构',
        description: '系统技术栈说明',
        children: [
          { name: '前端框架: Vue3' },
          { name: '可视化: D3.js v7' },
          { name: '样式: CSS3 + Flexbox' }
        ]
      },
      {
        name: '组件功能',
        description: '核心功能模块',
        children: [
          { name: '节点渲染' },
          { name: '样式控制' },
          { name: '交互处理' },
          { name: '异步加载' }
        ]
      },
      {
        name: '扩展功能',
        description: '未来可扩展的功能',
        hasChildren: true
      }
    ]
  }
  
  Object.assign(mindMapData, sampleData)
  
  // 重新渲染思维导图
  if (mindmapViewer.value) {
    await mindmapViewer.value.createMindMap()
  }
}

// 添加随机节点
const addRandomNode = () => {
  const randomNames = [
    '新功能', '优化点', '待办事项', 'bug修复', 
    '性能优化', '用户体验', '代码重构', '测试用例'
  ]
  
  const newNode = {
    name: randomNames[Math.floor(Math.random() * randomNames.length)],
    description: `这是通过按钮添加的随机节点`
  }
  
  if (!mindMapData.children) {
    mindMapData.children = []
  }
  mindMapData.children.push(newNode)
}
</script>

<style scoped>
.mindmap-demo {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.mindmap-demo h1 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
}

.demo-section {
  margin-bottom: 20px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 5px;
}

.demo-section h2 {
  margin-top: 0;
  color: #495057;
}

.demo-section ul {
  margin: 0;
  padding-left: 20px;
}

.demo-section li {
  margin-bottom: 5px;
  color: #6c757d;
}

.demo-actions {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.demo-actions button {
  padding: 8px 16px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.2s;
}

.demo-actions button:hover {
  background: #0056b3;
}

.info-panel {
  margin-top: 20px;
  padding: 15px;
  background: #e9ecef;
  border-radius: 5px;
}

.info-panel h3 {
  margin-top: 0;
  color: #495057;
}

.info-panel p {
  margin: 5px 0;
  color: #6c757d;
}

.mindmap-viewer {
  border: 1px solid #dee2e6;
  border-radius: 5px;
  overflow: hidden;
}
</style>