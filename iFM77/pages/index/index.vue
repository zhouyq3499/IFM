<template>
  <view class="xy-list">
    <view class="bg-gradient"></view>

    <scroll-view
      scroll-y
      refresher-enabled
      @refresherrefresh="onRefresh"
      :refresher-triggered="refreshing"
    >
      <view class="content-wrapper">
        <view class="header-section">
          <text class="app-title">iFM 播客</text>
          <text class="app-subtitle">发现精彩声音</text>
          
          <!-- 搜索栏 -->
          <view class="search-bar">
            <view class="search-input" @click="focusSearch">
              <text class="search-icon">🔍</text>
              <input 
                class="search-field" 
                placeholder="搜索播客内容..." 
                placeholder-class="search-placeholder"
                v-model="searchKeyword"
                @confirm="onSearch"
                @focus="onSearchFocus"
                @blur="onSearchBlur"
                :focus="isSearchFocused"
              />
              <text 
                v-if="searchKeyword" 
                class="clear-icon"
                @click.stop="clearSearch"
              >×</text>
            </view>
          </view>
        </view>

        <view
          v-for="item in filteredList"
          :key="item.id"
          class="xy-card"
          @click="goPlay(item)"
        >
          <view class="card-bg"></view>
          <image class="xy-cover" :src="item.pic" mode="aspectFill" />
          <view class="xy-info">
            <text class="xy-title">{{ item.title }}</text>
            <text class="xy-desc">{{ item.desc }}</text>
            <view class="xy-meta">
              <view class="meta-item">
                <text class="icon">⏱</text>
                <text class="xy-duration">{{ fmtTime(item.duration) }}</text>
              </view>
              <view class="meta-item">
                <text class="icon">❤️</text>
                <text class="xy-likes">{{ item.likes }}</text>
              </view>
            </view>
          </view>
          <view class="play-indicator">
            <text class="play-icon">▶</text>
          </view>
        </view>
        
        <!-- 搜索结果为空提示 -->
        <view v-if="searchKeyword && filteredList.length === 0" class="empty-result">
          <text class="empty-text">没有找到相关播客内容</text>
        </view>
      </view>
    </scroll-view>

    <!-- 迷你播放器 -->
    <view
      v-if="miniPlayer.show && miniPlayer.currentItem"
      class="mini-player-wrapper"
      @click="openPlayer"
    >
      <view class="mini-player">
        <view
          class="mini-progress"
          :style="{ width: miniPlayer.progress + '%' }"
        ></view>
        <view class="mini-content">
          <image
            class="mini-cover"
            :src="miniPlayer.currentItem.pic"
            mode="aspectFill"
          />
          <view class="mini-info">
            <text class="mini-title">{{ miniPlayer.currentItem.title }}</text>
            <text class="mini-desc">{{ miniPlayer.currentItem.desc }}</text>
          </view>
          <view class="mini-controls">
            <button class="mini-btn" @click.stop="toggleMiniPlay">
              <text class="mini-icon">{{ miniPlayer.playing ? '⏸' : '▶' }}</text>
            </button>
            <button class="mini-btn" @click.stop="nextTrack">
              <text class="mini-icon">⏭</text>
            </button>
          </view>
        </view>
      </view>
    </view>

    <!-- 底部导航栏 -->
    <view class="tab-bar">
      <view class="tab-item active" @click="switchTab('index')">
        <text class="tab-text">首页</text>
      </view>
      <view class="tab-item" @click="switchTab('profile')">
        <text class="tab-text">我的</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { onShow, onHide } from '@dcloudio/uni-app'

/* --------------------  音频列表  -------------------- */
const list = ref([
  {
    id: 1,
    title: '岩中花述',
    desc: '在她人的故事里，遇见了自己',
    audioUrl: '/static/audio/yujianziji.mp3',
    pic: '/static/pic/yujianziji.jpg',
    duration: 107,
    likes: 324
  },
  {
    id: 2,
    title: '红楼小观园',
    desc: '薛宝钗×甄嬛：顶级INFJ的黑化',
    audioUrl: '/static/audio/XueBaochaiZhenHuan.mp3',
    pic: '/static/pic/hlmzh.jpg',
    duration: 180,
    likes: 224
  },
  {
    id: 3,
    title: '浪浪山小妖怪',
    desc: '做一辈子Nobody，有什么关系？',
    audioUrl: '/static/audio/langlangshanxiaoyaoguai.mp3',
    pic: '/static/pic/langlangshan.jpg',
    duration: 260,
    likes: 543
  },
  {
    id: 4,
    title: '独树不成林',
    desc: '当代伊朗如何颠覆什叶派伊斯兰？',
    audioUrl: '/static/audio/yilangyisilan.mp3',
    pic: '/static/pic/yilysl.jpg',
    duration: 201,
    likes: 123
  },
  {
    id: 5,
    title: '资讯早7点',
    desc: '0930 中秋月最圆时刻为7日11时48分、乾隆花园正式开放',
    audioUrl: '/static/audio/zixuanzao7dian.mp3',
    pic: '/static/pic/zxz7d.jpg',
    duration: 96,
    likes: 58
  }
])

/* --------------------  搜索功能  -------------------- */
const searchKeyword = ref('')
const isSearchFocused = ref(false)

// 计算属性：过滤列表
const filteredList = computed(() => {
  if (!searchKeyword.value) {
    return list.value
  }
  const keyword = searchKeyword.value.toLowerCase()
  return list.value.filter(item => 
    item.title.toLowerCase().includes(keyword) || 
    item.desc.toLowerCase().includes(keyword)
  )
})

function onSearch() {
  console.log('搜索关键词:', searchKeyword.value)
  // 这里可以添加搜索逻辑，比如调用搜索API
}

function clearSearch() {
  searchKeyword.value = ''
  isSearchFocused.value = false
}

function focusSearch() {
  isSearchFocused.value = true
}

function onSearchFocus() {
  console.log('搜索框获得焦点')
  isSearchFocused.value = true
}

function onSearchBlur() {
  console.log('搜索框失去焦点')
  // 不要立即设置为 false，让清除按钮等操作完成
  setTimeout(() => {
    isSearchFocused.value = false
  }, 200)
}

/* --------------------  状态  -------------------- */
const refreshing = ref(false)
const backgroundAudioManager = ref(null)
const playlist = ref([...list.value])
let currentTrackIndex = 0

const miniPlayer = ref({
  show: false,
  playing: false,
  currentItem: null,
  progress: 0,
  currentTime: 0,
  duration: 0
})

const isInPlayerPage = ref(false)
let lastBackFromPlayer = 0

/* --------------------  生命周期  -------------------- */
onMounted(() => {
  console.log('🏠 首页初始化')
  initBackgroundAudio()
  loadMiniPlayerState()
  setTimeout(() => testAudioSystem(), 2000)
})

onShow(() => {
  console.log('首页显示 - 检查是否从播放页返回')
  /* 用时间戳判断播放页是否已真正返回 */
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (app.globalData?.backFromPlayerTime > lastBackFromPlayer) {
      lastBackFromPlayer = app.globalData.backFromPlayerTime
      isInPlayerPage.value = false
      console.log('✅ 已确认播放页返回，复位 isInPlayerPage')
      
      // 从播放页返回时，恢复首页音频音量，静音播放页音频
      if (app.globalData.updatedPlayerState) {
        const state = app.globalData.updatedPlayerState
        console.log('🔄 从播放页返回，同步状态并切换音频')
        
        // 同步播放状态
        miniPlayer.value.playing = state.playing
        miniPlayer.value.currentTime = state.currentTime
        miniPlayer.value.progress = state.progress
        miniPlayer.value.duration = state.duration
        
        // 恢复首页音频音量
        if (backgroundAudioManager.value) {
          setBackgroundAudioVolume(1.0)
          console.log('🔊 首页显示，恢复首页音频音量')
        }
        
        // 如果正在播放，确保首页音频在播放
        if (state.playing && backgroundAudioManager.value) {
          console.log('▶️ 从播放页返回，确保首页音频播放')
          setTimeout(() => {
            if (backgroundAudioManager.value && !miniPlayer.value.playing) {
              syncToBackgroundAudio()
              backgroundAudioManager.value.play()
              miniPlayer.value.playing = true
            }
          }, 300)
        }
      }
    }
  }
  syncFromGlobalData()
})

onHide(() => {
  console.log('首页隐藏 - 保存播放状态')
  saveMiniPlayerState()
})

onUnmounted(() => {
  if (backgroundAudioManager.value) {
    try {
      backgroundAudioManager.value.destroy()
    } catch (error) {
      console.log('销毁音频失败:', error)
    }
  }
})

/* --------------------  音频初始化  -------------------- */
function initBackgroundAudio() {
  // 直接使用降级方案，避免小程序权限问题
  console.log('ℹ️ 使用普通音频上下文方案')
  initFallbackAudio()
}

/* 设置后台音频音量 */
function setBackgroundAudioVolume(volume) {
  if (backgroundAudioManager.value) {
    try {
      // 检查是否支持 volume 属性
      if (typeof backgroundAudioManager.value.volume !== 'undefined') {
        backgroundAudioManager.value.volume = volume
        console.log(`🔊 设置后台音频音量: ${volume}`)
      } else {
        console.log('ℹ️ 当前环境不支持直接设置音量')
      }
    } catch (error) {
      console.log('❌ 设置后台音频音量失败:', error)
    }
  }
}

/* 降级方案 - 使用 InnerAudioContext */
function initFallbackAudio() {
  try {
    backgroundAudioManager.value = uni.createInnerAudioContext()
    console.log('✅ 使用普通音频上下文')
    
    // 设置音频行为
    backgroundAudioManager.value.obeyMuteSwitch = false
    
    backgroundAudioManager.value.onPlay(() => {
      console.log('🎵 音频开始播放')
      miniPlayer.value.playing = true
      // 如果在首页，恢复音量
      if (!isInPlayerPage.value) {
        setBackgroundAudioVolume(1.0)
      }
      updateGlobalPlayerState()
      saveMiniPlayerState()
    })
    
    backgroundAudioManager.value.onPause(() => {
      console.log('⏸️ 音频暂停')
      miniPlayer.value.playing = false
      updateGlobalPlayerState()
      saveMiniPlayerState()
    })
    
    backgroundAudioManager.value.onEnded(() => {
      console.log('🔚 音频播放结束')
      miniPlayer.value.playing = false
      miniPlayer.value.progress = 0
      miniPlayer.value.currentTime = 0
      updateGlobalPlayerState()
      nextTrack()
    })
    
    backgroundAudioManager.value.onTimeUpdate(() => {
      if (backgroundAudioManager.value) {
        const ct = Math.floor(backgroundAudioManager.value.currentTime)
        const dur = Math.floor(backgroundAudioManager.value.duration) || (miniPlayer.value.currentItem ? miniPlayer.value.currentItem.duration : 0)
        miniPlayer.value.currentTime = ct
        miniPlayer.value.duration = dur
        if (dur > 0) miniPlayer.value.progress = (ct / dur) * 100
        updateGlobalPlayerState()
        saveMiniPlayerState()
      }
    })
    
    backgroundAudioManager.value.onError((err) => {
      console.error('❌ 音频错误:', err)
      miniPlayer.value.playing = false
      updateGlobalPlayerState()
      
      let errorMsg = '播放失败'
      switch(err.errCode) {
        case 10001:
          errorMsg = '系统错误，请检查音频文件'
          break
        case 10002:
          errorMsg = '网络错误'
          break
        case 10003:
          errorMsg = '文件格式错误'
          break
        case 10004:
          errorMsg = '媒体资源错误'
          break
      }
      uni.showToast({ title: errorMsg, icon: 'none' })
    })
    
    backgroundAudioManager.value.onWaiting(() => {
      console.log('⏳ 音频加载中...')
    })
    
    backgroundAudioManager.value.onCanplay(() => {
      console.log('✅ 音频可以播放')
    })
    
    // 设置音频源
    if (miniPlayer.value.currentItem && miniPlayer.value.currentItem.audioUrl) {
      console.log('设置音频源:', miniPlayer.value.currentItem.audioUrl)
      backgroundAudioManager.value.src = miniPlayer.value.currentItem.audioUrl
    }
  } catch (error) {
    console.error('❌ 音频初始化失败:', error)
    uni.showToast({ title: '音频初始化失败', icon: 'none' })
  }
}

/* --------------------  全局状态  -------------------- */
function updateGlobalPlayerState() {
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (!app.globalData) app.globalData = {}
    const playerState = {
      playing: miniPlayer.value.playing,
      currentTime: miniPlayer.value.currentTime,
      progress: miniPlayer.value.progress,
      duration: miniPlayer.value.duration,
      currentItem: miniPlayer.value.currentItem,
      lastUpdate: Date.now()
    }
    app.globalData.currentPlayerState = playerState
    console.log('💾 更新全局播放状态:', playerState)
  }
}

function syncFromGlobalData() {
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (app.globalData && app.globalData.currentPlayerState) {
      const playerState = app.globalData.currentPlayerState
      const isNewer = !app.globalData.lastSyncTime || playerState.lastUpdate > app.globalData.lastSyncTime
      if (isNewer) {
        console.log('🔄 从全局数据同步播放状态到播放页:', playerState)
        if (playerState.currentTime > 0 && playerState.currentTime !== miniPlayer.value.currentTime) {
          console.log('⏰ 同步播放时间:', playerState.currentTime)
          miniPlayer.value.currentTime = playerState.currentTime
          if (backgroundAudioManager.value) {
            try {
              backgroundAudioManager.value.seek(playerState.currentTime)
            } catch (error) {
              console.log('跳转失败:', error)
            }
          }
        }
        if (playerState.playing !== miniPlayer.value.playing) {
          console.log('🔄 同步播放状态:', playerState.playing)
          if (playerState.playing && !miniPlayer.value.playing) {
            setTimeout(() => {
              if (backgroundAudioManager.value && !miniPlayer.value.playing) {
                backgroundAudioManager.value.play()
              }
            }, 300)
          } else if (!playerState.playing && miniPlayer.value.playing) {
            if (backgroundAudioManager.value) backgroundAudioManager.value.pause()
          }
        }
        app.globalData.lastSyncTime = Date.now()
      }
    }
  }
}

function loadMiniPlayerState() {
  try {
    const savedState = uni.getStorageSync('miniPlayerState')
    if (savedState && savedState.currentItem) {
      console.log('从存储加载播放状态:', savedState)
      miniPlayer.value = { ...miniPlayer.value, ...savedState }
      const index = playlist.value.findIndex(item => item.id === savedState.currentItem.id)
      if (index !== -1) currentTrackIndex = index
      updateGlobalPlayerState()
    } else {
      console.log('没有保存的播放状态，设置默认第一个内容')
      miniPlayer.value.currentItem = playlist.value[0]
      miniPlayer.value.show = true
      miniPlayer.value.playing = false
      miniPlayer.value.duration = playlist.value[0].duration
      updateGlobalPlayerState()
      saveMiniPlayerState()
    }
  } catch (error) {
    console.log('加载播放状态失败:', error)
    miniPlayer.value.currentItem = playlist.value[0]
    miniPlayer.value.show = true
    miniPlayer.value.playing = false
    miniPlayer.value.duration = playlist.value[0].duration
    updateGlobalPlayerState()
    saveMiniPlayerState()
  }
}

function saveMiniPlayerState() {
  try {
    uni.setStorageSync('miniPlayerState', {
      show: miniPlayer.value.show,
      playing: miniPlayer.value.playing,
      currentItem: miniPlayer.value.currentItem,
      progress: miniPlayer.value.progress,
      currentTime: miniPlayer.value.currentTime,
      duration: miniPlayer.value.duration
    })
  } catch (error) {
    console.log('保存播放状态失败:', error)
  }
}

/* --------------------  迷你播放器控制  -------------------- */
function toggleMiniPlay() {
  console.log('🔄 切换播放状态，当前 mini playing:', miniPlayer.value.playing)

  if (!miniPlayer.value.currentItem?.audioUrl) {
    uni.showToast({ title: '暂无音频', icon: 'none' })
    return
  }

  if (!backgroundAudioManager.value) {
    initBackgroundAudio()
  }

  try {
    if (miniPlayer.value.playing) {
      console.log('⏸️ 暂停播放')
      backgroundAudioManager.value.pause()
      miniPlayer.value.playing = false
    } else {
      console.log('▶️ 开始播放')
      
      // 确保音频源正确设置
      if (!backgroundAudioManager.value.src || backgroundAudioManager.value.src !== miniPlayer.value.currentItem.audioUrl) {
        console.log('📦 重新设置音频源:', miniPlayer.value.currentItem.audioUrl)
        backgroundAudioManager.value.src = miniPlayer.value.currentItem.audioUrl
      }
      
      // 设置播放位置
      if (miniPlayer.value.currentTime > 0) {
        console.log('⏩ 跳转到位置:', miniPlayer.value.currentTime)
        setTimeout(() => {
          try {
            backgroundAudioManager.value.seek(miniPlayer.value.currentTime)
          } catch (seekError) {
            console.log('跳转失败，继续播放:', seekError)
          }
        }, 100)
      }
      
      // 开始播放
      setTimeout(() => {
        backgroundAudioManager.value.play()
        miniPlayer.value.playing = true
      }, 200)
    }
    updateGlobalPlayerState()
    saveMiniPlayerState()
  } catch (error) {
    console.error('❌ 播放控制错误:', error)
    uni.showToast({ title: '播放控制失败', icon: 'none' })
  }
}

function nextTrack() {
  if (playlist.value.length === 0) return
  currentTrackIndex = (currentTrackIndex + 1) % playlist.value.length
  const nextItem = playlist.value[currentTrackIndex]
  setCurrentTrack(nextItem)
  if (!isInPlayerPage.value) {
    setTimeout(() => {
      if (backgroundAudioManager.value) backgroundAudioManager.value.play()
    }, 100)
  }
  uni.showToast({ title: `下一首: ${nextItem.title}`, icon: 'none', duration: 1500 })
}

function openPlayer() {
  console.log('🎵 点击迷你播放器，跳转到播放页')
  if (!miniPlayer.value.currentItem || !miniPlayer.value.currentItem.id) {
    console.log('❌ 没有当前播放项，无法跳转')
    return
  }
  
  isInPlayerPage.value = true
  
  // 进入播放页时，静音首页音频（但不暂停）
  if (backgroundAudioManager.value) {
    console.log('🔇 进入播放页，静音首页音频')
    setBackgroundAudioVolume(0.0)
  }
  
  /* 不暂停，直接跳转 */
  const itemData = {
    id: miniPlayer.value.currentItem.id,
    title: miniPlayer.value.currentItem.title,
    desc: miniPlayer.value.currentItem.desc,
    audioUrl: miniPlayer.value.currentItem.audioUrl,
    pic: miniPlayer.value.currentItem.pic,
    duration: miniPlayer.value.currentItem.duration,
    likes: miniPlayer.value.currentItem.likes
  }
  
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (!app.globalData) app.globalData = {}
    app.globalData.currentPodcast = itemData
    app.globalData.currentPlayerState = {
      playing: miniPlayer.value.playing, // 保持播放状态
      currentTime: miniPlayer.value.currentTime,
      progress: miniPlayer.value.progress,
      duration: miniPlayer.value.duration,
      currentItem: miniPlayer.value.currentItem,
      lastUpdate: Date.now()
    }
    app.globalData.isReturningFromPlayer = false
  }
  
  uni.navigateTo({ 
    url: `/pages/player/player?item=${encodeURIComponent(JSON.stringify(itemData))}`,
    success: () => console.log('✅ 从迷你播放器跳转到播放页成功'),
    fail: (error) => {
      console.error('❌ 从迷你播放器跳转到播放页失败:', error)
      isInPlayerPage.value = false
      // 跳转失败时恢复音量
      setBackgroundAudioVolume(1.0)
    }
  })
}

function goPlay(item) {
  console.log('🎯 点击的节目:', item)
  isInPlayerPage.value = true
  
  // 进入播放页时，静音首页音频（但不暂停）
  if (backgroundAudioManager.value) {
    console.log('🔇 进入播放页，静音首页音频')
    setBackgroundAudioVolume(0.0)
  }
  
  setCurrentTrack(item)
  const itemData = {
    id: item.id,
    title: item.title,
    desc: item.desc,
    audioUrl: item.audioUrl,
    pic: item.pic,
    duration: item.duration,
    likes: item.likes
  }
  console.log('📤 跳转参数:', itemData)
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (!app.globalData) app.globalData = {}
    app.globalData.currentPodcast = itemData
    app.globalData.currentPlayerState = {
      playing: miniPlayer.value.playing, // 保持播放状态
      currentTime: miniPlayer.value.currentTime,
      progress: miniPlayer.value.progress,
      duration: miniPlayer.value.duration,
      currentItem: miniPlayer.value.currentItem,
      lastUpdate: Date.now()
    }
    app.globalData.isReturningFromPlayer = false
  }
  uni.navigateTo({
    url: `/pages/player/player?item=${encodeURIComponent(JSON.stringify(itemData))}`,
    success: () => console.log('✅ 跳转到播放页成功'),
    fail: (error) => {
      console.error('❌ 跳转到播放页失败:', error)
      isInPlayerPage.value = false
      // 跳转失败时恢复音量
      setBackgroundAudioVolume(1.0)
    }
  })
}

function setCurrentTrack(item) {
  const index = playlist.value.findIndex(track => track.id === item.id)
  if (index !== -1) currentTrackIndex = index
  else currentTrackIndex = 0
  miniPlayer.value.currentItem = { ...item }
  miniPlayer.value.show = true
  miniPlayer.value.progress = 0
  miniPlayer.value.currentTime = 0
  miniPlayer.value.duration = item.duration
  updateGlobalPlayerState()
  if (backgroundAudioManager.value) {
    backgroundAudioManager.value.src = item.audioUrl
  }
  saveMiniPlayerState()
}

function syncToBackgroundAudio() {
  if (backgroundAudioManager.value && miniPlayer.value.currentItem && miniPlayer.value.currentItem.audioUrl) {
    try {
      console.log('同步音频到后台:', miniPlayer.value.currentItem.title)
      backgroundAudioManager.value.src = miniPlayer.value.currentItem.audioUrl
      if (miniPlayer.value.currentTime > 0) {
        try {
          backgroundAudioManager.value.seek(miniPlayer.value.currentTime)
        } catch (error) {
          console.log('跳转失败:', error)
        }
      }
      if (miniPlayer.value.playing) backgroundAudioManager.value.play()
    } catch (error) {
      console.log('同步到后台音频失败:', error)
    }
  }
}

function testAudioSystem() {
  console.log('🧪 开始测试音频系统...')
  if (backgroundAudioManager.value) {
    console.log('✅ 音频管理器存在')
    console.log('📊 音频源:', backgroundAudioManager.value.src)
  } else {
    console.log('❌ 音频管理器不存在，重新初始化...')
    initBackgroundAudio()
  }
  console.log('📱 迷你播放器状态:', {
    show: miniPlayer.value.show,
    playing: miniPlayer.value.playing,
    currentItem: miniPlayer.value.currentItem,
    progress: miniPlayer.value.progress
  })
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    console.log('🌐 全局播放状态:', app.globalData?.currentPlayerState)
  }
}

function onRefresh() {
  refreshing.value = true
  setTimeout(() => {
    refreshing.value = false
    uni.showToast({ title: '刷新成功', icon: 'success' })
  }, 1000)
}

function fmtTime(t) {
  const m = Math.floor(t / 60)
  const s = t % 60
  return `${m}:${s.toString().padStart(2, '0')}`
}

/* --------------------  底部导航栏  -------------------- */
function switchTab(tabName) {
  if (tabName === 'profile') {
    uni.navigateTo({
      url: '/pages/profile/profile'
    })
  }
  // 首页已经在当前页面，不需要跳转
}
</script>

<style scoped>
.xy-list {
  padding: 20px 0;
  min-height: 100vh;
  position: relative;
  padding-bottom: 80px; /* 为底部导航栏留出空间 - 修改为80px */
}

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
  background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 50%, #a1c4fd 100%);
  z-index: -1;
}

.header-section {
  text-align: center;
  margin-bottom: 30px;
  padding: 20px 0;
}

.app-title {
  font-size: 32px;
  font-weight: 700;
  color: #fff;
  display: block;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
  margin-bottom: 8px;
}

.app-subtitle {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.8);
  display: block;
  margin-bottom: 20px;
}

/* 搜索栏样式 - 修改宽度和高度 */
.search-bar {
  display: flex;
  justify-content: center;
  margin: 0 auto;
  width: 100%;
  max-width: 400px; /* 限制最大宽度 */
}

.search-input {
  position: relative;
  display: flex;
  align-items: center;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px; /* 稍微减小圆角 */
  padding: 8px 16px; /* 减小内边距，高度减半 */
  width: 100%;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 2px 10px rgba(31, 38, 135, 0.1); /* 减小阴影 */
  transition: all 0.3s ease;
  height: 36px; /* 固定高度 */
}

.search-input:active {
  background: rgba(255, 255, 255, 0.98);
  transform: scale(0.98);
}

.search-icon {
  font-size: 14px; /* 减小图标大小 */
  color: #7f8c8d;
  margin-right: 8px; /* 减小右边距 */
}

.search-field {
  flex: 1;
  font-size: 14px;
  color: #2c3e50;
  background: transparent;
  border: none;
  outline: none;
  height: 100%; /* 填满容器高度 */
}

.search-placeholder {
  color: #95a5a6;
  font-size: 14px;
}

.clear-icon {
  font-size: 18px; /* 减小清除图标大小 */
  color: #7f8c8d;
  cursor: pointer;
  padding: 0 4px; /* 减小内边距 */
  font-weight: bold;
  transition: color 0.3s ease;
}

.clear-icon:active {
  color: #e74c3c;
  transform: scale(0.9);
}

/* 空结果提示 */
.empty-result {
  text-align: center;
  padding: 40px 20px;
}

.empty-text {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.8);
}

.xy-card {
  display: flex;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 20px;
  position: relative;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.2);
  transition: all 0.3s ease;
  width: 100%;
  box-sizing: border-box;
}

.xy-card:active {
  transform: scale(0.98);
  box-shadow: 0 4px 16px rgba(31, 38, 135, 0.1);
}

.card-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(45deg, rgba(255, 154, 158, 0.1), rgba(161, 196, 253, 0.1));
  border-radius: 20px;
  z-index: -1;
}

.xy-cover {
  width: 80px;
  height: 80px;
  border-radius: 16px;
  flex-shrink: 0;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.xy-info {
  margin-left: 16px;
  flex: 1;
  min-width: 0;
}

.xy-title {
  font-size: 18px;
  font-weight: 700;
  color: #2c3e50;
  display: block;
  margin-bottom: 6px;
  line-height: 1.3;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 100%;
}

.xy-desc {
  font-size: 14px;
  color: #7f8c8d;
  display: block;
  margin-bottom: 12px;
  line-height: 1.4;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}

.xy-meta {
  display: flex;
  gap: 16px;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 4px;
}

.icon {
  font-size: 12px;
}

.xy-duration,
.xy-likes {
  font-size: 13px;
  color: #e84393;
  font-weight: 600;
}

.play-indicator {
  position: absolute;
  right: 18px;
  top: 75%;
  transform: translateY(-50%);
  background: linear-gradient(45deg, #ff6b6b, #ff8e8e);
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 15px rgba(255, 107, 107, 0.3);
}

.play-icon {
  color: white;
  font-size: 12px;
  margin-left: 2px;
}

/* 迷你播放器包装器 - 确保宽度对齐 */
.mini-player-wrapper {
  position: fixed;
  bottom: 30px; /* 在底部导航栏上方 - 修改为50px */
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  z-index: 1000;
  padding: 0 15px;
  box-sizing: border-box;
}

/* 迷你播放器 */
.mini-player {
  width: 100%;
  max-width: 600px;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-top: 1px solid rgba(255, 255, 255, 0.3);
  border-left: 1px solid rgba(255, 255, 255, 0.2);
  border-right: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 20px 20px 0 0;
  box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  overflow: hidden;
  /* 确保整个播放器区域都可点击 */
  cursor: pointer;
}

.mini-player:active {
  background: rgba(255, 255, 255, 0.98);
  transform: scale(0.99);
}

.mini-progress {
  position: absolute;
  top: 0;
  left: 0;
  height: 3px;
  background: linear-gradient(90deg, #ff6b9d, #ff8eb4);
  transition: width 0.3s ease;
}

.mini-content {
  display: flex;
  align-items: center;
  padding: 12px 15px;
  gap: 12px;
}

.mini-cover {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  flex-shrink: 0;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.mini-info {
  flex: 1;
  min-width: 0;
}

.mini-title {
  font-size: 14px;
  font-weight: 600;
  color: #2c3e50;
  display: block;
  margin-bottom: 2px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.mini-desc {
  font-size: 12px;
  color: #7f8c8d;
  display: block;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.mini-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}

.mini-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 107, 157, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  /* 防止按钮点击事件冒泡到播放器 */
  pointer-events: auto;
}

.mini-btn:active {
  background: rgba(255, 107, 157, 0.2);
  transform: scale(0.9);
}

.mini-icon {
  font-size: 14px;
  color: #ff6b9d;
}

/* 底部导航栏 */
.tab-bar {
  position: fixed;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-bottom: none;
  border-radius: 0px 0px 0 0;
  z-index: 1001;
  padding: 0 15px;
  box-sizing: border-box;
  height: 30px;
  width: calc(100% - 24px);
  max-width: 600px;
  box-shadow: 0 -2px 20px rgba(0, 0, 0, 0.1);
}

.tab-bar::before {
  content: '';
  position: absolute;
  top: 0;
  left: 15px;
  right: 15px;
  height: 1px;
  background: linear-gradient(90deg, 
    transparent 0%, 
    rgba(255, 255, 255, 0.8) 20%, 
    rgba(255, 255, 255, 0.8) 80%, 
    transparent 100%
  );
}

.tab-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 8px 0;
  transition: all 0.3s ease;
  border-radius: 12px;
  margin: 0 5px;
}

.tab-item:active {
  background: rgba(255, 107, 157, 0.1);
  transform: scale(0.95);
}

.tab-item.active {
  background: rgba(255, 107, 157, 0.15);
}

.tab-icon {
  font-size: 20px;
  margin-bottom: 2px;
}

.tab-text {
  font-size: 12px;
  color: #2c3e50;
  font-weight: 500;
}

.tab-item.active .tab-text {
  color: #ff6b9d;
  font-weight: 600;
}

/* 响应式设计 */
@media (max-width: 480px) {
  .content-wrapper {
    padding: 0 12px;
  }
  
  .xy-card {
    padding: 16px;
  }
  
  .xy-cover {
    width: 70px;
    height: 70px;
  }
  
  .xy-title {
    font-size: 16px;
  }
  
  .xy-desc {
    font-size: 13px;
  }
  
  .app-title {
    font-size: 28px;
  }
  
  .app-subtitle {
    font-size: 14px;
  }
  
  .search-input {
    padding: 6px 12px;
    height: 32px;
  }
  
  .mini-player-wrapper {
    padding: 0 12px;
  }
  
  .tab-bar {
    padding: 0 12px;
  }
}
</style>