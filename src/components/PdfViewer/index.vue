<template>
  <div class="pdf-viewer-container">
    <div class="pdf-main">
      <!-- Toolbar -->
      <div class="pdf-toolbar">
        <div class="left-controls">
          <el-button @click="showSidebar = !showSidebar" text class="menu-btn">
            <el-icon><Menu /></el-icon>
          </el-button>
          <el-divider direction="vertical" />
          <span class="file-name" v-if="fileName" :title="fileName">{{ fileName }}</span>
        </div>
        
        <div class="center-controls">
          <el-button-group class="page-controls">
            <el-button @click="prevPage" :disabled="currentPage <= 1" size="small">
              <el-icon><ArrowLeft /></el-icon>
            </el-button>
            <div class="page-input">
              <el-input-number 
                v-model="currentPage" 
                :min="1" 
                :max="pageCount > 0 ? pageCount : 1" 
                size="small" 
                :controls="false"
                @change="handlePageChange"
                class="page-number-input"
              />
              <span class="page-count">/ {{ pageCount }}</span>
            </div>
            <el-button @click="nextPage" :disabled="currentPage >= pageCount" size="small">
              <el-icon><ArrowRight /></el-icon>
            </el-button>
          </el-button-group>
        </div>

        <div class="right-controls">
          <el-button-group class="zoom-controls">
            <el-button @click="zoomOut" size="small" :disabled="scale <= 0.5">
              <el-icon><ZoomOut /></el-icon>
            </el-button>
            <span class="zoom-level">{{ Math.round(scale * 100) }}%</span>
            <el-button @click="zoomIn" size="small" :disabled="scale >= 3.0">
              <el-icon><ZoomIn /></el-icon>
            </el-button>
          </el-button-group>
          
          <el-divider direction="vertical" />
          
          <div class="search-box">
            <el-input
              v-model="searchQuery"
              placeholder="搜索文档内容"
              size="small"
              @keyup.enter="search"
              clearable
              @clear="clearSearch"
              style="width: 200px;"
            >
              <template #suffix>
                <el-icon @click="search" style="cursor: pointer;"><Search /></el-icon>
              </template>
            </el-input>
            <div v-if="searchResults.length > 0" class="search-nav">
              <el-button size="small" text @click="prevMatch">
                <el-icon><ArrowUp /></el-icon>
              </el-button>
              <span class="search-count">{{ currentMatchIndex + 1 }} / {{ searchResults.length }}</span>
              <el-button size="small" text @click="nextMatch">
                <el-icon><ArrowDown /></el-icon>
              </el-button>
            </div>
          </div>

          <el-divider direction="vertical" />

          <el-button @click="downloadPdf" text circle title="下载">
            <el-icon><Download /></el-icon>
          </el-button>
          <el-divider direction="vertical" />

          <el-button @click="$emit('close')" text circle>
            <el-icon><Close /></el-icon>
          </el-button>
        </div>
      </div>

      <!-- Content Wrapper -->
      <div class="content-wrapper">
        <!-- Sidebar -->
        <div class="pdf-sidebar" :class="{ 'is-collapsed': !showSidebar }">
          <div class="thumbnails-container">
            <div
              v-for="page in pageCount"
              :key="page"
              class="thumbnail-item"
              :class="{ active: currentPage === page }"
              @click="goToPage(page)"
            >
              <canvas :ref="el => setThumbnailRef(el, page)" class="thumbnail-canvas"></canvas>
              <span class="page-number">{{ page }}</span>
            </div>
          </div>
        </div>

        <!-- PDF Canvas -->
        <div class="pdf-content" ref="pdfContent" v-loading="loading" @wheel="handleWheel">
          <div class="canvas-wrapper">
            <canvas ref="mainCanvas"></canvas>
            <div ref="textLayerDiv" class="textLayer"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, shallowRef, onMounted, watch, nextTick, onBeforeUnmount } from 'vue';
import { getDocument, GlobalWorkerOptions } from 'pdfjs-dist';
import { TextLayer } from 'pdfjs-dist/build/pdf.mjs';
import pdfjsWorker from 'pdfjs-dist/build/pdf.worker.min.mjs?url';
import { ArrowLeft, ArrowRight, ZoomIn, ZoomOut, Menu, Close, Search, ArrowUp, ArrowDown, Download } from '@element-plus/icons-vue';
import { saveAs } from 'file-saver';

GlobalWorkerOptions.workerSrc = pdfjsWorker;

const emit = defineEmits(['close']);
const props = defineProps({
  url: { type: String, required: true },
  fileName: { type: String, default: '' }
});

const pdfDoc = shallowRef(null);
const currentPage = ref(1);
const pageCount = ref(0);
const scale = ref(1.0);
const loading = ref(false);
const showSidebar = ref(true);
const searchQuery = ref('');
const searchResults = ref([]);
const currentMatchIndex = ref(-1);

const mainCanvas = ref(null);
const pdfContent = ref(null);
const textLayerDiv = ref(null);
const thumbnailRefs = ref({});
let scrollTimeout = null;

const setThumbnailRef = (el, page) => { if (el) thumbnailRefs.value[page] = el; };

const loadPdf = async () => {
  if (!props.url) return;
  loading.value = true;
  try {
    const loadingTask = getDocument({ url: props.url });
    pdfDoc.value = await loadingTask.promise;
    pageCount.value = pdfDoc.value.numPages;
    await renderPage(currentPage.value);
    setTimeout(renderThumbnails, 500);
  } catch (error) {
    console.error('Error loading PDF:', error);
  } finally {
    loading.value = false;
  }
};

const renderPage = async (num) => {
  if (!pdfDoc.value) return;
  try {
    const page = await pdfDoc.value.getPage(num);
    const viewport = page.getViewport({ scale: scale.value });
    const canvas = mainCanvas.value;
    const context = canvas.getContext('2d');
    const dpr = window.devicePixelRatio || 1;
    canvas.height = viewport.height * dpr;
    canvas.width = viewport.width * dpr;
    canvas.style.height = viewport.height + 'px';
    canvas.style.width = viewport.width + 'px';
    context.scale(dpr, dpr);
    await page.render({ canvasContext: context, viewport }).promise;

    if (textLayerDiv.value) {
      const textContent = await page.getTextContent();
      textLayerDiv.value.innerHTML = '';
      textLayerDiv.value.style.height = viewport.height + 'px';
      textLayerDiv.value.style.width = viewport.width + 'px';
      textLayerDiv.value.style.setProperty('--scale-factor', scale.value);
      const textLayer = new TextLayer({ textContentSource: textContent, container: textLayerDiv.value, viewport });
      await textLayer.render();
      highlightMatches();
    }
  } catch (error) {
    console.error('Error rendering page:', error);
  }
};

const renderThumbnails = async () => {
  if (!pdfDoc.value) return;
  for (let i = 1; i <= pageCount.value; i++) {
    const canvas = thumbnailRefs.value[i];
    if (canvas) {
      try {
        const page = await pdfDoc.value.getPage(i);
        const viewport = page.getViewport({ scale: 0.2 });
        const context = canvas.getContext('2d');
        canvas.height = viewport.height;
        canvas.width = viewport.width;
        page.render({ canvasContext: context, viewport });
      } catch (e) { console.warn(`Error rendering thumbnail for page ${i}`, e); }
    }
  }
};

const handlePageChange = (val) => { if (val >= 1 && val <= pageCount.value) goToPage(val); };

const goToPage = (num) => {
  currentPage.value = num;
  renderPage(num);
  if (pdfContent.value) pdfContent.value.scrollTop = 0;
  nextTick(() => {
    const thumbnailCanvas = thumbnailRefs.value[num];
    if (thumbnailCanvas?.parentElement) thumbnailCanvas.parentElement.scrollIntoView({ behavior: 'smooth', block: 'center' });
  });
};

const prevPage = () => { if (currentPage.value > 1) goToPage(currentPage.value - 1); };
const nextPage = () => { if (currentPage.value < pageCount.value) goToPage(currentPage.value + 1); };
const zoomIn = () => { if (scale.value < 3.0) { scale.value += 0.1; renderPage(currentPage.value); } };
const zoomOut = () => { if (scale.value > 0.5) { scale.value -= 0.1; renderPage(currentPage.value); } };

const handleWheel = (event) => {
  if (!pdfContent.value) return;
  const { scrollTop, scrollHeight, clientHeight } = pdfContent.value;
  const isAtTopNow = scrollTop === 0;
  const isAtBottomNow = scrollTop + clientHeight >= scrollHeight - 5;
  if (scrollTimeout) clearTimeout(scrollTimeout);
  scrollTimeout = setTimeout(() => {
    if (event.deltaY < 0 && isAtTopNow && currentPage.value > 1) prevPage();
    else if (event.deltaY > 0 && isAtBottomNow && currentPage.value < pageCount.value) nextPage();
  }, 100);
};

const search = async () => {
  if (!searchQuery.value || !pdfDoc.value) return;
  loading.value = true;
  searchResults.value = [];
  currentMatchIndex.value = -1;
  try {
    const query = searchQuery.value.toLowerCase();
    for (let i = 1; i <= pageCount.value; i++) {
      const page = await pdfDoc.value.getPage(i);
      const textContent = await page.getTextContent();
      const text = textContent.items.map(item => item.str).join(' ');
      if (text.toLowerCase().includes(query)) searchResults.value.push({ page: i });
    }
    if (searchResults.value.length > 0) { currentMatchIndex.value = 0; goToPage(searchResults.value[0].page); }
  } catch (error) { console.error('Search error:', error); }
  finally { loading.value = false; }
};

const nextMatch = () => {
  if (searchResults.value.length === 0) return;
  currentMatchIndex.value = (currentMatchIndex.value + 1) % searchResults.value.length;
  goToPage(searchResults.value[currentMatchIndex.value].page);
};

const prevMatch = () => {
  if (searchResults.value.length === 0) return;
  currentMatchIndex.value = (currentMatchIndex.value - 1 + searchResults.value.length) % searchResults.value.length;
  goToPage(searchResults.value[currentMatchIndex.value].page);
};

const clearSearch = () => { searchQuery.value = ''; searchResults.value = []; currentMatchIndex.value = -1; };

const highlightMatches = () => {
  if (!textLayerDiv.value || !searchQuery.value) return;
  const query = searchQuery.value.toLowerCase();
  textLayerDiv.value.querySelectorAll('span').forEach(span => {
    const text = span.textContent;
    if (text.toLowerCase().includes(query)) {
      span.innerHTML = text.replace(new RegExp(`(${query})`, 'gi'), '<span class="highlight">$1</span>');
    }
  });
};

const downloadPdf = async () => {
  if (!props.url) return;
  try {
    const response = await fetch(props.url);
    const blob = await response.blob();
    saveAs(blob, props.fileName || 'document.pdf');
  } catch (error) { console.error('Download failed:', error); }
};

watch(() => props.url, () => loadPdf());
onMounted(() => loadPdf());
onBeforeUnmount(() => { if (scrollTimeout) clearTimeout(scrollTimeout); });
</script>

<style scoped>
.pdf-viewer-container { display: flex; height: 100vh; background-color: #f5f7fa; border-radius: 4px; overflow: hidden; }
.content-wrapper { flex: 1; display: flex; overflow: hidden; min-height: 0; }
.pdf-sidebar { margin: 10px 0; width: 180px; background-color: #fff; border-right: 1px solid #f0eeee; display: flex; flex-direction: column; transition: width 0.3s ease; }
.pdf-sidebar.is-collapsed { width: 0; overflow: hidden; border-right: none; }
.thumbnails-container { flex: 1; overflow-y: auto; padding: 0 10px; scrollbar-width: thin; }
.thumbnail-item { margin-bottom: 12px; cursor: pointer; text-align: center; border: 2px solid transparent; padding: 6px; border-radius: 4px; transition: all 0.2s ease; }
.thumbnail-item:hover, .thumbnail-item.active { border-color: #409eff; }
.thumbnail-canvas { width: 100%; background: white; }
.page-number { display: block; font-size: 12px; color: #95a5a6; margin-top: 5px; }
.pdf-main { flex: 1; display: flex; flex-direction: column; overflow: hidden; background: white; }
.pdf-toolbar { height: 56px; background-color: #fff; border-bottom: 1px solid #e4e7ed; display: flex; align-items: center; justify-content: space-between; padding: 0 16px; box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05); }
.left-controls, .center-controls, .right-controls { display: flex; align-items: center; gap: 12px; }
.left-controls { flex: 1; min-width: 0; }
.center-controls { flex: 0 0 auto; }
.right-controls { flex: 1; justify-content: flex-end; }
.menu-btn { color: #606266; }
.file-name { font-size: 14px; font-weight: 500; color: #303133; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; max-width: 300px; }
.page-controls, .zoom-controls { box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1); border-radius: 4px; }
.page-input { display: flex; align-items: center; gap: 6px; padding: 0 8px; background: white; }
.page-number-input { width: 60px; }
.page-number-input :deep(.el-input__inner) { text-align: center; padding: 0 5px; }
.page-count { font-size: 14px; color: #606266; white-space: nowrap; }
.zoom-level { min-width: 50px; text-align: center; font-size: 13px; color: #606266; padding: 0 8px; background: white; }
.search-box { display: flex; align-items: center; gap: 8px; }
.search-nav { display: flex; align-items: center; gap: 4px; font-size: 12px; color: #909399; white-space: nowrap; }
.search-count { padding: 0 4px; }
.pdf-content { flex: 1; overflow: auto; display: flex; justify-content: center; padding: 20px; scrollbar-width: thin; scrollbar-color: #cbd5e0 #e9ecef; }
.canvas-wrapper { position: relative; background-color: #fff; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15); max-width: 100%; height: fit-content; }
.canvas-wrapper canvas { display: block; max-width: 100%; height: auto; }
:deep(.textLayer) { position: absolute; left: 0; top: 0; right: 0; bottom: 0; overflow: hidden; opacity: 0.2; line-height: 1.0; }
:deep(.textLayer > span) { color: transparent; position: absolute; white-space: pre; cursor: text; transform-origin: 0% 0%; }
:deep(.textLayer ::selection) { background: rgba(0, 0, 255, 1); color: transparent; }
:deep(.textLayer .highlight) { background-color: #ffdd00; color: transparent; }
:deep(.el-divider--vertical) { height: 20px; margin: 0 8px; }
:deep(.el-button-group) { display: flex; align-items: center; }
:deep(.el-loading-mask) { background-color: rgba(255, 255, 255, 0.8); }
</style>
