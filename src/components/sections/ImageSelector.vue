<script setup>
import { computed, ref, onMounted } from 'vue';

const assetPath = (path) => `${import.meta.env.BASE_URL}${path}`;

const selectorItems = [
  {
    key: '486',
    label: 'Real-World Trajectories',
    outputPath: assetPath('image_selector/output/result1.jpeg'),
    captionText:
      'Representative real-world flight trajectories in two indoor environments. Top: Third-person views of the AAV navigating towards the goal. Middle: Consecutive monocular FPV observations captured onboard. Bottom: Executed 2D flight trajectories with velocity profiles. Despite varying obstacle layouts and visual textures, the proposed framework achieves robust and collision-free zero-shot navigation across environments.',
  },
  {
    key: 'mmk',
    label: 'Simulation Trajectories',
    outputPath: assetPath('image_selector/output/result2.jpeg'),
    captionText:
      'Visualization of representative flight trajectories. Our framework (red) generates the smoothest and most direct path in the unseen environment, whereas baselines suffer from collisions or highly curved detours.ion from the same start marker.',
  },
];

const outputImages = [];

let outputImagePath = ref('');
let activeKey = ref(selectorItems[0].key);
let isLoading = ref(true);

const activeItem = computed(
  () => selectorItems.find((item) => item.key === activeKey.value) ?? selectorItems[0]
);

const preloadImageSelector = () => {
  const promises = [];

  for (let i = 0; i < selectorItems.length; i++) {
    const outputImg = new Image();
    outputImages[i] = outputImg;
    const outputPromise = new Promise((resolve) => {
      outputImg.onload = resolve;
    });
    outputImg.src = selectorItems[i].outputPath;
    promises.push(outputPromise);
  }

  return Promise.all(promises).then(() => {
    isLoading.value = false;
    console.log('preloadImageSelector finished');
  });
};

onMounted(() => {
  preloadImageSelector();
  handleChange(selectorItems[0].key);
});

const handleChange = (key) => {
  const index = selectorItems.findIndex((item) => item.key === key);
  if (index < 0) {
    return;
  }

  activeKey.value = key;
  outputImagePath.value = outputImages[index].src;
};
</script>

<template>
  <div>
    <el-divider />

    <el-row justify="center">
      <h1 class="section-title">Results</h1>
    </el-row>

    <el-row justify="center" class="selector-row">
      <el-col :xs="24" :sm="20" :md="16" :lg="12" :xl="12">
        <div class="scene-switcher">
          <button
            v-for="item in selectorItems"
            :key="item.key"
            type="button"
            class="scene-button"
            :class="{ 'scene-button-active': activeKey === item.key }"
            @click="handleChange(item.key)"
          >
            {{ item.label }}
          </button>
        </div>
      </el-col>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="22" :md="18" :lg="16" :xl="16">
        <el-row justify="center" style="margin-top: 10px;">
          <el-col :xs="24" :sm="22" :md="20" :lg="18" :xl="18">
            <el-skeleton
              style="width: 100%"
              :loading="isLoading"
              animated
              :throttle="1000"
            >
              <template #template>
                <el-skeleton-item variant="image" style="width: 100%; height: 100%" />
              </template>
              <template #default>
                <img :src="outputImagePath" class="selector-output">
              </template>
            </el-skeleton>
          </el-col>
        </el-row>

        <el-row justify="center" class="caption-row">
          <el-col :xs="24" :sm="22" :md="20" :lg="18" :xl="18">
            <div class="caption-panel">
              <p class="caption-text">{{ activeItem.captionText }}</p>
            </div>
          </el-col>
        </el-row>
      </el-col>
    </el-row>
  </div>
</template>

<style scoped>
.selector-row {
  margin-top: 18px;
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
  min-width: 168px;
  padding: 8px 14px;
  border: 1px solid #dcdfe6;
  border-radius: 999px;
  background: #ffffff;
  color: #303133;
  font-size: 14px;
  line-height: 1;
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

.selector-output {
  display: block;
  width: 100%;
  object-fit: contain;
}

.caption-row {
  margin-top: 18px;
}

.caption-panel {
  border: 1px solid #e5e7eb;
  border-radius: 22px;
  background: linear-gradient(180deg, #ffffff 0%, #f8fbff 100%);
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.08);
  padding: 22px 24px;
  text-align: left;
}

.caption-text {
  margin: 0;
  color: #444444;
  font-size: 19px;
  line-height: 2rem;
}

@media (max-width: 768px) {
  .scene-button {
    min-width: 150px;
  }

  .caption-panel {
    padding: 18px 18px 20px;
  }

  .caption-text {
    font-size: 19px;
    line-height: 2rem;
  }
}
</style>
