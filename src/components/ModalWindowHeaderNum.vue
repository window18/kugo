<template>
  <teleport to="#modal-header">
    <div
      class="absolute right-0 top-[60px] z-10 h-[256px] w-[247px] rounded-md bg-white shadow-xl"
      v-if="isNumOpen"
    >
      <div class="w-full border-b border-gray-200 py-[15px] pl-[20px]">
        <div class="flex flex-col gap-[2px]">
          <span class="font-regular text-[12px] text-gray-600"
            >Сервисный центр</span
          >
          <span>+ 7 (499) 350 76 92</span>
        </div>
      </div>
      <div class="w-full border-b border-gray-200 py-[15px] pl-[20px]">
        <div class="flex flex-col gap-[2px]">
          <span class="font-regular text-[12px] text-gray-600"
            >Оптовый отдел</span
          >
          <span>+7 (499) 281-64-52</span>
          <span class="font-regular text-[12px]">пн-сб 10:00 - 19:00</span>
        </div>
      </div>
      <div class="w-full py-[15px] pl-[20px]">
        <div class="flex flex-col gap-[2px]">
          <span class="font-regular text-[12px] text-gray-600"
            >Отдел рекламаций и претензий</span
          >
          <span>+7 (499) 350-76-92</span>
          <span class="font-regular text-[12px]">пн-сб 10:00 - 19:00</span>
        </div>
      </div>
    </div>
  </teleport>
</template>

<script setup></script>

<style></style>
