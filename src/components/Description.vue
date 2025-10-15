<script setup>
defineProps({
    iconDescription: String
})
</script>

<template>
    <div id="description-container">
        <p>{{ iconDescription }}</p>
    </div>
</template>
<style scoped>
p {
    font-family: "Medium-font";
    font-size: 16px;
    color: #DFF8EB;
    padding: 0;
    padding-top: 0.7em;
    font-weight: 500;
}
</style>