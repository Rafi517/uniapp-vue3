<template>
  <view class="page">
    <view class="hero">
      <text class="eyebrow">uni-app · Vue 3</text>
      <text class="title">项目初始化完成</text>
      <text class="subtitle">现在可以从 H5 或微信小程序开始开发。</text>
    </view>

    <view class="panel">
      <view class="item">
        <text class="label">H5 开发</text>
        <text class="command">npm run dev:h5</text>
      </view>
      <view class="item">
        <text class="label">H5 构建</text>
        <text class="command">npm run build:h5</text>
      </view>
      <view class="item">
        <text class="label">微信小程序</text>
        <text class="command">npm run dev:mp-weixin</text>
      </view>
    </view>
  </view>
</template>

<style scoped>
.page {
  min-height: 100vh;
  padding: 72rpx 40rpx;
  box-sizing: border-box;
}

.hero {
  display: flex;
  flex-direction: column;
  gap: 18rpx;
}

.eyebrow {
  color: #2f7d6f;
  font-size: 26rpx;
  font-weight: 700;
}

.title {
  color: #172033;
  font-size: 48rpx;
  font-weight: 800;
  line-height: 1.2;
}

.subtitle {
  color: #5d667a;
  font-size: 28rpx;
  line-height: 1.6;
}

.panel {
  margin-top: 56rpx;
  border: 1px solid #e0e5ef;
  border-radius: 16rpx;
  overflow: hidden;
  background: #ffffff;
}

.item {
  padding: 28rpx 32rpx;
  border-bottom: 1px solid #edf0f6;
}

.item:last-child {
  border-bottom: 0;
}

.label {
  display: block;
  color: #172033;
  font-size: 28rpx;
  font-weight: 700;
}

.command {
  display: block;
  margin-top: 10rpx;
  color: #5d667a;
  font-size: 24rpx;
  line-height: 1.5;
}
</style>
