<script setup>
import ImageSpecPlaceholder from "../components/ImageSpecPlaceholder.vue";
import { homeHeroAssets, homeHighlights } from "../data/rhLayout.js";
</script>

<template>
  <section class="home-hero">
    <div class="home-hero-media">
      <ImageSpecPlaceholder
        class="desktop-home-image"
        :label="homeHeroAssets.desktop.label"
        :rendered="homeHeroAssets.desktop.rendered"
        recommended2x="2700 x 1816"
        file-size="WebP 320-620KB"
        :fit="homeHeroAssets.desktop.fit"
        ratio="1.49:1"
        :natural="homeHeroAssets.desktop.natural"
        tone="dark"
      />
      <ImageSpecPlaceholder
        class="mobile-home-image"
        :label="homeHeroAssets.mobile.label"
        :rendered="homeHeroAssets.mobile.rendered"
        recommended2x="780 x 1200"
        file-size="WebP 220-420KB"
        :fit="homeHeroAssets.mobile.fit"
        ratio="0.65:1"
        :natural="homeHeroAssets.mobile.natural"
        tone="dark"
      />
    </div>
    <div class="home-hero-copy">
      <p class="eyebrow">Welcome to the World of RH</p>
      <h1>RH</h1>
      <p>首页图片区域规格抽取</p>
    </div>
  </section>

  <section class="home-grid" aria-label="World of RH entry modules">
    <article v-for="item in homeHighlights" :key="item.title" class="home-entry">
      <div class="home-media-frame" :class="{ 'has-overlays': item.overlays }">
        <ImageSpecPlaceholder
          class="desktop-home-slot"
          :label="item.label"
          :rendered="item.desktopRendered"
          :recommended2x="item.recommended2x"
          :file-size="item.fileSize"
          :fit="item.fit"
          :ratio="item.ratio"
          :natural="item.desktopNatural"
        />
        <ImageSpecPlaceholder
          class="mobile-home-slot"
          :label="item.label"
          :rendered="item.mobileRendered"
          :recommended2x="item.mobileRecommended2x"
          :file-size="item.fileSize"
          :fit="item.fit"
          :ratio="item.ratio"
          :natural="item.mobileNatural"
        />
        <div v-if="item.overlays" class="sourcebook-overlay-slots" aria-label="Sourcebook layered cover slots">
          <div v-for="overlay in item.overlays" :key="overlay.label" class="sourcebook-cover-slot">
            <strong>{{ overlay.label }}</strong>
            <span>PC: {{ overlay.desktopRendered }}</span>
            <span>Mobile: {{ overlay.mobileRendered }}</span>
            <small>{{ overlay.sourceLevel }}</small>
          </div>
        </div>
      </div>
      <div>
        <h2>{{ item.title }}</h2>
        <small>来自已提供的 RH 首页电脑端和手机端布局 JSON。</small>
      </div>
    </article>
  </section>
</template>
