<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from "vue";
import RhFooter from "./components/RhFooter.vue";
import RhHeader from "./components/RhHeader.vue";
import BabyChildPage from "./pages/BabyChildPage.vue";
import HomePage from "./pages/HomePage.vue";
import MissingExtractionPage from "./pages/MissingExtractionPage.vue";
import OutdoorPage from "./pages/OutdoorPage.vue";
import SalePage from "./pages/SalePage.vue";
import SofaPdpPage from "./pages/SofaPdpPage.vue";
import SofasPlpPage from "./pages/SofasPlpPage.vue";
import TeenPage from "./pages/TeenPage.vue";

const pageRoutes = {
  home: "/",
  sale: "/sale",
  outdoor: "/outdoor",
  "sofas-plp": "/sofas-plp",
  "sofa-pdp": "/sofa-pdp",
  teen: "/teen",
  "baby-child": "/baby-child",
  missing: "/missing",
};

const routePages = Object.fromEntries(Object.entries(pageRoutes).map(([page, path]) => [path, page]));

const pageFromPath = (path) => routePages[path.replace(/\/$/, "") || "/"] || "missing";

const currentPage = ref(pageFromPath(window.location.pathname));

const pageComponent = computed(() => {
  if (currentPage.value === "home") return HomePage;
  if (currentPage.value === "sale") return SalePage;
  if (currentPage.value === "outdoor") return OutdoorPage;
  if (currentPage.value === "sofas-plp") return SofasPlpPage;
  if (currentPage.value === "sofa-pdp") return SofaPdpPage;
  if (currentPage.value === "teen") return TeenPage;
  if (currentPage.value === "baby-child") return BabyChildPage;
  return MissingExtractionPage;
});

const syncPageFromLocation = () => {
  currentPage.value = pageFromPath(window.location.pathname);
};

watch(currentPage, (page) => {
  const nextPath = pageRoutes[page] || pageRoutes.missing;
  if (window.location.pathname !== nextPath) {
    window.history.pushState({ page }, "", nextPath);
  }
});

onMounted(() => {
  window.addEventListener("popstate", syncPageFromLocation);
});

onBeforeUnmount(() => {
  window.removeEventListener("popstate", syncPageFromLocation);
});
</script>

<template>
  <RhHeader v-model:page="currentPage" />
  <main class="app-main">
    <component :is="pageComponent" />
  </main>
  <RhFooter />
</template>
