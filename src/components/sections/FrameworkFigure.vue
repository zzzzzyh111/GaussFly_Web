<script setup lang="ts">
import { VueLatex } from 'vatex';

const frameworkImageSrc = `${import.meta.env.BASE_URL}Framework.jpeg`;
</script>

<template>
  <div>
    <el-divider />

    <el-row justify="center">
      <h1 class="section-title">Framework Overview</h1>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="22" :md="18" :lg="14" :xl="13">
        <div class="figure-frame">
          <img
            class="framework-image"
            :src="frameworkImageSrc"
            alt="Framework overview diagram"
          >
        </div>
      </el-col>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="22" :md="18" :lg="14" :xl="13">
        <div class="figure-caption">
          <p class="caption-text">
            Overview of the proposed framework. (A) 3DGS-Based Scene Reconstruction. Background environments and foreground assets are reconstructed independently. By utilizing a frozen SAM2 model (Ravi et al., 2025) for asset masking, the framework enables flexible object composition and extensive domain randomization to generate diverse simulation environments. (B) Contrastive Representation Learning. Visual observations are rendered on-the-fly based on camera intrinsics and extrinsics. Two differently augmented views of the same rendered image are processed by CNN encoders, and an InfoNCE loss
            <VueLatex expression="\mathcal{L}_{\mathrm{InfoNCE}}" />
            is applied to align their latent representations, thereby extracting noise-resilient visual features. The optimized CNN encoder is subsequently frozen for policy learning. (C) Sim-to-Real Transfer. Benefiting from the high-fidelity 3DGS environments and robust latent representations, the trained visuomotor policy achieves seamless zero-shot transfer, demonstrating high navigation success rates across both simulation and real-world environments.
          </p>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<style scoped>
.figure-frame {
  margin-top: 20px;
  width: 100%;
  border-radius: 22px;
  border: 1px solid #e5e7eb;
  background: #ffffff;
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.08);
  overflow: hidden;
}

.framework-image {
  display: block;
  width: 100%;
  height: auto;
}

.figure-caption {
  margin-top: 18px;
  padding: 22px 24px;
  border-radius: 22px;
  border: 1px solid #e5e7eb;
  background: linear-gradient(180deg, #ffffff 0%, #f8fbff 100%);
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.08);
}

.caption-text {
  margin: 0;
  color: #444444;
  font-size: 19px;
  line-height: 2rem;
  text-align: left;
}

.figure-caption :deep(.katex) {
  font-size: 1em;
}

@media (max-width: 768px) {
  .figure-caption {
    padding: 18px 18px 20px;
  }

  .caption-text {
    font-size: 19px;
    line-height: 2rem;
  }
}
</style>
