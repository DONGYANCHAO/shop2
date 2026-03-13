<template>
    <view class="sphere-box">
        <view class="sphere-outer">
            <view class="sphere-glow"></view>
            <view class="sphere-ring ring-1"></view>
            <view class="sphere-ring ring-2"></view>
            <view class="sphere-center"></view>
        </view>
        <view class="sphere-shadow"></view>
    </view>
</template>

<script>
    export default {
        name: 'FloatingSphere'
    };
</script>

<style scoped>
    .sphere-box {
        width: 250rpx;
        height: 320rpx;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        position: relative;
    }
    
    .sphere-outer {
        width: 250rpx;
        height: 250rpx;
        border-radius: 50%;
        background: linear-gradient(135deg, rgba(0, 212, 255, 0.3), rgba(0, 100, 200, 0.2));
        box-shadow: 0 0 60rpx rgba(0, 212, 255, 0.5), inset 0 0 40rpx rgba(0, 212, 255, 0.2);
        position: relative;
        animation: sphere-float 3s ease-in-out infinite;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    
    .sphere-glow {
        position: absolute;
        width: 100%;
        height: 100%;
        border-radius: 50%;
        background: radial-gradient(circle, rgba(0, 212, 255, 0.4) 0%, transparent 70%);
        animation: sphere-pulse 2s ease-in-out infinite;
    }
    
    .sphere-ring {
        position: absolute;
        border-radius: 50%;
        border: 4rpx solid rgba(0, 212, 255, 0.6);
    }
    
    .ring-1 {
        width: 200rpx;
        height: 200rpx;
        animation: sphere-rotate 8s linear infinite;
        box-shadow: 0 0 20rpx rgba(0, 212, 255, 0.4);
    }
    
    .ring-2 {
        width: 150rpx;
        height: 150rpx;
        animation: sphere-rotate-reverse 6s linear infinite;
        box-shadow: 0 0 15rpx rgba(0, 212, 255, 0.5);
    }
    
    .sphere-center {
        width: 100rpx;
        height: 100rpx;
        border-radius: 50%;
        background: radial-gradient(circle at 30% 30%, #4a4a6e, #1a1a2e);
        box-shadow: inset -6rpx -6rpx 15rpx rgba(0,0,0,0.5), inset 6rpx 6rpx 15rpx rgba(255,255,255,0.1), 0 0 30rpx rgba(0, 212, 255, 0.4);
        position: absolute;
    }
    
    .sphere-shadow {
        width: 150rpx;
        height: 30rpx;
        background: rgba(0, 212, 255, 0.15);
        border-radius: 50%;
        margin-top: 20rpx;
        animation: shadow-anim 3s ease-in-out infinite;
    }
    
    @keyframes sphere-float {
        0%, 100% { transform: translateY(0); }
        50% { transform: translateY(-30rpx); }
    }
    
    @keyframes sphere-pulse {
        0%, 100% { opacity: 0.5; transform: scale(1); }
        50% { opacity: 0.9; transform: scale(1.1); }
    }
    
    @keyframes sphere-rotate {
        from { transform: rotate(0deg); }
        to { transform: rotate(360deg); }
    }
    
    @keyframes sphere-rotate-reverse {
        from { transform: rotate(360deg); }
        to { transform: rotate(0deg); }
    }
    
    @keyframes shadow-anim {
        0%, 100% { transform: scale(1); opacity: 0.4; }
        50% { transform: scale(0.7); opacity: 0.2; }
    }
</style>
