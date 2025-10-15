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
    flex-direction: row;
    margin-left: 60px;
}

#icon {
    max-width: 54px;
    max-height: 54px;
    margin-right: 20px;
}

p {
    font-family: "Medium-font";
    font-size: 16px;
    color: #DFF8EB;
    text-align: center;
}
</style>