<script setup>
import { ref, computed } from 'vue'
import ProductDetails from './ProductDetails.vue'
import ReviewForm from './ReviewForm.vue'
import ReviewList from './ReviewList.vue'
import socksGreenImage from '@/assets/images/socks_green.jpeg'
import socksBlueImage from '@/assets/images/socks_blue.jpeg'

const props = defineProps({
  premium: {
    type: Boolean,
    required: true
  }
})

const emit = defineEmits(['add-to-cart', 'remove-from-cart'])

const reviews = ref([])
const product = ref('Socks')
const brand = ref('Vue Mastery')
const description = ref("very soft socks that'll have you feeling like ")
const url =  ref('https://www.youtube.com/watch?v=U2Fjfqm-7g8')
const onSale = ref(true)


const selectedVariant = ref(0)

const details = ref(['50% cotton', '30% wool', '20% polyester'])
const sizes = ref(['small', 'medium', 'large'])

const variants = ref([
  { id: 2234, color: 'green', image: socksGreenImage, quantity: 50 },
  { id: 2235, color: 'blue', image: socksBlueImage, quantity: 10 },
])


const title = computed(() => {
  return brand.value + ' ' + product.value
})

const image = computed(() => {
  return variants.value[selectedVariant.value].image
})

const inStock = computed(() => {
  return variants.value[selectedVariant.value].quantity > 0
})

const isOnSale = computed(() => {
    return brand.value + ' ' + product.value + ' are on sale!'
})

const shipping = computed(() => {
  if (props.premium) {
    return 'Free'
  }
  else {
    return 2.99
  }
})

const addToCart = () => {
  emit('add-to-cart', variants.value[selectedVariant.value].id)
}

const removeFromCart = () => {
  emit('remove-from-cart', variants.value[selectedVariant.value].id)
}

const updateVariant = (index) => {
  selectedVariant.value = index
}

const addReview = (review) => {
  reviews.value.push(review)
}
</script>

<template>
  <div class="product-display">
    <div class="product-container">
      <div class="product-image">
        <img v-bind:src="image" :class="[inStock ? '' : 'out-of-stock-img']">
      </div>
      <div class="product-info">
        <h1>{{ title }}</h1>
        <p v-if="inStock">In Stock</p>
        <p v-else>Out of Stock</p>
        <p v-if="onSale">{{ isOnSale }}</p>
        <p>Shipping: {{ shipping }}</p>
        <p>{{ description }} <a :href="url" target="_blank">this</a></p>
        <ProductDetails :details="details"></ProductDetails>
        <ul>
          <li v-for="size in sizes">{{ size }}</li>
        </ul>
        <div
          v-for="(variant, index) in variants"
          :key="variant.id"
          @mouseover="updateVariant(index)"
          class="color-circle"
          :style="{ backgroundColor: variant.color }"
        >
        </div>
        <button
          class="button"
          :class="{ disabledButton: !inStock }"
          :disabled="!inStock"
          v-on:click="addToCart"
        >
          Add to cart
        </button>
        <button
          class="button"
          v-on:click="removeFromCart"
        >
          Remove from cart
        </button>
      </div>
    </div>
    <ReviewList v-if="reviews.length > 0" :reviews="reviews"></ReviewList>
    <ReviewForm @review-submitted="addReview"></ReviewForm>
  </div>
</template>
