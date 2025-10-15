<script setup>

defineProps({
  iconImage: String,
  iconName: String
})

</script>

<template>
    <button id="icon-container">
      <!-- Add svg here for component-->
      <img id="icon-logo" :alt="iconName" :src="iconImage"></img>
      <p>{{ iconName }}</p>
    </button>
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
  min-width: 300px;
  flex-direction: row;
}

p {
    font-family: "Medium-font";
    font-size: 16px;
    color: #DFF8EB;
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
</style>
