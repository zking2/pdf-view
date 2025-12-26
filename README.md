# Vue3 PDF 预览器

基于 Vue 3 + Vite + Element Plus + PDF.js 的 PDF 文件预览组件。

## 功能特性

- 📄 支持本地 PDF 文件拖拽上传
- 🔗 支持在线 PDF URL 加载
- 📑 页面缩略图导航
- 🔍 文档内容搜索高亮
- 🔎 缩放控制 (50% - 300%)
- ⬇️ PDF 文件下载
- 🖱️ 滚轮翻页

## 安装

```bash
npm install
```

## 开发

```bash
npm run dev
```

## 构建

```bash
npm run build
```

## 组件使用

```vue
<template>
  <PdfViewer 
    :url="pdfUrl" 
    :file-name="fileName" 
    @close="handleClose" 
  />
</template>

<script setup>
import PdfViewer from '@/components/PdfViewer/index.vue'

const pdfUrl = 'https://example.com/sample.pdf'
const fileName = 'sample.pdf'
const handleClose = () => { /* 关闭逻辑 */ }
</script>
```

## Props

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| url | String | 是 | PDF 文件地址 |
| fileName | String | 否 | 显示的文件名 |

## Events

| 事件 | 说明 |
|------|------|
| close | 点击关闭按钮时触发 |

## 技术栈

- Vue 3
- Vite
- Element Plus
- pdfjs-dist
- file-saver
