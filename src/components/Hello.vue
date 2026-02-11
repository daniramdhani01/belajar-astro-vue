<script setup>
import { ref } from 'vue';

const counter = ref(0)
</script>

<template>
    <h1>Hello</h1>
    <button @click="counter++">Increment : {{ counter }}</button>
</template>

<style scoped>

</style>