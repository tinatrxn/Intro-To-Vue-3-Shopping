<script setup>
defineProps({
    reviews: {
        type: Array,
        required: true
    }
})
</script>

<template>
    <div class="review-container">
        <h3>Reviews:</h3>
        <ul>
            <li v-for="(review, index) in reviews" :key="index">
            <span>{{ review.name }} gave this {{ review.rating }}</span>
            <span>"{{ review.content  }}"</span><br>
            <span>"Would you recommend this product? '{{ review.recommend }}'"</span>
            </li>
        </ul>
    </div>
</template>
