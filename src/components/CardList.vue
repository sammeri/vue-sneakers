<script setup>
import ProductCard from './ProductCard.vue'

defineProps({
  items: Array,
  isFavorites: Boolean,
  // addToFavorite: Function,
})

const emit = defineEmits(['addToFavorite', 'addToCart'])
</script>

<template>
  <div class="grid grid-cols-4 gap-5" v-auto-animate>
    <ProductCard
      v-for="item in items"
      :key="item.id"
      :id="item.id"
      :title="item.title"
      :image-url="'/vue-sneakers' + item.imageUrl"
      :price="item.price"
      :is-added="item.isAdded"
      :is-favorite="item.isFavorite"
      :on-click-add="isFavorites ? null : () => emit('addToCart', item)"
      :on-click-favorite="isFavorites ? null : () => emit('addToFavorite', item)"
    />
  </div>
</template>

<style scoped></style>
