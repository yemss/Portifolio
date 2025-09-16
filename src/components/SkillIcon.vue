<script setup>

defineProps({
  iconImage: String,
  iconName: String
})

</script>

<template>
  <div class="block-element">
    <div id="icon-container">
      <img id="icon-logo" :alt="iconName" :src="iconImage"></img>
      <p>{{ iconName }}</p>
    </div>
  </div>
</template>

<style scoped>
.block-element {
  display: block;
}

#icon-logo {
  margin-right: 20px;
  border: solid 3px #1e3b29;
  background-color: #ffffff;
  max-width: 54px;
}

#icon-container {
  background-color: #111112;
  border: solid 2px #DFF8EB;
  box-sizing: border-box;
  display: flex;
  min-width: 200px;
  flex-direction: row;
}

p {
    font-weight: 500;
    color: #DFF8EB;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
</style>
