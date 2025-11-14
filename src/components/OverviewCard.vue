<template>
  <div class="bg-[#f5f8fc] p-6 rounded-xl border shadow-sm">
    <div class="text-3xl mb-3">
      <slot name="icon"></slot>
    </div>
    <h3 class="font-semibold text-lg text-gray-900 mb-2">
      <slot name="title"></slot>
    </h3>
    <p class="text-gray-600 text-sm">
      <slot name="text"></slot>
    </p>
  </div>
</template>
