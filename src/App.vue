<template>
  <div id="app">
    <header class="header">
      <h1>📝 Markdown 编辑器</h1>
    </header>
    
    <div class="editor-container">
      <div class="editor-panel">
        <div class="panel-header">编辑器</div>
        <MarkdownEditor 
          v-model="markdownText" 
          @scroll="handleScroll"
          ref="editor"
        />
      </div>
      
      <div class="preview-panel">
        <div class="panel-header">预览</div>
        <MarkdownPreview 
          :content="markdownText" 
          @scroll="handleScroll"
          ref="preview"
        />
      </div>
    </div>
  </div>
</template>

<script>
import MarkdownEditor from './components/MarkdownEditor.vue'
import MarkdownPreview from './components/MarkdownPreview.vue'

export default {
  name: 'App',
  components: {
    MarkdownEditor,
    MarkdownPreview
  },
  data() {
    return {
      markdownText: `# 欢迎使用 Markdown 编辑器！

## 功能特性

- ✨ 实时预览
- 🎨 美观的界面设计
- 📱 响应式布局
- ⚡ 快速渲染

## 语法示例

### 文本格式

**粗体文本** 和 *斜体文本*

~~删除线文本~~

### 列表

#### 无序列表
- 项目一
- 项目二
  - 子项目 A
  - 子项目 B

#### 有序列表
1. 第一步
2. 第二步
3. 第三步

### 引用

> 这是一段引用文字。
> 可以有多行。

### 代码

行内代码：\`console.log('Hello, World!')\`

代码块：
\`\`\`javascript
function greet(name) {
  console.log(\`Hello, \${name}!\`);
}

greet('World');
\`\`\`

### 链接和图片

[访问 GitHub](https://github.com)

### 表格

| 姓名 | 年龄 | 职业 |
|------|------|------|
| 张三 | 25   | 工程师 |
| 李四 | 30   | 设计师 |

---

开始编辑左侧区域，右侧会实时显示渲染效果！`
    }
  },
  methods: {
    handleScroll(event) {
      const { source, target } = event;
      
      // 计算当前滚动比例
      const scrollPercentage = target.scrollTop / (target.scrollHeight - target.clientHeight);
      
      // 同步到另一个面板
      if (source === 'editor') {
        // 从编辑器滚动，同步到预览
        this.$nextTick(() => {
          if (this.$refs.preview) {
            const previewElement = this.$refs.preview.$el;
            const maxScroll = previewElement.scrollHeight - previewElement.clientHeight;
            previewElement.scrollTop = scrollPercentage * maxScroll;
          }
        });
      } else if (source === 'preview') {
        // 从预览滚动，同步到编辑器
        this.$nextTick(() => {
          if (this.$refs.editor && this.$refs.editor.$refs.editor) {
            const editorElement = this.$refs.editor.$refs.editor;
            const maxScroll = editorElement.scrollHeight - editorElement.clientHeight;
            editorElement.scrollTop = scrollPercentage * maxScroll;
          }
        });
      }
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  padding: 16px;
  background-color: #f5f5f5;
  border-bottom: 1px solid #ddd;
}

.header h1 {
  text-align: center;
  color: #333;
}

.editor-container {
  flex: 1;
  display: flex;
  gap: 16px;
  padding: 16px;
  overflow: hidden;
}

.editor-panel, .preview-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.panel-header {
  padding: 8px 16px;
  background-color: #f8f9fa;
  border: 1px solid #ddd;
  border-bottom: none;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
  font-weight: bold;
  color: #495057;
}
</style>