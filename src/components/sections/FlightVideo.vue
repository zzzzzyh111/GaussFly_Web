<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref } from 'vue';

type FlightVideoSet = {
  key: string;
  label: string;
  mainSrc: string;
  fovSrc: string;
  caption: string;
};

const videoSets: FlightVideoSet[] = [
  {
    key: 'set-1',
    label: 'Flight 1',
    mainSrc: '/video/video.mp4',
    fovSrc: '/video/video.mp4',
    caption: 'Main view: third-person drone flight. Overlay: onboard FOV video.',
  },
  {
    key: 'set-2',
    label: 'Flight 2',
    mainSrc: '/video/video.mp4',
    fovSrc: '/video/video.mp4',
    caption: 'Second synchronized flight clip. Replace these paths with your second video pair.',
  },
];

const mainVideoRef = ref<HTMLVideoElement | null>(null);
const fovVideoRef = ref<HTMLVideoElement | null>(null);
const activeVideoKey = ref(videoSets[0].key);
const isSwitching = ref(false);

const activeVideoSet = computed(() => {
  return videoSets.find((item) => item.key === activeVideoKey.value) ?? videoSets[0];
});

const preloadVideoElements: HTMLVideoElement[] = [];

const preloadVideoSources = () => {
  const uniqueSources = [...new Set(videoSets.flatMap((item) => [item.mainSrc, item.fovSrc]))];

  for (const source of uniqueSources) {
    const video = document.createElement('video');
    video.preload = 'auto';
    video.muted = true;
    video.playsInline = true;
    video.src = source;
    video.load();
    preloadVideoElements.push(video);
  }
};

const syncOverlayTime = () => {
  const mainVideo = mainVideoRef.value;
  const fovVideo = fovVideoRef.value;
  if (!mainVideo || !fovVideo) {
    return;
  }

  const drift = Math.abs(fovVideo.currentTime - mainVideo.currentTime);
  if (drift > 0.2) {
    fovVideo.currentTime = mainVideo.currentTime;
  }
};

const handleMainPlay = async () => {
  const mainVideo = mainVideoRef.value;
  const fovVideo = fovVideoRef.value;
  if (!mainVideo || !fovVideo) {
    return;
  }

  syncOverlayTime();
  fovVideo.playbackRate = mainVideo.playbackRate;

  try {
    await fovVideo.play();
  } catch {
    // Overlay autoplay may be blocked until the user interacts with the main player.
  }
};

const handleMainPause = () => {
  fovVideoRef.value?.pause();
};

const handleMainSeek = () => {
  syncOverlayTime();
};

const handleRateChange = () => {
  const mainVideo = mainVideoRef.value;
  const fovVideo = fovVideoRef.value;
  if (!mainVideo || !fovVideo) {
    return;
  }

  fovVideo.playbackRate = mainVideo.playbackRate;
};

const switchVideoSet = async (key: string) => {
  if (isSwitching.value || key === activeVideoKey.value) {
    return;
  }

  const mainVideo = mainVideoRef.value;
  const fovVideo = fovVideoRef.value;
  const resumePlayback = Boolean(mainVideo && !mainVideo.paused && !mainVideo.ended);

  mainVideo?.pause();
  fovVideo?.pause();

  isSwitching.value = true;
  activeVideoKey.value = key;

  await nextTick();

  const nextMainVideo = mainVideoRef.value;
  const nextFovVideo = fovVideoRef.value;
  if (!nextMainVideo || !nextFovVideo) {
    isSwitching.value = false;
    return;
  }

  nextMainVideo.load();
  nextFovVideo.load();
  nextFovVideo.currentTime = 0;
  nextMainVideo.currentTime = 0;

  if (resumePlayback) {
    try {
      await nextMainVideo.play();
    } catch {
      // Playback can stay paused if the browser blocks autoplay after a source swap.
    }
  }

  isSwitching.value = false;
};

onMounted(() => {
  preloadVideoSources();
});

onBeforeUnmount(() => {
  preloadVideoElements.length = 0;
});
</script>

<template>
  <div>
    <el-divider />

    <el-row justify="center">
      <h1 class="section-title">Flight Video</h1>
    </el-row>

    <el-row justify="center" class="switch-row">
      <el-col :xs="24" :sm="20" :md="16" :lg="13" :xl="12">
        <div class="scene-switcher">
          <button
            v-for="videoSet in videoSets"
            :key="videoSet.key"
            type="button"
            class="scene-button"
            :class="{ 'scene-button-active': activeVideoKey === videoSet.key }"
            :disabled="isSwitching"
            @click="switchVideoSet(videoSet.key)"
          >
            {{ videoSet.label }}
          </button>
        </div>
      </el-col>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="20" :md="16" :lg="13" :xl="12">
        <div class="video-container">
          <div class="video-stage">
            <video
              ref="mainVideoRef"
              class="main-video"
              controls
              muted
              preload="auto"
              playsinline
              :src="activeVideoSet.mainSrc"
              @play="handleMainPlay"
              @pause="handleMainPause"
              @seeking="handleMainSeek"
              @seeked="handleMainSeek"
              @timeupdate="handleMainSeek"
              @ratechange="handleRateChange"
            ></video>

            <div class="fov-overlay">
              <div class="overlay-label">FOV</div>
              <video
                ref="fovVideoRef"
                class="fov-video"
                muted
                preload="auto"
                playsinline
                :src="activeVideoSet.fovSrc"
              ></video>
            </div>
          </div>

          <p class="video-caption">
            {{ activeVideoSet.caption }}
          </p>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<style scoped>
.switch-row {
  margin-bottom: 14px;
}

.scene-switcher {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
}

.scene-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 132px;
  padding: 8px 14px;
  border: 1px solid #dcdfe6;
  border-radius: 999px;
  background: #ffffff;
  color: #303133;
  font-size: 14px;
  line-height: 1;
  justify-content: center;
  text-align: center;
  font-family: "Trebuchet MS", "Avenir Next", Arial, sans-serif;
  font-weight: 700;
  letter-spacing: 0.02em;
  cursor: pointer;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, color 0.2s ease;
}

.scene-button:hover {
  border-color: #409eff;
  color: #409eff;
}

.scene-button:disabled {
  cursor: wait;
  opacity: 0.7;
}

.scene-button-active {
  border-color: #409eff;
  background: #ecf5ff;
  color: #409eff;
  box-shadow: 0 6px 18px rgba(64, 158, 255, 0.12);
}

.video-container {
  margin-top: 20px;
}

.video-stage {
  position: relative;
  width: 100%;
}

.main-video {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border-radius: 18px;
  background: #000000;
}

.fov-overlay {
  position: absolute;
  right: 16px;
  bottom: 16px;
  width: clamp(110px, 23%, 180px);
  aspect-ratio: 1 / 1;
  padding: 8px;
  border-radius: 18px;
  background: rgba(12, 18, 32, 0.84);
  box-shadow: 0 16px 36px rgba(15, 23, 42, 0.26);
  backdrop-filter: blur(8px);
}

.overlay-label {
  position: absolute;
  top: -10px;
  left: 10px;
  padding: 4px 10px;
  border-radius: 999px;
  background: #0f172a;
  color: #f8fafc;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.fov-video {
  display: block;
  width: 100%;
  height: 100%;
  border-radius: 12px;
  object-fit: cover;
  background: #000000;
}

.video-caption {
  margin: 16px auto 0;
  text-align: center;
  font-size: 14px;
  color: #606266;
}

@media (max-width: 767px) {
  .fov-overlay {
    right: 10px;
    bottom: 10px;
    width: clamp(88px, 28%, 132px);
    border-radius: 14px;
    padding: 6px;
  }

  .overlay-label {
    top: -8px;
    left: 8px;
    padding: 3px 8px;
    font-size: 10px;
  }
}
</style>
