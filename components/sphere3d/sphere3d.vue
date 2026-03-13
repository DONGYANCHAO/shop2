<template>
    <view class="sphere-container">
        <view class="sphere-wrapper">
            <view class="sphere">
                <view class="sphere-highlight"></view>
                <view class="sphere-grain"></view>
                <view class="sphere-glow"></view>
            </view>
        </view>
    </view>
</template>

<script>
export default {
    name: 'Sphere3d'
}
</script>

<style scoped>
.sphere-container {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 1;
    overflow: hidden;
}

.sphere-wrapper {
    position: absolute;
    right: 30rpx;
    top: 200rpx;
    width: 180rpx;
    height: 180rpx;
    animation: float 4s ease-in-out infinite;
}

.sphere {
    position: relative;
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: radial-gradient(circle at 35% 35%, 
        #4a6fa5 0%, 
        #2d4a7c 25%, 
        #1a3254 50%, 
        #0d1f33 75%, 
        #050d17 100%);
    box-shadow: 
        inset -25rpx -25rpx 50rpx rgba(0, 0, 0, 0.7),
        inset 15rpx 15rpx 40rpx rgba(120, 180, 255, 0.2),
        0 0 80rpx rgba(70, 130, 220, 0.6),
        0 0 120rpx rgba(50, 100, 180, 0.4),
        0 0 160rpx rgba(30, 80, 150, 0.2);
    animation: rotate 30s linear infinite;
    overflow: hidden;
}

.sphere-highlight {
    position: absolute;
    top: 12%;
    left: 18%;
    width: 30%;
    height: 30%;
    border-radius: 50%;
    background: radial-gradient(circle, 
        rgba(255, 255, 255, 0.7) 0%, 
        rgba(180, 220, 255, 0.3) 40%, 
        transparent 70%);
    filter: blur(3px);
}

.sphere-grain {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background-image: 
        radial-gradient(circle at 20% 30%, rgba(255, 255, 255, 0.15) 0%, transparent 2%),
        radial-gradient(circle at 40% 70%, rgba(255, 255, 255, 0.1) 0%, transparent 1.5%),
        radial-gradient(circle at 60% 20%, rgba(255, 255, 255, 0.12) 0%, transparent 1.8%),
        radial-gradient(circle at 80% 50%, rgba(255, 255, 255, 0.08) 0%, transparent 1.2%),
        radial-gradient(circle at 30% 80%, rgba(255, 255, 255, 0.1) 0%, transparent 1.6%),
        radial-gradient(circle at 70% 85%, rgba(255, 255, 255, 0.09) 0%, transparent 1.4%),
        radial-gradient(circle at 15% 55%, rgba(255, 255, 255, 0.11) 0%, transparent 1.3%),
        radial-gradient(circle at 85% 25%, rgba(255, 255, 255, 0.13) 0%, transparent 1.7%),
        radial-gradient(circle at 50% 45%, rgba(255, 255, 255, 0.07) 0%, transparent 1.1%),
        radial-gradient(circle at 25% 15%, rgba(255, 255, 255, 0.14) 0%, transparent 2.2%),
        radial-gradient(circle at 65% 60%, rgba(255, 255, 255, 0.06) 0%, transparent 1%),
        radial-gradient(circle at 45% 35%, rgba(255, 255, 255, 0.08) 0%, transparent 1.5%),
        radial-gradient(circle at 75% 75%, rgba(255, 255, 255, 0.1) 0%, transparent 1.8%),
        radial-gradient(circle at 35% 50%, rgba(255, 255, 255, 0.09) 0%, transparent 1.2%),
        radial-gradient(circle at 55% 10%, rgba(255, 255, 255, 0.11) 0%, transparent 1.6%),
        radial-gradient(circle at 10% 70%, rgba(255, 255, 255, 0.07) 0%, transparent 1.4%),
        radial-gradient(circle at 90% 65%, rgba(255, 255, 255, 0.12) 0%, transparent 1.9%),
        radial-gradient(circle at 5% 40%, rgba(255, 255, 255, 0.06) 0%, transparent 1.1%),
        radial-gradient(circle at 95% 35%, rgba(255, 255, 255, 0.08) 0%, transparent 1.3%),
        radial-gradient(circle at 22% 88%, rgba(255, 255, 255, 0.1) 0%, transparent 1.5%),
        radial-gradient(circle at 78% 12%, rgba(255, 255, 255, 0.09) 0%, transparent 1.7%),
        radial-gradient(circle at 42% 22%, rgba(255, 255, 255, 0.11) 0%, transparent 1.4%),
        radial-gradient(circle at 58% 78%, rgba(255, 255, 255, 0.07) 0%, transparent 1.2%),
        radial-gradient(circle at 88% 88%, rgba(255, 255, 255, 0.13) 0%, transparent 2%),
        radial-gradient(circle at 12% 12%, rgba(255, 255, 255, 0.08) 0%, transparent 1.6%);
    opacity: 0.9;
    animation: grainMove 20s linear infinite;
}

.sphere-glow {
    position: absolute;
    top: -15%;
    left: -15%;
    width: 130%;
    height: 130%;
    border-radius: 50%;
    background: transparent;
    box-shadow: 
        0 0 40rpx rgba(80, 150, 255, 0.5),
        0 0 80rpx rgba(60, 120, 220, 0.3);
    animation: pulse 3s ease-in-out infinite;
}

@keyframes float {
    0%, 100% {
        transform: translateY(0) rotate(0deg);
    }
    25% {
        transform: translateY(-20rpx) rotate(2deg);
    }
    50% {
        transform: translateY(0) rotate(0deg);
    }
    75% {
        transform: translateY(20rpx) rotate(-2deg);
    }
}

@keyframes rotate {
    0% {
        transform: rotate(0deg);
    }
    100% {
        transform: rotate(360deg);
    }
}

@keyframes pulse {
    0%, 100% {
        opacity: 0.6;
        transform: scale(1);
    }
    50% {
        opacity: 1;
        transform: scale(1.03);
    }
}

@keyframes grainMove {
    0% {
        transform: rotate(0deg);
    }
    100% {
        transform: rotate(-360deg);
    }
}
</style>
