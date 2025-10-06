<template>
  <view class="xy-comment">
    <!-- 渐变背景 -->
    <view class="bg-gradient"></view>
    
    <!-- 响应式容器 -->
    <view class="content-wrapper">
      <button class="xy-new-btn" @click="goGitee">
        <text class="btn-icon">💫</text>
        <text class="btn-text">发表时间戳评论</text>
      </button>
      
      <!-- 下拉刷新 -->
      <scroll-view scroll-y refresher-enabled @refresherrefresh="onRefresh" :refresher-triggered="refreshing" class="comment-scroll">
        <view v-if="loading" class="xy-loading">
          <text class="loading-text">加载中...</text>
        </view>
        <view v-else-if="filteredComments.length === 0" class="xy-empty">
          <text class="empty-icon">💬</text>
          <text class="empty-text">暂无评论，快来发表第一条吧！</text>
        </view>
        <view v-else v-for="c in filteredComments" :key="c.id" class="xy-cmt" @click="seekTo(c.time)">
          <view class="comment-bubble">
            <text class="xy-body">{{ c.body }}</text>
            <view class="comment-footer">
              <text class="xy-author">@{{ c.user?.login || c.user?.name || '匿名用户' }}</text>
              <text class="xy-date">{{ formatDate(c.created_at) }}</text>
            </view>
          </view>
        </view>
      </scroll-view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// 使用 Gitee REST API 的 issues 端点
const GITEE_API = 'https://gitee.com/api/v5/repos/yueqizhou/i-fm/issues'
const currentPodcast = ref({ id: 1, title: '未知播客' })
const allIssues = ref([])
const refreshing = ref(false)
const loading = ref(false)

onMounted(() => {
  console.log('comment页面onMounted执行')
  loadPageData()
})

// 加载页面数据
function loadPageData() {
  console.log('开始加载页面数据')
  
  // 首先尝试从全局数据获取
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    console.log('全局数据:', app.globalData)
    if (app.globalData && app.globalData.currentPodcast) {
      currentPodcast.value = app.globalData.currentPodcast
      console.log('从全局数据获取播客信息:', currentPodcast.value)
      loadGiteeData()
      return
    }
  }
  
  console.log('全局数据中没有currentPodcast，使用默认值')
  currentPodcast.value = { id: 1, title: '未知播客' }
  loadGiteeData()
}

// 加载Gitee数据
async function loadGiteeData() {
  if (loading.value) return
  
  try {
    loading.value = true
    console.log('开始请求Gitee API，当前播客ID:', currentPodcast.value.id)
    
    const [error, res] = await new Promise((resolve) => {
      uni.request({
        url: GITEE_API,
        method: 'GET',
        timeout: 15000,
        data: {
          state: 'open',
          sort: 'created',
          direction: 'desc',
          per_page: 100
        },
        success: (res) => resolve([null, res]),
        fail: (error) => resolve([error, null])
      })
    })
    
    if (error) {
      console.error('Gitee API请求失败:', error)
      throw error
    }
    
    console.log('Gitee API响应状态:', res.statusCode)
    
    if (res.statusCode === 200) {
      const issues = res.data || []
      console.log('获取到的issues数量:', issues.length)
      
      allIssues.value = issues.map(i => ({
        id: i.id,
        title: i.title || '',
        body: i.body || '暂无内容',
        user: i.user || { name: '匿名用户' },
        created_at: i.created_at || new Date().toISOString(),
        time: parseTime(i.title)
      }))
      
      console.log('处理后的评论数据:', allIssues.value)
      
    } else {
      console.error('Gitee API返回错误状态:', res.statusCode)
      throw new Error(`HTTP ${res.statusCode}`)
    }
    
  } catch (apiError) {
    console.warn('Gitee API请求失败:', apiError)
    allIssues.value = []
    uni.showToast({ 
      title: '加载评论失败', 
      icon: 'none',
      duration: 2000
    })
  } finally {
    loading.value = false
    refreshing.value = false
  }
}

/* 下拉刷新 */
function onRefresh() {
  refreshing.value = true
  loadGiteeData().finally(() => {
    refreshing.value = false
  })
}

/* 过滤当前播客 */
const filteredComments = computed(() => {
  const currentId = currentPodcast.value.id || 1
  console.log('过滤评论，当前ID:', currentId)
  console.log('所有评论数据数量:', allIssues.value.length)
  
  const filtered = allIssues.value.filter(i => {
    const matches = i.title && i.title.startsWith(`[${currentId}]`)
    return matches
  })
  
  console.log('过滤后的评论数量:', filtered.length)
  return filtered
})

/* 解析时间 */
function parseTime(str) {
  if (!str) return 0
  const m = str.match(/\[(\d+):(\d+)\]/)
  return m ? Number(m[1]) * 60 + Number(m[2]) : 0
}

/* 跳转到指定时间 */
function seekTo(time) {
  const timeData = {
    action: 'seek',
    time: time,
    podcastId: currentPodcast.value.id
  }
  
  if (typeof getApp !== 'undefined') {
    getApp().globalData.seekTime = timeData
  }
  
  uni.navigateBack({
    success: () => {
      setTimeout(() => {
        uni.showToast({ 
          title: `跳转到 ${fmtTime(time)}`, 
          icon: 'success',
          duration: 1500
        })
      }, 300)
    }
  })
}

/* 时间格式化辅助函数 */
function fmtTime(t) {
  const m = Math.floor(t / 60).toString().padStart(2, '0')
  const s = Math.floor(t % 60).toString().padStart(2, '0')
  return `${m}:${s}`
}

/* 日期格式化 */
function formatDate(dateString) {
  try {
    if (!dateString) return '未知时间'
    
    const date = new Date(dateString)
    if (isNaN(date.getTime())) {
      return '日期无效'
    }
    
    const month = date.getMonth() + 1
    const day = date.getDate()
    const hours = date.getHours().toString().padStart(2, '0')
    const minutes = date.getMinutes().toString().padStart(2, '0')
    
    return `${month}-${day} ${hours}:${minutes}`
  } catch (error) {
    console.error('日期格式化错误:', error)
    return '日期错误'
  }
}

/* 跳转到 Gitee 发表评论 */
function goGitee() {
  const { id = 1, title = '未知播客' } = currentPodcast.value
  
  const safeId = id || 1
  const safeTitle = title || '未知播客'
  
  const url = `https://gitee.com/yueqizhou/i-fm/issues/new?issue[title]=[${safeId}] 评论《${encodeURIComponent(safeTitle)}》&issue[body]=在此输入您对当前内容的评论...`
  
  console.log('生成的Gitee链接:', url)
  
  uni.setClipboardData({ 
    data: url, 
    success: () => { 
      uni.showModal({ 
        title: '打开Gitee发表评论',
        content: '评论链接已复制，请在浏览器中打开以发表您的评论',
        confirmText: '知道了',
        showCancel: false 
      }) 
    },
    fail: () => {
      uni.showToast({ title: '复制失败', icon: 'none' })
    }
  })
}
</script>

<style scoped>
.xy-comment{ 
  padding:25px 0; 
  min-height:100vh;
  box-sizing: border-box;
  position: relative;
}

/* 响应式内容容器 */
.content-wrapper {
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
  padding: 0 15px;
  box-sizing: border-box;
}

.bg-gradient {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, #a1c4fd 0%, #c2e9fb 50%, #ffd1ff 100%);
  z-index: -1;
}

.xy-new-btn{ 
  width:100%; 
  background: linear-gradient(45deg, #667eea, #764ba2);
  color:#fff; 
  border:none; 
  border-radius:25px; 
  padding:18px 0; 
  margin-bottom:25px; 
  font-size: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  box-shadow: 0 8px 25px rgba(102,126,234,0.3);
  transition: all 0.3s ease;
}

.xy-new-btn:active {
  transform: scale(0.98);
  box-shadow: 0 4px 15px rgba(102,126,234,0.2);
}

.btn-icon {
  font-size: 18px;
}

.btn-text {
  font-weight: 600;
}

.comment-scroll{ 
  height:calc(100vh - 140px); 
}
.xy-loading {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 120px;
}

.loading-text {
  color: #667eea;
  font-size: 16px;
  font-weight: 600;
}

.xy-empty {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 200px;
  gap: 12px;
}

.empty-icon {
  font-size: 48px;
  opacity: 0.7;
}

.empty-text {
  color: #7f8c8d;
  font-size: 16px;
}

.xy-cmt{ 
  margin-bottom: 20px;
}

.comment-bubble {
  background: rgba(255, 255, 255, 0.95);
  padding: 20px;
  border-radius: 20px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255,255,255,0.3);
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.1);
  transition: all 0.3s ease;
  width: 100%;
  box-sizing: border-box;
}

.xy-cmt:active .comment-bubble {
  transform: scale(0.98);
  background: rgba(255, 255, 255, 0.85);
}

.xy-body{ 
  font-size:15px; 
  color:#2c3e50; 
  line-height:1.6;
  margin-bottom: 12px;
  display: block;
  word-break: break-word;
}

.comment-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.xy-author {
  font-size: 13px;
  color: #667eea;
  font-weight: 600;
}

.xy-date {
  font-size: 12px;
  color: #95a5a6;
}

/* 响应式媒体查询 */
@media (min-width: 768px) {
  .content-wrapper {
    padding: 0 20px;
  }
  
  .xy-new-btn {
    padding: 20px 0;
    font-size: 17px;
  }
  
  .comment-bubble {
    padding: 25px;
  }
  
  .xy-body {
    font-size: 16px;
  }
}

@media (min-width: 1024px) {
  .content-wrapper {
    max-width: 700px;
    padding: 0 25px;
  }
  
  .comment-bubble {
    padding: 30px;
  }
}

/* 超宽屏适配 */
@media (min-width: 1200px) {
  .content-wrapper {
    max-width: 800px;
  }
}
</style>