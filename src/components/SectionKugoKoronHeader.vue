<template>
  <div class="header-container bg-[url('../img/bg-01.png')] w-[1400px] h-[420px] bg-no-repeat mt-[30px] mb-[40px] mx-auto relative">
    <div class="container relative mx-auto max-w-[1220px] px-[10px] pt-[40px] gap-[35px] text-white">
        <button class="border-white border rounded-md px-[10px] py-[4px] text-[14px]">Новинка</button>
        <div class="flex flex-col">
            <h1 class="text-[35px] font-semibold uppercase mt-[35px] mb-[7px]">Электросамокаты Kugoo Kirin<br> от официального дилера</h1>
            <span class="text-[20px] font-normal">с бесплатной доставкой по РФ от 1 дня</span>
            <button class="bg-white text-black w-[177px] h-[55px] rounded-md mt-[25px]">Перейти в католог</button>
        </div>
        <div class="flex mt-[45px] w-[175px] items-center">
            <img src="../img/pagination.svg" alt="">
            <button class="ml-[10px]">1</button>
            <div class="relative w-full h-1 bg-gray-500/70 rounded-full overflow-hidden backdrop-blur-sm mx-[10px]">
                <div class="absolute left-0 top-0 h-full bg-white rounded-full transition-all duration-700" style="width: 60%;"></div>
            </div>
            <button class="mr-[10px]">5</button>
            <img src="../img/pagination.svg" alt="" class="rotate-180">
        </div>
        <div class="absolute w-[315px] h-[65px] top-[260px] left-[550px]">
          <div class="w-[207px] h-[45px] border rounded-md cursor-pointer backdrop-blur-sm bg-white/30 flex items-center py-[13px]">
            <img class="mx-[10px]" src="../img/strum.png" alt="">
            <span class="font-medium text-[14px]">Тест-драйв и обучение</span>
          </div>
          <button class="uppercase bg-white text-[#6F73EE] rounded-md w-[93px] h-[25px] text-[12px] z-10 absolute left-[97px] top-[38px] font-medium">бесплатно</button>
          <div class="flex">
            <span class="top-[15px] left-[198px] absolute  w-[16px] h-[16px] bg-[#6F73EE] block border-2 border-white rounded-full"></span>
            <span class="absolute left-[212px] top-[24px] w-[100px] h-[1px] border border-white border-dashed rotate-[3deg]"></span>
            <span class="top-[19px] left-[298px] absolute w-[16px] h-[16px] bg-[#6F73EE] block border-2 border-white rounded-full"></span>
          </div>
        </div>
    </div>
  </div>
<!-- . -->
  <div class="header-text">
    <div class="container"></div>
  </div>
</template>

<script setup>

</script>

<style>

</style>