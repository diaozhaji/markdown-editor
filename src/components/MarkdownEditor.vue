<template>
  <div class="markdown-editor">
    <textarea
      v-model="markdownContent"
      class="editor-textarea"
      placeholder="在这里输入 Markdown 内容..."
      @input="updatePreview"
      @scroll="onEditorScroll"
      ref="editor"
    ></textarea>
  </div>
</template>

<script>
export default {
  name: 'MarkdownEditor',
  props: {
    modelValue: {
      type: String,
      default: ''
    }
  },
  emits: ['update:modelValue', 'scroll'],
  data() {
    return {
      markdownContent: this.modelValue
    }
  },
  watch: {
    modelValue(newValue) {
      this.markdownContent = newValue
    }
  },
  methods: {
    updatePreview() {
      this.$emit('update:modelValue', this.markdownContent)
    },
    onEditorScroll(e) {
      this.$emit('scroll', {
        source: 'editor',
        target: e.target
      })
    }
  }
}
</script>

<style scoped>
.markdown-editor {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.editor-textarea {
  width: 100%;
  height: 100%;
  min-height: 400px;
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  resize: none;
  font-family: 'Monaco', 'Consolas', monospace;
  font-size: 14px;
  line-height: 1.5;
  box-sizing: border-box;
}
</style>