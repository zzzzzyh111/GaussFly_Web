<script setup>
</script>

<template>
  <div>
    <el-divider />

    <el-row justify="center">
      <h1 class="section-title">Explainer Video</h1>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="20" :md="16" :lg="12" :xl="10">
        <div class="video-container">
          <video controls muted preload="metadata" playsinline>
            <source src="/video/video.mp4" type="video/mp4">
          </video>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<style scoped>
.video-container {
  margin-top: 20px;
  width: 100%;
}

video {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
}
</style>
