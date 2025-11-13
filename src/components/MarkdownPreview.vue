<template>
  <div class="markdown-preview" @scroll="onPreviewScroll">
    <div 
      class="preview-content" 
      v-html="renderedMarkdown"
      ref="previewContent"
    ></div>
  </div>
</template>

<script>
import MarkdownIt from 'markdown-it'

export default {
  name: 'MarkdownPreview',
  props: {
    content: {
      type: String,
      default: ''
    }
  },
  emits: ['scroll'],
  data() {
    return {
      md: new MarkdownIt({
        html: true,
        linkify: true,
        typographer: true,
        breaks: true
      })
    }
  },
  computed: {
    renderedMarkdown() {
      return this.md.render(this.content)
    }
  },
  methods: {
    scrollTo(scrollTop) {
      if (this.$refs.previewContent) {
        this.$el.scrollTop = scrollTop
      }
    },
    onPreviewScroll(e) {
      this.$emit('scroll', {
        source: 'preview',
        target: e.target
      })
    }
  }
}
</script>

<style scoped>
.markdown-preview {
  height: 100%;
  overflow-y: auto;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 16px;
  background-color: #fff;
}

.preview-content {
  min-height: 95%;
}
</style>