<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Our verification toolbox</h1>
    <p>The tools our desk uses before a reader's photo runs.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Never name a person from a match alone.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
