<script setup>
defineProps({
    iconImage: String,
    iconName: String
})
</script>

<template>
    <div id="icon-container">
        <img id="icon" :alt="iconName" :src="iconImage"></img>
        <p>{{ iconName }}</p>
    </div>
</template>

<style scoped>
#icon-container {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    flex-direction: column;
}

#icon {
    max-width: 54px;
    max-height: 54px;
    border: solid 3px #1e3b29;
    background-color: #ffffff;
}

p {
    font-family: "Medium-font";
    font-size: 16px;
    color: #DFF8EB;
    text-align: center;  
}
</style>