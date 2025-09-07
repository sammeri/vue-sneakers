<script setup>
const emit = defineEmits(['openDrawer'])
defineProps({
  totalPrice: Number,
})
</script>

<template>
  <header class="flex justify-between border-b border-slate-100 px-8 py-8">
    <RouterLink to="/">
      <div class="flex items-center gap-4">
        <img src="/logo.png" alt="Logo" class="w-10" />
        <div>
          <h2 class="text-xl font-bold uppercase">Vue Sneakers</h2>
          <p class="text-slate-500">Магазин кроссовок 👟</p>
        </div>
      </div></RouterLink
    >

    <ul class="flex items-center gap-6">
      <li
        @click="emit('openDrawer')"
        class="flex items-center gap-3 text-gray-500 cursor-pointer hover:text-black"
      >
        <img src="/cart.svg" alt="cart" />
        <b>{{ totalPrice }}</b>
      </li>
      <RouterLink to="/favorites">
        <li class="flex items-center gap-3 text-gray-500 cursor-pointer hover:text-black">
          <img src="/heart.svg" alt="cart" />
          <b>Закладки</b>
        </li>
      </RouterLink>

      <!-- <li class="flex items-center gap-3 text-gray-500 cursor-pointer hover:text-black">
        <img src="/profile.svg" alt="cart" />
        <b>Профиль</b>
      </li> -->
    </ul>
  </header>
</template>

<script setup></script>

<style lang="scss" scoped></style>
