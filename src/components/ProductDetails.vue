<script setup>
defineProps({
    details: {
        type: Array,
        required: true
    }
})
</script>

<template>
<div>
    <ul>
        <li v-for="detail in details" :key="index">{{ detail }}</li>
    </ul>
</div>
</template>
