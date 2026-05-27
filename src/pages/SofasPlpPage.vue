<script setup>
import SpecGroup from "../components/SpecGroup.vue";
import { sofasPlpSpecs } from "../data/rhLayout.js";

const groups = [
  { key: "product", title: "商品列表主图区域", desktop: sofasPlpSpecs.desktop.product, mobile: sofasPlpSpecs.mobile.product },
  { key: "badge", title: "材质 / 工艺标记图区域", desktop: sofasPlpSpecs.desktop.badge, mobile: sofasPlpSpecs.mobile.badge },
  { key: "swatch", title: "商品色板缩略图区域", desktop: sofasPlpSpecs.desktop.swatch, mobile: sofasPlpSpecs.mobile.swatch },
];
</script>

<template>
  <SpecGroup title="Living 沙发商品列表页" :desktop="sofasPlpSpecs.desktop" :mobile="sofasPlpSpecs.mobile" :groups="groups" />
</template>
