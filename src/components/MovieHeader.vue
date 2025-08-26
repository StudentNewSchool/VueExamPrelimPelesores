<!--Part 5-->
<!--Part 7 also-->
<template>
  <header>
    <h1>🎬 Movie Library - {{ subtitle }}</h1>
  </header>
</template>

<script setup>
defineProps({
  subtitle: {
    type: String,
    required: true
  }
})
</script>

<style scoped>
h1 {
  font-weight: bold;
  background: linear-gradient(90deg, rgb(9, 255, 0), blue, rgb(158, 10, 10)); 
  background-clip: text;
}
</style>


