<script setup>
import { ref } from 'vue'
import ProductDisplay from '@/components/ProductDisplay.vue'

const cart = ref([])
const premium = ref(true)

const updateCart = (id) => {
  cart.value.push(id)
}

const removeCart = (id) => {
  for (let item in cart.value) {
    if (cart.value[item] === id) {
      console.log(cart.value[item])
      cart.value.splice(item, 1)
    }
  }
}
</script>

<template>
  <div class="nav-bar"></div>
  <div class="cart">Cart({{ cart }})</div>
  <ProductDisplay :premium="premium" @add-to-cart="updateCart" @remove-from-cart="removeCart"></ProductDisplay>
</template>
