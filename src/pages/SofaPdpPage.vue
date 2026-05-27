<script setup>
import SpecGroup from "../components/SpecGroup.vue";
import { sofaPdpSpecs } from "../data/rhLayout.js";

const groups = [
  { key: "main", title: "商品详情主图区域", desktop: sofaPdpSpecs.desktop.main, mobile: sofaPdpSpecs.mobile.main },
  { key: "related", title: "相关推荐商品图区域", desktop: sofaPdpSpecs.desktop.related, mobile: sofaPdpSpecs.mobile.related },
  { key: "banner", title: "横向说明 / 资产图区域", desktop: sofaPdpSpecs.desktop.banner, mobile: sofaPdpSpecs.mobile.banner },
];
</script>

<template>
  <SpecGroup title="沙发商品详情页" :desktop="sofaPdpSpecs.desktop" :mobile="sofaPdpSpecs.mobile" :groups="groups" />
</template>
