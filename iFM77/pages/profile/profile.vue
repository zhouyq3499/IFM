<template>
  <view class="profile-page">
    <view class="bg-gradient"></view>
    
    <scroll-view scroll-y class="profile-scroll">
      <view class="content-wrapper">
        <!-- 用户信息卡片 -->
        <view class="user-card">
          <view class="user-header">
            <image class="user-avatar" src="/static/avatar/default-avatar.jpg" mode="aspectFill" />
            <view class="user-info">
              <text class="user-name">播客爱好者</text>
              <text class="user-id">ID: 123456789</text>
            </view>
            <view class="edit-btn">
              <text class="edit-icon">✏️</text>
            </view>
          </view>
          
          <!-- 数据统计 -->
          <view class="stats-section">
            <view class="stat-item">
              <text class="stat-number">128</text>
              <text class="stat-label">关注</text>
            </view>
            <view class="stat-item">
              <text class="stat-number">1.2k</text>
              <text class="stat-label">粉丝</text>
            </view>
            <view class="stat-item">
              <text class="stat-number">356</text>
              <text class="stat-label">收听</text>
            </view>
          </view>
        </view>

        <!-- 收听历史 -->
        <view class="section">
          <view class="section-header">
            <text class="section-title">收听历史</text>
            <text class="section-more">查看全部</text>
          </view>
          <view class="history-list">
            <view v-for="item in historyList" :key="item.id" class="history-item">
              <image class="history-cover" :src="item.pic" mode="aspectFill" />
              <view class="history-info">
                <text class="history-title">{{ item.title }}</text>
                <text class="history-time">{{ item.time }}</text>
              </view>
              <view class="history-progress">
                <text class="progress-text">{{ item.progress }}</text>
              </view>
            </view>
          </view>
        </view>

        <!-- 设置管理 -->
        <view class="section">
          <view class="section-header">
            <text class="section-title">设置管理</text>
          </view>
          <view class="settings-list">
            <view class="setting-item" @click="goToSetting('play')">
              <view class="setting-left">
                <text class="setting-icon">🎵</text>
                <text class="setting-text">播放设置</text>
              </view>
              <text class="setting-arrow">›</text>
            </view>
            
            <view class="setting-item" @click="goToSetting('notification')">
              <view class="setting-left">
                <text class="setting-icon">🔔</text>
                <text class="setting-text">通知设置</text>
              </view>
              <text class="setting-arrow">›</text>
            </view>
            
            <view class="setting-item" @click="goToSetting('privacy')">
              <view class="setting-left">
                <text class="setting-icon">🔒</text>
                <text class="setting-text">隐私设置</text>
              </view>
              <text class="setting-arrow">›</text>
            </view>
            
            <view class="setting-item" @click="goToSetting('about')">
              <view class="setting-left">
                <text class="setting-icon">ℹ️</text>
                <text class="setting-text">关于我们</text>
              </view>
              <text class="setting-arrow">›</text>
            </view>
            
            <view class="setting-item" @click="goToSetting('feedback')">
              <view class="setting-left">
                <text class="setting-icon">💬</text>
                <text class="setting-text">意见反馈</text>
              </view>
              <text class="setting-arrow">›</text>
            </view>
          </view>
        </view>
      </view>
    </scroll-view>

    <!-- 底部导航栏 -->
    <view class="tab-bar">
      <view class="tab-item" @click="switchTab('index')">
        <text class="tab-text">首页</text>
      </view>
      <view class="tab-item active" @click="switchTab('profile')">
        <text class="tab-text">我的</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

// 收听历史数据
const historyList = ref([
  {
    id: 1,
    title: '岩中花述',
    pic: '/static/pic/yujianziji.jpg',
    time: '2小时前',
    progress: '45%'
  },
  {
    id: 2,
    title: '红楼小观园',
    pic: '/static/pic/hlmzh.jpg',
    time: '昨天',
    progress: '78%'
  },
  {
    id: 3,
    title: '浪浪山小妖怪',
    pic: '/static/pic/langlangshan.jpg',
    time: '3天前',
    progress: '100%'
  },
  {
    id: 4,
    title: '资讯早7点',
    pic: '/static/pic/zxz7d.jpg',
    time: '1周前',
    progress: '30%'
  }
])

function goToSetting(type) {
  console.log('跳转到设置:', type)
  uni.showToast({
    title: `跳转到${getSettingName(type)}`,
    icon: 'none'
  })
}

function getSettingName(type) {
  const names = {
    'play': '播放设置',
    'notification': '通知设置',
    'privacy': '隐私设置',
    'about': '关于我们',
    'feedback': '意见反馈'
  }
  return names[type] || '设置'
}

function switchTab(tabName) {
  if (tabName === 'index') {
    uni.navigateBack()
  }
  // 我的页面已经在当前页面，不需要跳转
}
</script>

<style scoped>
.profile-page {
  min-height: 100vh;
  position: relative;
  padding-bottom: 80px;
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

.profile-scroll {
  height: calc(100vh - 80px);
}

.content-wrapper {
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
  padding: 20px 15px;
  box-sizing: border-box;
}

/* 用户信息卡片 */
.user-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 25px 20px;
  margin-bottom: 20px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.2);
}

.user-header {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.user-avatar {
  width: 70px;
  height: 70px;
  border-radius: 35px;
  border: 3px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.user-info {
  flex: 1;
  margin-left: 15px;
}

.user-name {
  font-size: 20px;
  font-weight: 700;
  color: #2c3e50;
  display: block;
  margin-bottom: 5px;
}

.user-id {
  font-size: 14px;
  color: #7f8c8d;
}

.edit-btn {
  width: 40px;
  height: 40px;
  border-radius: 20px;
  background: rgba(255, 107, 157, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.edit-btn:active {
  background: rgba(255, 107, 157, 0.2);
  transform: scale(0.95);
}

.edit-icon {
  font-size: 16px;
}

/* 数据统计 */
.stats-section {
  display: flex;
  justify-content: space-around;
  border-top: 1px solid rgba(255, 255, 255, 0.5);
  padding-top: 20px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-number {
  font-size: 20px;
  font-weight: 700;
  color: #ff6b9d;
  margin-bottom: 5px;
}

.stat-label {
  font-size: 13px;
  color: #7f8c8d;
}

/* 区块样式 */
.section {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 20px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.2);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.section-title {
  font-size: 18px;
  font-weight: 700;
  color: #2c3e50;
}

.section-more {
  font-size: 14px;
  color: #ff6b9d;
}

/* 收听历史 */
.history-list {
  space-y: 12px;
}

.history-item {
  display: flex;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.5);
}

.history-item:last-child {
  border-bottom: none;
}

.history-cover {
  width: 50px;
  height: 50px;
  border-radius: 10px;
  margin-right: 12px;
}

.history-info {
  flex: 1;
}

.history-title {
  font-size: 15px;
  font-weight: 600;
  color: #2c3e50;
  display: block;
  margin-bottom: 4px;
}

.history-time {
  font-size: 13px;
  color: #7f8c8d;
}

.history-progress {
  background: rgba(255, 107, 157, 0.1);
  padding: 4px 8px;
  border-radius: 12px;
}

.progress-text {
  font-size: 12px;
  color: #ff6b9d;
  font-weight: 600;
}

/* 设置列表 */
.settings-list {
  space-y: 0;
}

.setting-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.5);
  transition: all 0.3s ease;
}

.setting-item:last-child {
  border-bottom: none;
}

.setting-item:active {
  background: rgba(255, 255, 255, 0.5);
  transform: scale(0.98);
  border-radius: 12px;
}

.setting-left {
  display: flex;
  align-items: center;
}

.setting-icon {
  font-size: 18px;
  margin-right: 12px;
  width: 24px;
  text-align: center;
}

.setting-text {
  font-size: 16px;
  color: #2c3e50;
}

.setting-arrow {
  font-size: 20px;
  color: #7f8c8d;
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

/* 响应式 */
@media (min-width: 768px) {
  .content-wrapper {
    padding: 25px 20px;
  }
  
  .user-card {
    padding: 30px 25px;
  }
  
  .user-avatar {
    width: 80px;
    height: 80px;
    border-radius: 40px;
  }
  
  .user-name {
    font-size: 22px;
  }
  
  .section {
    padding: 25px;
  }
  
  .tab-bar {
    padding: 0 20px;
    width: calc(100% - 40px);
  }
}

@media (min-width: 1024px) {
  .content-wrapper {
    max-width: 700px;
    padding: 30px 25px;
  }
  
  .tab-bar {
    max-width: 700px;
    width: calc(100% - 50px);
  }
}

@media (min-width: 1200px) {
  .tab-bar {
    max-width: 800px;
  }
}
</style>