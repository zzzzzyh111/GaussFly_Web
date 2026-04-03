<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue';
import * as GaussianSplats3D from '@mkkellogg/gaussian-splats-3d';

type SceneCase = {
  key: string;
  label: string;
  format: string;
  path: string;
  cameraPosition: [number, number, number];
  cameraLookAt: [number, number, number];
  sceneOptions: Parameters<GaussianSplats3D.Viewer['addSplatScene']>[1];
};

const assetPath = (path: string) => `${import.meta.env.BASE_URL}${path}`;

const degreesToRadians = (degrees: number) => degrees * (Math.PI / 180);

const quaternionFromEulerDegrees = (x: number, y: number, z: number): [number, number, number, number] => {
  const halfX = degreesToRadians(x) / 2;
  const halfY = degreesToRadians(y) / 2;
  const halfZ = degreesToRadians(z) / 2;

  const sinX = Math.sin(halfX);
  const cosX = Math.cos(halfX);
  const sinY = Math.sin(halfY);
  const cosY = Math.cos(halfY);
  const sinZ = Math.sin(halfZ);
  const cosZ = Math.cos(halfZ);

  return [
    sinX * cosY * cosZ - cosX * sinY * sinZ,
    cosX * sinY * cosZ + sinX * cosY * sinZ,
    cosX * cosY * sinZ - sinX * sinY * cosZ,
    cosX * cosY * cosZ + sinX * sinY * sinZ,
  ];
};

const sceneCases: SceneCase[] = [
  {
    key: 'case-1',
    label: 'Scene A',
    format: '.splat',
    path: assetPath('3dgs/arclab.splat'),
    cameraPosition: [0.5, -1.0, 4.8],
    cameraLookAt: [0, -1.0, -0.2],
    sceneOptions: {
      splatAlphaRemovalThreshold: 5,
      showLoadingUI: true,
      progressiveLoad: true,
      position: [0, 0, 0.5],
      rotation: quaternionFromEulerDegrees(0, -10, 0),
      scale: [1, 1, 1],
      format: GaussianSplats3D.SceneFormat.Splat,
    },
  },
  {
    key: 'case-2',
    label: 'Scene B',
    format: '.splat',
    path: assetPath('3dgs/uavlab.splat'),
    cameraPosition: [0.5, -1.0, 4.4],
    cameraLookAt: [0, -1.0, -0.2],
    sceneOptions: {
      splatAlphaRemovalThreshold: 5,
      showLoadingUI: true,
      progressiveLoad: true,
      position: [0, 0, 0.5],
      rotation: quaternionFromEulerDegrees(0, 0, 0),
      scale: [1, 1, 1],
      format: GaussianSplats3D.SceneFormat.Splat,
    },
  },
  {
    key: 'case-3',
    label: 'Obstacle 1',
    format: '.ply',
    path: assetPath('3dgs/obstacle1.ply'),
    cameraPosition: [0.2, -0.9, 7.2],
    cameraLookAt: [0, -0.9, 0.1],
    sceneOptions: {
      splatAlphaRemovalThreshold: 0,
      showLoadingUI: true,
      position: [0, 0, 0.5],
      rotation: quaternionFromEulerDegrees(0, 8, 0),
      scale: [1, 1, 1],
      format: GaussianSplats3D.SceneFormat.Ply,
    },
  },
  {
    key: 'case-4',
    label: 'Obstacle 2',
    format: '.ply',
    path: assetPath('3dgs/obstacle2.ply'),
    cameraPosition: [-0.8, -1.0, 7.0],
    cameraLookAt: [-0.2, -1.0, 0.4],
    sceneOptions: {
      splatAlphaRemovalThreshold: 0,
      showLoadingUI: true,
      position: [0, 0, 0.5],
      rotation: quaternionFromEulerDegrees(0, 22, 0),
      scale: [1, 1, 1],
      format: GaussianSplats3D.SceneFormat.Ply,
    },
  },
  {
    key: 'case-5',
    label: 'Target',
    format: '.ply',
    path: assetPath('3dgs/target.ply'),
    cameraPosition: [-0.6, -0.95, 7.1],
    cameraLookAt: [0, -1.0, 0.2],
    sceneOptions: {
      splatAlphaRemovalThreshold: 0,
      showLoadingUI: true,
      position: [0, 0, 0.5],
      rotation: quaternionFromEulerDegrees(0, -18, 0),
      scale: [1, 1, 1],
      format: GaussianSplats3D.SceneFormat.Ply,
    },
  },
];

const containerRef = ref<HTMLElement | null>(null);
const activeCaseKey = ref(sceneCases[0].key);
const isSwitching = ref(false);
const loadError = ref('');

let viewer: GaussianSplats3D.Viewer | null = null;
let viewerMountElement: HTMLDivElement | null = null;
let viewerStarted = false;
let loadSequence = 0;
let hasLoadedScene = false;

const controlLimits = {
  minPolarAngle: Math.PI * 0.3,
  maxPolarAngle: Math.PI * 0.5,
  minAzimuthAngle: -Math.PI / 5,
  maxAzimuthAngle: Math.PI / 5,
  minDistance: 3.2,
  maxDistance: 6.5,
  minZoom: 0.8,
  maxZoom: 2.4,
};

const removeNodeIfPresent = (node: Node | null | undefined) => {
  if (node?.parentNode) {
    node.parentNode.removeChild(node);
  }
};

const disposeViewer = async () => {
  if (!viewer) {
    removeNodeIfPresent(viewerMountElement);
    viewerMountElement = null;
    hasLoadedScene = false;
    return;
  }

  const currentViewer = viewer;
  const currentMountElement = viewerMountElement;

  viewer = null;
  viewerMountElement = null;
  viewerStarted = false;
  hasLoadedScene = false;

  const unsafeViewer = currentViewer as GaussianSplats3D.Viewer & Record<string, any>;
  unsafeViewer.disposing = true;

  const waitPromises: Promise<unknown>[] = [];
  const downloadPromises = Object.values(unsafeViewer.splatSceneDownloadPromises || {});
  for (const downloadPromise of downloadPromises) {
    if (downloadPromise?.promise) {
      waitPromises.push(downloadPromise.promise);
    }
    try {
      downloadPromise.abort?.('Scene disposed');
    } catch (error) {
      console.warn(error);
    }
  }

  if (unsafeViewer.sortPromise) {
    waitPromises.push(unsafeViewer.sortPromise);
  }

  try {
    await Promise.allSettled(waitPromises);
  } catch (error) {
    console.warn(error);
  }

  currentViewer.stop?.();
  currentViewer.orthographicControls?.dispose?.();
  currentViewer.perspectiveControls?.dispose?.();
  unsafeViewer.orthographicControls = null;
  unsafeViewer.perspectiveControls = null;
  unsafeViewer.controls = null;
  unsafeViewer.splatMesh?.dispose?.();
  unsafeViewer.splatMesh = null;
  unsafeViewer.sceneHelper?.dispose?.();
  unsafeViewer.sceneHelper = null;

  if (unsafeViewer.resizeObserver && currentViewer.rootElement) {
    unsafeViewer.resizeObserver.unobserve(currentViewer.rootElement);
    unsafeViewer.resizeObserver = null;
  }

  unsafeViewer.disposeSortWorker?.();
  unsafeViewer.removeEventHandlers?.();

  unsafeViewer.loadingSpinner?.removeAllTasks?.();
  unsafeViewer.loadingSpinner?.setContainer?.(null);
  unsafeViewer.loadingProgressBar?.hide?.();
  unsafeViewer.loadingProgressBar?.setContainer?.(null);
  unsafeViewer.infoPanel?.setContainer?.(null);

  if (currentViewer.renderer) {
    currentViewer.renderer.forceContextLoss?.();
    removeNodeIfPresent(currentViewer.renderer.domElement);
    currentViewer.renderer.dispose?.();
    currentViewer.renderer = null;
  }

  unsafeViewer.camera = null;
  unsafeViewer.threeScene = null;
  unsafeViewer.splatRenderReady = false;
  unsafeViewer.initialized = false;
  unsafeViewer.sortPromise = null;
  unsafeViewer.splatSceneDownloadPromises = {};
  unsafeViewer.splatSceneDownloadAndBuildPromise = null;
  unsafeViewer.sortWorkerSortedIndexes = null;
  unsafeViewer.sortWorkerIndexesToSort = null;
  unsafeViewer.sortWorkerPrecomputedDistances = null;
  unsafeViewer.sortWorkerTransforms = null;
  unsafeViewer.disposed = true;
  unsafeViewer.disposing = false;
  unsafeViewer.disposePromise = null;

  removeNodeIfPresent(currentMountElement);
};

const disableClickToFocus = (currentViewer: GaussianSplats3D.Viewer) => {
  const unsafeViewer = currentViewer as GaussianSplats3D.Viewer & Record<string, any>;
  unsafeViewer.checkForFocalPointChange = () => {};
  unsafeViewer.onMouseClick = () => {};
};

const waitForNextFrame = () => {
  return new Promise<void>((resolve) => {
    window.requestAnimationFrame(() => resolve());
  });
};

const waitForViewerIdle = async (currentViewer: GaussianSplats3D.Viewer, sequence: number) => {
  const unsafeViewer = currentViewer as GaussianSplats3D.Viewer & Record<string, any>;
  const startTime = performance.now();

  while (sequence === loadSequence) {
    const isBusy = Boolean(unsafeViewer.isLoadingOrUnloading?.());
    if (!isBusy) {
      return;
    }

    if (performance.now() - startTime > 60000) {
      throw new Error('Timed out while waiting for the 3DGS scene to finish loading.');
    }

    await new Promise<void>((resolve) => {
      window.setTimeout(resolve, 50);
    });
  }
};

const createViewer = (sceneCase: SceneCase) => {
  const containerElement = containerRef.value;
  if (!containerElement) {
    return null;
  }

  const mountElement = document.createElement('div');
  mountElement.className = 'gs-mount';
  containerElement.appendChild(mountElement);
  viewerMountElement = mountElement;

  const nextViewer = new GaussianSplats3D.Viewer({
    rootElement: mountElement,
    cameraUp: [0, -1, 0],
    initialCameraPosition: sceneCase.cameraPosition,
    initialCameraLookAt: sceneCase.cameraLookAt,
    sharedMemoryForWorkers: false,
    gpuAcceleratedSort: false,
    sceneRevealMode: GaussianSplats3D.SceneRevealMode.Instant,
  });
  disableClickToFocus(nextViewer);

  for (const controls of [nextViewer.perspectiveControls, nextViewer.orthographicControls]) {
    if (!controls) {
      continue;
    }

    controls.minPolarAngle = controlLimits.minPolarAngle;
    controls.maxPolarAngle = controlLimits.maxPolarAngle;
    controls.minAzimuthAngle = controlLimits.minAzimuthAngle;
    controls.maxAzimuthAngle = controlLimits.maxAzimuthAngle;
    controls.minDistance = controlLimits.minDistance;
    controls.maxDistance = controlLimits.maxDistance;
    controls.minZoom = controlLimits.minZoom;
    controls.maxZoom = controlLimits.maxZoom;
    controls.update();
  }

  return nextViewer;
};

const applySceneView = (currentViewer: GaussianSplats3D.Viewer, sceneCase: SceneCase) => {
  const [cameraX, cameraY, cameraZ] = sceneCase.cameraPosition;
  const [targetX, targetY, targetZ] = sceneCase.cameraLookAt;

  currentViewer.camera.position.set(cameraX, cameraY, cameraZ);
  currentViewer.perspectiveCamera?.position.set(cameraX, cameraY, cameraZ);
  currentViewer.orthographicCamera?.position.set(cameraX, cameraY, cameraZ);

  for (const controls of [currentViewer.perspectiveControls, currentViewer.orthographicControls]) {
    if (!controls) {
      continue;
    }

    controls.target.set(targetX, targetY, targetZ);
    controls.update();
    controls.saveState();
  }
};

const loadScene = async (sceneCase: SceneCase) => {
  const currentSequence = ++loadSequence;
  isSwitching.value = true;
  loadError.value = '';

  try {
    let currentViewer = viewer;
    if (!currentViewer) {
      const nextViewer = createViewer(sceneCase);
      if (!nextViewer) {
        return;
      }

      viewer = nextViewer;
      currentViewer = nextViewer;
    }

    if (!currentViewer) {
      return;
    }

    if (!viewerStarted) {
      currentViewer.start();
      currentViewer.perspectiveControls.stopListenToKeyEvents();
      currentViewer.orthographicControls.stopListenToKeyEvents();
      viewerStarted = true;
    }

    if (hasLoadedScene) {
      await waitForViewerIdle(currentViewer, currentSequence);

      if (currentSequence !== loadSequence) {
        return;
      }

      await currentViewer.removeSplatScene(0, false);
      await waitForNextFrame();

      if (currentSequence !== loadSequence) {
        return;
      }

      hasLoadedScene = false;
    }

    await currentViewer.addSplatScene(sceneCase.path, {
      ...sceneCase.sceneOptions,
      showLoadingUI: true,
    });

    const progressiveLoadEnabled = Boolean(
      (sceneCase.sceneOptions as Record<string, unknown>).progressiveLoad
    );
    if (progressiveLoadEnabled) {
      await waitForViewerIdle(currentViewer, currentSequence);
    }

    if (currentSequence !== loadSequence) {
      return;
    }

    applySceneView(currentViewer, sceneCase);
    hasLoadedScene = true;
    activeCaseKey.value = sceneCase.key;
  } catch (error) {
    if (currentSequence === loadSequence) {
      hasLoadedScene = false;
      loadError.value = error instanceof Error ? error.message : 'Failed to load the 3DGS scene.';
      console.error(error);
    }
  } finally {
    if (currentSequence === loadSequence) {
      isSwitching.value = false;
    }
  }
};

const handleCaseChange = async (key: string) => {
  if (isSwitching.value || key === activeCaseKey.value) {
    return;
  }

  const nextCase = sceneCases.find((item) => item.key === key);
  if (!nextCase) {
    return;
  }

  await loadScene(nextCase);
};

onMounted(() => {
  void loadScene(sceneCases[0]);
});

onBeforeUnmount(() => {
  loadSequence += 1;
  void disposeViewer();
});
</script>

<template>
  <div>
    <el-divider />

    <el-row justify="center">
      <h1 class="section-title">3DGS Model</h1>
    </el-row>

    <el-row justify="center" class="case-row">
      <el-col :xs="24" :sm="20" :md="16" :lg="12" :xl="12">
        <div class="scene-switcher">
          <button
            v-for="sceneCase in sceneCases"
            :key="sceneCase.key"
            type="button"
            class="scene-button"
            :class="{ 'scene-button-active': activeCaseKey === sceneCase.key }"
            :disabled="isSwitching"
            @click="handleCaseChange(sceneCase.key)"
          >
            {{ sceneCase.label }}
          </button>
        </div>
      </el-col>
    </el-row>

    <el-row justify="center">
      <el-col :xs="24" :sm="20" :md="16" :lg="12" :xl="12">
        <el-col :xs="24" :sm="21" style="margin: 0 auto;">
          <div ref="containerRef" class="gs-container"></div>
        </el-col>
        <p class="case-status">
          Current scene: {{ sceneCases.find((item) => item.key === activeCaseKey)?.label }}
          <span v-if="isSwitching">, switching...</span>
        </p>
        <p v-if="loadError" class="case-error">{{ loadError }}</p>
      </el-col>
    </el-row>
  </div>
</template>

<style>
.case-row {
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

.gs-container {
  width: 100%;
  aspect-ratio: 16 / 9;
  position: relative;
}

.gs-mount {
  width: 100%;
  height: 100%;
}

.case-status {
  margin: 14px auto 0;
  text-align: center;
  font-size: 14px;
  color: #606266;
}

.case-error {
  margin: 10px auto 0;
  text-align: center;
  font-size: 14px;
  color: #d03050;
}

.spinnerPrimary0 {
  display: none !important;
}

.spinnerOuterContainer0 {
  height: 100% !important;
  margin: 0 auto !important;
  top: 0 !important;
  left: 0 !important;
}

.spinnerContainerPrimary0 {
  padding-top: 0% !important;
  position: relative !important;
  transform: none !important;
  width: fit-content !important;
  margin: 0 auto !important;
  left: 0 !important;
  padding: 10px 20px !important;
}

.messageContainerPrimary0 {
  padding-top: 0% !important;
}
</style>
