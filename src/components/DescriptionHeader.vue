<script setup>
    defineProps({
        descriptionName: String
    })
</script>

<template>
    <div id="description-header">
        <!-- Add component svg -->
        <p>{{ descriptionName }}</p>
    </div>
</template>

<style scoped>
#description-header {
  background-color: #111112;
  border: solid 2px #DFF8EB;
  box-sizing: border-box;
  min-width: 200px;
  height: 100px;
  display: flex;
  align-items: center;
}

p {
    font-family: "Bold-font";
    font-size: 60px;
    padding: 0.3em;
}
</style>