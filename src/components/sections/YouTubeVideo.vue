<script setup lang="ts">
import { computed } from 'vue';

const youtubeUrl = 'https://youtu.be/nwZlAvrCiY8';

const embedUrl = computed(() => {
  try {
    const url = new URL(youtubeUrl);
    const host = url.hostname.replace('www.', '');

    if (host === 'youtu.be') {
      const videoId = url.pathname.slice(1);
      return videoId ? `https://www.youtube.com/embed/${videoId}?rel=0` : '';
    }

    if (host === 'youtube.com' || host === 'm.youtube.com') {
      if (url.pathname.startsWith('/embed/')) {
        return `${url.origin}${url.pathname}${url.search || '?rel=0'}`;
      }

      const videoId = url.searchParams.get('v');
      return videoId ? `https://www.youtube.com/embed/${videoId}?rel=0` : '';
    }

    return '';
  } catch {
    return '';
  }
});
</script>

<template>
  <div>
    <el-divider />

    <el-row justify="center">
      <h1 class="section-title">Video</h1>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="22" :md="18" :lg="14" :xl="13">
        <div class="video-frame">
          <iframe
            v-if="embedUrl"
            class="youtube-player"
            :src="embedUrl"
            title="YouTube video player"
            loading="lazy"
            referrerpolicy="strict-origin-when-cross-origin"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            allowfullscreen
          />
          <div v-else class="video-placeholder">
            Paste your YouTube link into <code>youtubeUrl</code> in this component.
          </div>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<style scoped>
.video-frame {
  margin-top: 20px;
  width: 100%;
  border-radius: 22px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.08);
  overflow: hidden;
}

.youtube-player {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}

.video-placeholder {
  display: grid;
  place-items: center;
  min-height: 420px;
  padding: 24px;
  color: #475569;
  font-size: 18px;
  text-align: center;
}

.video-placeholder code {
  font-size: 0.95em;
}

@media (max-width: 768px) {
  .video-placeholder {
    min-height: 240px;
    font-size: 16px;
  }
}
</style>
