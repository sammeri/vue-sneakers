<script setup>
defineProps({
  id: Number,
  imageUrl: String,
  title: String,
  price: Number,
})

const emit = defineEmits(['onClickRemove'])
</script>

<template>
  <div class="flex items-center border border-slate-200 p-4 rounded-xl gap-4">
    <img class="w-16 h-16" :src="'/vue-sneakers' + imageUrl" alt="Card Image" />
    <div class="flex flex-col justify-between w-full">
      <div class="flex justify-between gap-2">
        <p class="flex items-center text-sm/4">{{ title }}</p>
        <img
          class="opacity-40 hover:opacity-100 cursor-pointer transition"
          src="/close.svg"
          alt="Close"
          @click="emit('onClickRemove')"
        />
      </div>

      <div class="flex justify-between w-full mt-2">
        <b class="flex-1">{{ price }}</b>
      </div>
    </div>
  </div>
</template>
