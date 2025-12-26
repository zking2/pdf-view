<template>
  <div class="app-container">
    <!-- 文件选择区域 -->
    <div class="upload-section" v-if="!pdfVisible">
      <h1>PDF 预览器</h1>
      <p class="desc">选择本地 PDF 文件或输入在线 PDF 地址进行预览</p>
      
      <div class="input-group">
        <el-input
          v-model="pdfUrl"
          placeholder="输入 PDF 文件 URL"
          size="large"
          clearable
        >
          <template #prepend>URL</template>
        </el-input>
        <el-button type="primary" size="large" @click="loadFromUrl" :disabled="!pdfUrl">
          加载
        </el-button>
      </div>

      <el-divider>或</el-divider>

      <el-upload
        class="upload-area"
        drag
        :auto-upload="false"
        accept=".pdf"
        :on-change="handleFileChange"
        :show-file-list="false"
      >
        <el-icon class="upload-icon"><UploadFilled /></el-icon>
        <div class="upload-text">拖拽 PDF 文件到此处，或 <em>点击上传</em></div>
      </el-upload>
    </div>

    <!-- PDF 预览区域 -->
    <div class="pdf-viewer-wrapper" v-else>
      <PdfViewer :url="currentPdfUrl" :file-name="currentFileName" @close="closePdfViewer" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { UploadFilled } from '@element-plus/icons-vue';
import { ElMessage } from 'element-plus';
import PdfViewer from './components/PdfViewer/index.vue';

const pdfUrl = ref('');
const pdfVisible = ref(false);
const currentPdfUrl = ref('');
const currentFileName = ref('');

const loadFromUrl = () => {
  if (!pdfUrl.value) {
    ElMessage.warning('请输入 PDF 文件 URL');
    return;
  }
  currentPdfUrl.value = pdfUrl.value;
  currentFileName.value = pdfUrl.value.split('/').pop() || 'document.pdf';
  pdfVisible.value = true;
};

const handleFileChange = (file) => {
  if (file.raw.type !== 'application/pdf') {
    ElMessage.error('请选择 PDF 文件');
    return;
  }
  currentPdfUrl.value = URL.createObjectURL(file.raw);
  currentFileName.value = file.name;
  pdfVisible.value = true;
};

const closePdfViewer = () => {
  if (currentPdfUrl.value.startsWith('blob:')) {
    URL.revokeObjectURL(currentPdfUrl.value);
  }
  pdfVisible.value = false;
  currentPdfUrl.value = '';
  currentFileName.value = '';
};
</script>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
</style>

<style scoped>
.app-container { min-height: 100vh; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }

.upload-section {
  max-width: 600px;
  margin: 0 auto;
  padding: 80px 20px;
  text-align: center;
}

h1 { color: #fff; font-size: 2.5rem; margin-bottom: 12px; }
.desc { color: rgba(255, 255, 255, 0.8); font-size: 1rem; margin-bottom: 40px; }

.input-group { display: flex; gap: 12px; margin-bottom: 20px; }
.input-group .el-input { flex: 1; }

.upload-area {
  border: 2px dashed rgba(255, 255, 255, 0.5);
  border-radius: 12px;
  padding: 40px;
  background: rgba(255, 255, 255, 0.1);
  transition: all 0.3s;
}

.upload-area:hover { border-color: #fff; background: rgba(255, 255, 255, 0.15); }

:deep(.el-upload-dragger) {
  background: transparent;
  border: none;
  padding: 0;
}

.upload-icon { font-size: 48px; color: #fff; margin-bottom: 16px; }
.upload-text { color: rgba(255, 255, 255, 0.9); font-size: 14px; }
.upload-text em { color: #fff; font-style: normal; text-decoration: underline; }

:deep(.el-divider__text) { background: transparent; color: rgba(255, 255, 255, 0.7); }
:deep(.el-divider) { border-color: rgba(255, 255, 255, 0.3); }

.pdf-viewer-wrapper { height: 100vh; }
</style>
