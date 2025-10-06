<template>
  <view class="xy-page" v-if="item && item.id">
    <!-- 银色粉色渐变背景 -->
    <view class="bg-gradient"></view>
    <view class="bg-particles"></view>
    
    <!-- 响应式容器 -->
    <view class="content-wrapper">
      <!-- 封面 + 标题 -->
      <view class="xy-header">
        <view class="cover-container">
          <image class="xy-cover" :src="item.pic" mode="aspectFill" />
          <view class="cover-glow"></view>
          <view class="cover-ring"></view>
        </view>
        <view class="xy-meta">
          <text class="xy-title">{{ item.title }}</text>
          <text class="xy-desc">{{ item.desc }}</text>
        </view>
      </view>

      <!-- 进度条 -->
      <view class="xy-progress">
        <text class="time">{{ fmtTime(current) }}</text>
        <view class="slider-container">
          <slider class="slider" :value="current" :max="duration" @change="seek" 
                  block-size="16" activeColor="#ff6b9d" backgroundColor="rgba(255,255,255,0.3)" />
          <view class="progress-bar-bg"></view>
        </view>
        <text class="time">{{ fmtTime(duration) }}</text>
      </view>

      <!-- 播放控制 -->
      <view class="xy-controls">
        <button class="ctrl-btn prev" @click="prev" :disabled="currentIndex === 0">
          <text class="btn-icon">⏮</text>
        </button>
        <button class="ctrl-btn play" @click="togglePlay">
          <text class="btn-icon">{{ isPlaying ? '⏸' : '▶' }}</text>
          <view class="play-pulse" v-if="isPlaying"></view>
        </button>
        <button class="ctrl-btn next" @click="next" :disabled="currentIndex === playlist.length - 1">
          <text class="btn-icon">⏭</text>
        </button>
      </view>

      <!-- 播放列表信息 -->
      <view class="playlist-info">
        <text class="playlist-text">{{ currentIndex + 1 }} / {{ playlist.length }}</text>
        <view class="wave-animation" v-if="isPlaying">
          <view class="wave-bar"></view>
          <view class="wave-bar"></view>
          <view class="wave-bar"></view>
          <view class="wave-bar"></view>
        </view>
      </view>

      <!-- 音频状态提示 -->
      <view v-if="audioStatus" class="xy-status" :class="audioStatus.type">
        <text class="status-icon">{{ audioStatus.type === 'loading' ? '⏳' : audioStatus.type === 'success' ? '✅' : '❌' }}</text>
        <text class="status-text">{{ audioStatus.message }}</text>
      </view>

      <!-- 底部操作 -->
      <view class="xy-footer">
        <button class="action-btn like" @click="like" :class="{ liked: isLiked }">
          <text class="action-icon">{{ isLiked ? '❤️' : '🤍' }}</text>
          <text class="action-text">{{ likes }}</text>
        </button>
        <button class="action-btn comment" @click="goComment">
          <text class="action-icon">💬</text>
          <text class="action-text">评论</text>
        </button>
        <button class="action-btn share" @click="share">
          <text class="action-icon">✨</text>
          <text class="action-text">分享</text>
        </button>
      </view>
    </view>

    <!-- 播放动画背景 -->
    <view class="audio-visualizer" v-if="isPlaying">
      <view class="visualizer-bar" v-for="n in 8" :key="n" :style="getBarStyle(n)"></view>
    </view>
  </view>
  
  <!-- 加载状态 -->
  <view v-else class="loading-container">
    <text class="loading-text">加载中...</text>
  </view>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { onShow, onHide, onLoad } from '@dcloudio/uni-app'

const item = ref({})
const audio = ref(null)
const current = ref(0)
const duration = ref(0)
const isPlaying = ref(false)
const likes = ref(0)
const isLiked = ref(false)
const audioStatus = ref(null)
const currentIndex = ref(0)

// 完整的播放列表
const playlist = ref([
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

// 获取音频可视化条样式
function getBarStyle(index) {
  const height = 20 + Math.random() * 40;
  const delay = (index - 1) * 0.1;
  return {
    height: `${height}px`,
    animationDelay: `${delay}s`,
    background: `linear-gradient(to top, #ff6b9d, #ff8eb4)`
  };
}

onLoad(() => {
  console.log('播放页加载')
  loadPlayerData()
})

onShow(() => {
  console.log('播放页显示 - 检查状态更新')
  // 检查是否有新的播放状态需要同步
  syncFromGlobalData()
  
  // 播放页显示时，恢复播放页音频音量
  if (audio.value) {
    console.log('🔊 播放页显示，恢复播放页音频音量')
    setAudioVolume(1.0)
  }
  
  // 确保首页音频已静音
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (app.globalData && app.globalData.currentPlayerState) {
      const playerState = app.globalData.currentPlayerState
      if (playerState.playing) {
        console.log('🔇 播放页显示，首页音频应该已静音')
      }
    }
  }
})

onHide(() => {
  console.log('播放页隐藏 - 保存状态到全局')
  // 保存当前播放状态到全局数据，供首页同步
  savePlayerStateToGlobal()
  
  // 播放页隐藏时，静音播放页音频（但不暂停）
  if (audio.value) {
    console.log('🔇 离开播放页，静音播放页音频')
    setAudioVolume(0.0)
  }
})

onUnmounted(() => {
  console.log('播放页销毁')
  
  // 确保保存最新状态到全局
  savePlayerStateToGlobal()
  
  // 通知首页播放页已销毁，可以恢复控制
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (!app.globalData) {
      app.globalData = {}
    }
    app.globalData.backFromPlayerTime = Date.now()
    app.globalData.isReturningFromPlayer = true
    console.log('通知首页播放页已销毁')
  }
  
  // 停止播放页音频
  if (audio.value) {
    console.log('⏹️ 播放页销毁，停止音频')
    try {
      audio.value.stop()
      audio.value.destroy()
    } catch (error) {
      console.log('销毁音频失败:', error)
    }
  }
})

// 从全局数据同步状态
function syncFromGlobalData() {
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (app.globalData && app.globalData.currentPlayerState) {
      const playerState = app.globalData.currentPlayerState
      console.log('从全局数据同步播放状态到播放页:', playerState)
      
      if (playerState.currentTime > 0 && playerState.currentTime !== current.value) {
        console.log('同步播放时间:', playerState.currentTime)
        current.value = playerState.currentTime
        if (audio.value) {
          try {
            audio.value.seek(playerState.currentTime)
          } catch (error) {
            console.log('跳转失败:', error)
          }
        }
      }
      
      if (playerState.playing !== isPlaying.value) {
        console.log('同步播放状态:', playerState.playing)
        if (playerState.playing && !isPlaying.value) {
          // 如果全局状态是播放但当前是暂停，开始播放
          setTimeout(() => {
            if (audio.value && !isPlaying.value) {
              togglePlay()
            }
          }, 300)
        } else if (!playerState.playing && isPlaying.value) {
          // 如果全局状态是暂停但当前是播放，暂停播放
          togglePlay()
        }
      }
    }
  }
}

// 保存播放状态到全局数据
function savePlayerStateToGlobal() {
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (!app.globalData) {
      app.globalData = {}
    }
    
    // 确保 item 有值
    if (item.value && item.value.id) {
      app.globalData.updatedPlayerState = {
        playing: isPlaying.value,
        currentTime: current.value,
        progress: duration.value > 0 ? (current.value / duration.value) * 100 : 0,
        duration: duration.value,
        currentItem: item.value
      }
      
      console.log('播放页状态保存到全局:', app.globalData.updatedPlayerState)
    } else {
      console.log('item 为空，无法保存状态到全局')
    }
  }
}

/* 设置播放页音频音量 */
function setAudioVolume(volume) {
  if (audio.value) {
    try {
      // 检查是否支持 volume 属性
      if (typeof audio.value.volume !== 'undefined') {
        audio.value.volume = volume
        console.log(`🔊 设置播放页音频音量: ${volume}`)
      } else {
        console.log('ℹ️ 当前环境不支持直接设置音量')
      }
    } catch (error) {
      console.log('❌ 设置播放页音频音量失败:', error)
    }
  }
}

// 加载播放页数据
function loadPlayerData() {
  let receivedItem = null
  let playerState = null
  
  // 方式1: 首先尝试从全局数据获取
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (app.globalData) {
      if (app.globalData.currentPodcast) {
        receivedItem = app.globalData.currentPodcast
        console.log('从全局数据获取节目信息:', receivedItem)
      }
      if (app.globalData.currentPlayerState) {
        playerState = app.globalData.currentPlayerState
        console.log('从全局数据获取播放状态:', playerState)
      }
    }
  }
  
  // 方式2: 如果全局数据没有，从URL参数获取
  if (!receivedItem) {
    try {
      const pages = getCurrentPages()
      const currentPage = pages[pages.length - 1]
      const options = currentPage.options || {}
      console.log('页面参数:', options)
      
      if (options.item) {
        console.log('原始URL参数:', options.item)
        
        // 尝试直接解析（uni-app可能已经自动解码）
        try {
          receivedItem = JSON.parse(options.item)
          console.log('直接解析成功:', receivedItem)
        } catch (e1) {
          console.log('直接解析失败，尝试解码:', e1)
          
          // 尝试URL解码后再解析
          try {
            const decodedParam = decodeURIComponent(options.item)
            console.log('解码后参数:', decodedParam)
            receivedItem = JSON.parse(decodedParam)
            console.log('解码后解析成功:', receivedItem)
          } catch (e2) {
            console.log('解码后解析也失败:', e2)
            
            // 最后尝试清理转义字符
            try {
              const cleanedParam = options.item.replace(/\\\\/g, '\\').replace(/\\"/g, '"')
              console.log('清理后参数:', cleanedParam)
              receivedItem = JSON.parse(cleanedParam)
              console.log('清理后解析成功:', receivedItem)
            } catch (e3) {
              console.error('所有解析方式都失败:', e3)
            }
          }
        }
      }
    } catch (error) {
      console.error('解析URL参数失败:', error)
    }
  }
  
  // 确定最终要播放的节目
  if (receivedItem && receivedItem.id) {
    console.log('使用接收到的节目:', receivedItem)
    
    // 在播放列表中查找对应的节目
    const index = playlist.value.findIndex(item => item.id === receivedItem.id)
    if (index !== -1) {
      console.log('在播放列表中找到节目，索引:', index)
      currentIndex.value = index
      item.value = { ...playlist.value[index] }
    } else {
      console.log('未在播放列表中找到对应ID，使用接收到的节目')
      currentIndex.value = 0
      item.value = receivedItem
      // 更新播放列表中的对应项
      const existingIndex = playlist.value.findIndex(p => p.id === receivedItem.id)
      if (existingIndex !== -1) {
        playlist.value[existingIndex] = { ...receivedItem }
      }
    }
  } else {
    console.log('未接收到有效节目参数，使用默认播放列表第一项')
    currentIndex.value = 0
    item.value = playlist.value[0]
    receivedItem = playlist.value[0]
  }
  
  console.log('最终播放的节目:', item.value)
  console.log('当前索引:', currentIndex.value)
  
  likes.value = item.value.likes || 0
  initAudio()
  
  // 如果有播放状态，同步状态
  if (playerState) {
    console.log('同步播放状态到播放页:', playerState)
    if (playerState.currentTime > 0) {
      current.value = playerState.currentTime
    }
    
    // 延迟设置播放位置，确保音频已初始化
    setTimeout(() => {
      if (audio.value) {
        if (playerState.currentTime > 0) {
          try {
            audio.value.seek(playerState.currentTime)
          } catch (error) {
            console.log('跳转失败:', error)
          }
        }
        
        // 如果首页正在播放，开始播放页音频
        if (playerState.playing && !isPlaying.value) {
          console.log('▶️ 从首页同步播放状态，开始播放页音频')
          togglePlay()
        }
      }
    }, 500)
  }
  
  checkSeekTime()
}

// 检查是否有跳转时间请求
function checkSeekTime() {
  if (typeof getApp === 'undefined') return
  
  const app = getApp()
  if (app && app.globalData && app.globalData.seekTime && app.globalData.seekTime.podcastId === item.value.id) {
    const targetTime = app.globalData.seekTime.time
    console.log('接收到跳转请求:', targetTime)
    
    if (audio.value) {
      const trySeek = () => {
        if (audio.value.duration > 0) {
          const seekTime = Math.min(targetTime, audio.value.duration)
          try {
            audio.value.seek(seekTime)
            current.value = seekTime
            uni.showToast({
              title: `已跳转到 ${fmtTime(seekTime)}`,
              icon: 'success'
            })
            app.globalData.seekTime = null
          } catch (error) {
            console.log('跳转失败:', error)
          }
        } else {
          setTimeout(trySeek, 100)
        }
      }
      trySeek()
    }
  }
}

function initAudio() {
  console.log('初始化音频，路径:', item.value.audioUrl)
  
  if (audio.value) {
    try {
      audio.value.destroy()
    } catch (error) {
      console.log('销毁音频上下文失败:', error)
    }
  }
  
  try {
    audio.value = uni.createInnerAudioContext()
    console.log('音频上下文创建成功')
    
    // 设置音频行为
    audio.value.obeyMuteSwitch = false
    
    // 设置初始音量（根据当前页面）
    setAudioVolume(1.0) // 播放页显示时正常音量
    
    audio.value.src = item.value.audioUrl
    audio.value.autoplay = false
    
    audioStatus.value = { type: 'loading', message: '音频加载中...' }
    
    audio.value.onTimeUpdate(() => {
      current.value = Math.floor(audio.value.currentTime)
      console.log('时间更新:', current.value)
      // 实时更新全局状态
      savePlayerStateToGlobal()
    })
    
    audio.value.onCanplay(() => {
      console.log('音频可以播放了')
      duration.value = item.value.duration || 180
      audioStatus.value = { type: 'success', message: '音频加载完成' }
      setTimeout(() => {
        audioStatus.value = null
      }, 2000)
    })
    
    audio.value.onPlay(() => {
      console.log('开始播放')
      isPlaying.value = true
      audioStatus.value = null
      // 立即更新全局状态
      savePlayerStateToGlobal()
    })
    
    audio.value.onPause(() => {
      console.log('暂停播放')
      isPlaying.value = false
      // 立即更新全局状态
      savePlayerStateToGlobal()
    })
    
    audio.value.onEnded(() => {
      console.log('播放结束')
      isPlaying.value = false
      current.value = 0
      // 更新全局状态
      savePlayerStateToGlobal()
      
      if (currentIndex.value < playlist.value.length - 1) {
        setTimeout(() => {
          next()
        }, 1000)
      } else {
        uni.showToast({ title: '播放结束', icon: 'success' })
      }
    })
    
    audio.value.onWaiting(() => {
      console.log('音频加载中...')
      audioStatus.value = { type: 'loading', message: '音频缓冲中...' }
    })
    
    audio.value.onSeeking(() => {
      console.log('正在跳转进度...')
    })
    
    audio.value.onSeeked(() => {
      console.log('进度跳转完成')
    })
    
    audio.value.onError((err) => {
      console.error('音频播放错误:', err)
      let errorMsg = '音频加载失败'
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
        default:
          errorMsg = `错误代码: ${err.errCode}`
      }
      
      audioStatus.value = { 
        type: 'error', 
        message: errorMsg
      }
      isPlaying.value = false
      // 更新全局状态
      savePlayerStateToGlobal()
    })
  } catch (error) {
    console.error('音频初始化失败:', error)
    audioStatus.value = { 
      type: 'error', 
      message: '音频初始化失败，请检查网络连接'
    }
  }
}

function switchTrack(index) {
  if (index < 0 || index >= playlist.value.length) {
    console.log('索引超出范围')
    return
  }
  
  console.log(`切换到第${index + 1}首:`, playlist.value[index].title)
  
  if (audio.value && isPlaying.value) {
    try {
      audio.value.stop()
    } catch (error) {
      console.log('停止音频失败:', error)
    }
  }
  
  currentIndex.value = index
  item.value = { ...playlist.value[index] }
  likes.value = item.value.likes || 0
  current.value = 0
  isPlaying.value = false
  isLiked.value = false
  
  initAudio()
  
  // 更新全局状态
  savePlayerStateToGlobal()
  
  uni.showToast({
    title: `切换到: ${item.value.title}`,
    icon: 'none',
    duration: 1500
  })
}

function next() {
  if (currentIndex.value < playlist.value.length - 1) {
    switchTrack(currentIndex.value + 1)
  } else {
    uni.showToast({
      title: '已经是最后一首了',
      icon: 'none'
    })
  }
}

function prev() {
  if (currentIndex.value > 0) {
    switchTrack(currentIndex.value - 1)
  } else {
    uni.showToast({
      title: '已经是第一首了',
      icon: 'none'
    })
  }
}

function togglePlay() {
  if (!audio.value) {
    console.log('音频上下文不存在')
    return
  }
  
  try {
    if (isPlaying.value) {
      console.log('暂停播放')
      audio.value.pause()
      isPlaying.value = false
    } else {
      console.log('开始播放')
      audio.value.play()
      isPlaying.value = true
      audioStatus.value = { type: 'success', message: '开始播放' }
      setTimeout(() => {
        audioStatus.value = null
      }, 1000)
    }
    // 更新全局状态
    savePlayerStateToGlobal()
  } catch (error) {
    console.error('播放控制错误:', error)
    audioStatus.value = { type: 'error', message: '播放控制失败' }
  }
}

function seek(e) { 
  if (audio.value && duration.value > 0) {
    const targetTime = Math.min(e.detail.value, duration.value)
    console.log('跳转到:', targetTime)
    try {
      audio.value.seek(targetTime)
      current.value = targetTime
      // 更新全局状态
      savePlayerStateToGlobal()
    } catch (error) {
      console.log('跳转失败:', error)
    }
  }
}

function like() { 
  likes.value++
  isLiked.value = true
  playlist.value[currentIndex.value].likes = likes.value
  uni.showToast({ title: '点赞成功', icon: 'success' }) 
}

function share() {
  uni.share({
    title: `iFM播客 - ${item.value.title}`,
    desc: item.value.desc,
    success: () => {
      uni.showToast({ title: '分享成功' })
    },
    fail: () => {
      uni.setClipboardData({
        data: `iFM播客 - ${item.value.title}: ${item.value.desc}`,
        success: () => {
          uni.showToast({ title: '链接已复制' })
        }
      })
    }
  })
}

function goComment() {
  const itemData = {
    id: item.value.id,
    title: item.value.title,
    desc: item.value.desc,
    audioUrl: item.value.audioUrl,
    pic: item.value.pic,
    duration: item.value.duration,
    likes: item.value.likes
  }
  
  console.log('跳转到评论页，参数:', itemData)
  
  // 使用全局数据传递
  if (typeof getApp !== 'undefined') {
    const app = getApp()
    if (!app.globalData) {
      app.globalData = {}
    }
    app.globalData.currentPodcast = itemData
    console.log('已设置全局数据')
  }
  
  uni.navigateTo({ 
    url: '/pages/comment/comment',
    success: () => {
      console.log('跳转到评论页成功')
    },
    fail: (err) => {
      console.error('跳转到评论页失败:', err)
    }
  })
}

function fmtTime(t) {
  const m = Math.floor(t / 60).toString().padStart(2, '0')
  const s = Math.floor(t % 60).toString().padStart(2, '0')
  return `${m}:${s}`
}
</script>

<style scoped>
.xy-page{ 
  min-height:100vh; 
  padding:30px 0;
  box-sizing: border-box;
  position: relative;
  overflow: hidden;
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
  background: linear-gradient(135deg, #f5f7fa 0%, #e4e8f0 25%, #ffd6e7 50%, #ffebf3 75%, #f5f7fa 100%);
  z-index: -2;
}

.bg-particles {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 20% 80%, rgba(255, 107, 157, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(200, 200, 255, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 40% 40%, rgba(255, 255, 255, 0.2) 0%, transparent 50%);
  z-index: -1;
}

.xy-header{ 
  display:flex; 
  flex-direction: column;
  align-items: center;
  margin-bottom:40px; 
}

.cover-container {
  position: relative;
  margin-bottom: 25px;
}

.xy-cover{ 
  width: 220px;
  height: 220px;
  border-radius: 24px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.15);
  border: 3px solid rgba(255,255,255,0.8);
}

.cover-glow {
  position: absolute;
  top: 10px;
  left: 10px;
  right: 10px;
  bottom: 10px;
  background: linear-gradient(45deg, #ff6b9d, #c3cfe2);
  border-radius: 24px;
  filter: blur(20px);
  opacity: 0.4;
  z-index: -1;
}

.cover-ring {
  position: absolute;
  top: -10px;
  left: -10px;
  right: -10px;
  bottom: -10px;
  border: 2px solid rgba(255, 107, 157, 0.3);
  border-radius: 30px;
  animation: rotate 10s linear infinite;
}

@keyframes rotate {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.xy-meta{ 
  text-align: center;
}
.xy-title{ 
  font-size:26px; 
  font-weight:700; 
  color:#2c3e50; 
  line-height:1.3;
  display: block;
  margin-bottom: 12px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.1);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 100%;
}
.xy-desc{ 
  font-size:16px; 
  color:#7f8c8d; 
  display: block;
  line-height: 1.5;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
}

.xy-progress{ 
  display:flex; 
  align-items:center; 
  margin:30px 0; 
  background: rgba(255,255,255,0.7);
  padding: 20px;
  border-radius: 20px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255,255,255,0.5);
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.1);
  position: relative;
  width: 100%;
  box-sizing: border-box;
  gap: 15px;
}
.xy-progress .time{ 
  font-size:14px; 
  color:#5d6d7e; 
  width:50px; 
  text-align:center;
  font-weight: 600;
  flex-shrink: 0;
}
.slider-container {
  flex: 1;
  position: relative;
  display: flex;
  align-items: center;
  height: 16px;
  margin: 0;
}

.slider {
  width: 100%;
  margin: 0 !important;
  padding: 0 !important;
  position: relative;
  z-index: 2;
}

.progress-bar-bg {
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 4px;
  background: rgba(195, 207, 226, 0.3);
  border-radius: 2px;
  transform: translateY(-50%);
  z-index: 1;
}

.xy-controls{ 
  display:flex; 
  justify-content:center; 
  align-items: center;
  gap: 25px; 
  margin:40px 0; 
}
.ctrl-btn{ 
  width: 70px;
  height: 70px;
  border-radius: 50%;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
  position: relative;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
}

.ctrl-btn.prev, .ctrl-btn.next {
  border: 2px solid rgba(255, 107, 157, 0.3);
}

.ctrl-btn.play {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #ff6b9d, #ff8eb4);
  box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4);
}

.ctrl-btn:active {
  transform: scale(0.95);
}

.ctrl-btn:disabled {
  opacity: 0.5;
  transform: none;
}

.btn-icon {
  font-size: 20px;
  color: #5d6d7e;
}

.ctrl-btn.play .btn-icon {
  color: white;
}

.play-pulse {
  position: absolute;
  top: -5px;
  left: -5px;
  right: -5px;
  bottom: -5px;
  border: 2px solid #ff6b9d;
  border-radius: 50%;
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0% { transform: scale(1); opacity: 1; }
  100% { transform: scale(1.2); opacity: 0; }
}

.playlist-info {
  text-align: center;
  margin: 20px 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.playlist-text {
  font-size: 16px;
  color: #5d6d7e;
  font-weight: 600;
}

.wave-animation {
  display: flex;
  align-items: center;
  gap: 3px;
  height: 20px;
}

.wave-bar {
  width: 3px;
  height: 100%;
  background: linear-gradient(to top, #ff6b9d, #ff8eb4);
  border-radius: 2px;
  animation: wave 1.2s ease-in-out infinite;
}

.wave-bar:nth-child(2) { animation-delay: 0.1s; }
.wave-bar:nth-child(3) { animation-delay: 0.2s; }
.wave-bar:nth-child(4) { animation-delay: 0.3s; }

@keyframes wave {
  0%, 100% { height: 50%; }
  50% { height: 100%; }
}

.xy-status {
  padding: 15px 20px;
  margin: 20px 0;
  border-radius: 15px;
  text-align: center;
  font-size: 14px;
  backdrop-filter: blur(10px);
  background: rgba(255,255,255,0.9);
  border: 1px solid rgba(255,255,255,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  box-sizing: border-box;
}
.xy-status.loading {
  color: #ff6b9d;
}
.xy-status.success {
  color: #27ae60;
}
.xy-status.error {
  color: #e74c3c;
}

.status-icon {
  font-size: 16px;
}

.xy-footer{ 
  display:flex; 
  justify-content:space-around;
  gap: 10px;
  margin-top: 40px;
}
.action-btn{ 
  background: rgba(255,255,255,0.8);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255,255,255,0.5);
  padding: 15px 0;
  border-radius: 25px;
  font-size:14px; 
  color:#5d6d7e;
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.action-btn:active {
  background: rgba(255,255,255,0.9);
  transform: scale(0.95);
}

.action-btn.liked {
  background: rgba(255, 107, 157, 0.1);
  border-color: rgba(255, 107, 157, 0.3);
}

.action-icon {
  font-size: 18px;
}

.action-text {
  font-size: 12px;
  font-weight: 600;
}

.audio-visualizer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 60px;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 2px;
  padding: 10px;
  z-index: -1;
  opacity: 0.3;
}

.visualizer-bar {
  width: 4px;
  border-radius: 2px;
  animation: visualizer 1.5s ease-in-out infinite;
}

@keyframes visualizer {
  0%, 100% { 
    transform: scaleY(0.5);
    opacity: 0.7;
  }
  50% { 
    transform: scaleY(1);
    opacity: 1;
  }
}

/* 响应式媒体查询 */
@media (min-width: 768px) {
  .content-wrapper {
    padding: 0 20px;
  }
  
  .xy-cover {
    width: 240px;
    height: 240px;
  }
  
  .xy-title {
    font-size: 28px;
  }
  
  .xy-desc {
    font-size: 17px;
  }
}

@media (min-width: 1024px) {
  .content-wrapper {
    max-width: 700px;
    padding: 0 25px;
  }
  
  .xy-cover {
    width: 260px;
    height: 260px;
  }
  
  .ctrl-btn {
    width: 75px;
    height: 75px;
  }
  
  .ctrl-btn.play {
    width: 85px;
    height: 85px;
  }
}

/* 超宽屏适配 */
@media (min-width: 1200px) {
  .content-wrapper {
    max-width: 800px;
  }
}
</style>