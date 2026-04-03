<script>
import Title from './sections/Title.vue'
import Abstract from './sections/Abstract.vue'
import FrameworkFigure from './sections/FrameworkFigure.vue'
import YouTubeVideo from './sections/YouTubeVideo.vue'
import BibTeX from './sections/BibTeX.vue'
import ImageSlider from './sections/ImageSlider.vue'
import ImageSliderInner from './sections/ImageSliderInner.vue'
import ImageSelector from './sections/ImageSelector.vue'
import Echart from './sections/Echart.vue'
import Table from './sections/Table.vue'
import Collapse from './sections/Collapse.vue'
import SeletionForComparison from './sections/SeletionForComparison.vue'
import Comment from './sections/Comment.vue'
import Model3D from './sections/Model3D.vue'
import GaussianSplats3D from './sections/GaussianSplats3D.vue'

export default {
  components: {
    Title,
    Abstract,
    FrameworkFigure,
    YouTubeVideo,
    BibTeX,
    ImageSlider,
    ImageSliderInner,
    ImageSelector,
    Echart,
    Collapse,
    Table,
    SeletionForComparison,
    Comment,
    Model3D,
    GaussianSplats3D
  }
}
</script>

<template>
  <Title/>
  <FrameworkFigure/>
  <Abstract/>
  <YouTubeVideo/>
  <GaussianSplats3D/>
  <ImageSelector/>
  <!-- <Table/> --> 
  <!-- <Collapse/> -->
  <!-- <Echart/> -->
  <!-- <Model3D/> -->
  <!-- <SeletionForComparison/> -->
  <!-- <ImageSliderInner/> -->
  <!-- <ImageSlider/> -->
  <BibTeX/>
  <!-- <Comment/> -->
</template>
