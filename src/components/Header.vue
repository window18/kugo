<template>
  <header class="border-b">
    <div class="container relative mx-auto max-w-[1220px] px-[10px] py-[12px]">
      <div class="flex items-center justify-between py-[11px]">
        <nav class="flex h-[18px] items-center gap-[30px]">
          <span>Сервис</span>
          <span>Сотрудничество</span>
          <span>Заказать звонок</span>
          <div class="flex items-center gap-[10px]">
            <img class="w-[15px]" src="../img/icon-viber.svg" alt="" />
            <img class="w-[15px]" src="../img/icon-whatsapp.svg" alt="" />
            <img class="w-[15px]" src="../img/icon-telegram.svg" alt="" />
          </div>
        </nav>
        <div class="flex h-[18px] items-center gap-[10px]">
          <span>+7 (800) 505-54-61</span>
          <img
            src="../img/plus.svg"
            alt=""
            class="cursor-pointer"
            @click="isNumOpen = !isNumOpen"
          />
        </div>
      </div>
      <div v-if="isNumOpen" class="fixed inset-0 z-10" @click="isNumOpen = false">
        <div
          class="fixed right-[10px] top-[60px] h-[256px] w-[247px] rounded-md bg-white shadow-xl"
          @click.stop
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
      </div>
    </div>
  </header>
  <header class="my-[30px]">
    <div
      class="container relative mx-auto flex max-w-[1220px] items-center justify-between px-[10px] py-[12px]"
    >
      <span class="text-[30px] font-bold uppercase">kugoo</span>
      <button
        class="relative h-[40px] w-[115px] rounded-md bg-[#6F73EE] font-bold text-white"
      >
        <div class="absolute left-[15px] top-[10px]">
          <span
            class="block h-[2px] w-4 rounded bg-white transition-all duration-300 group-hover:w-7"
          ></span>
          <span
            class="mt-1.5 block h-[2px] w-4 rounded bg-white transition-all duration-300 group-hover:w-7"
          ></span>
          <span
            class="float-right mt-1.5 block h-[2px] w-2 rounded bg-white transition-all duration-300 group-hover:w-5"
          ></span>
        </div>

        <span class="absolute bottom-[10px] right-[15px]" @click="isOpenCategory = !isOpenCategory">Каталог</span>
      </button> 
      <div v-if="isOpenCategory" class="fixed inset-0 z-10" @click="isOpenCategory = false">
        <div class="shadow-2xl w-[652px] h-[242px] fixed top-[120px] bg-white left-[130px]" @click.stop>
          <span>Lorem ipsum dolor sit amet consectetur adipisicing elit. Maxime, molestias!</span>
        </div>
      </div>  
      <div
        class="search-bar relative flex h-[40px] w-[760px] items-center rounded border-2 border-[#6F73EE]"
      >
        <select
          class="ml-[4px] h-[32px] w-[75px] appearance-none rounded-md bg-[#F4F7FB] text-center outline-none"
        >
          <option>Везде</option>
          <option>В магазине</option>
          <option>На сайте</option>
        </select>
        <span class="pointer-events-none absolute left-[68px] top-[17px]">
          <img src="../img/0202.svg" alt="" />
        </span>

        <input
          type="text"
          placeholder="Искать самокат KUGO"
          class="ml-[5px] h-full max-w-[480px] outline-none"
        />

        <button
          class="absolute right-0 flex h-full w-[40px] justify-center bg-[#6F73EE]"
        >
          <img class="w-[16px]" src="../img/Search.svg" alt="" />
        </button>
      </div>
      <div class="flex h-[20px] w-[175px] items-center gap-[25px]">
        <img class="w-[20px]" src="../img/01.svg" alt="" />
        <img class="w-[20px]" src="../img/02.svg" alt="" />
        <img class="w-[20px]" src="../img/03.svg" alt="" />
        <span class="open-modal cursor-pointer" @click="isOpen = !isOpen"
          >Корзина</span
        >
      </div>
      <div v-if="isOpen" class="fixed inset-0 z-10" @click="isOpen = false">
        <div
          class="fixed right-[55px] top-[120px] h-[335px] w-[305px] rounded-xl bg-white shadow"
          @click.stop
        >
          <div class="flex h-[55px] w-full items-center bg-[#F4F7FB]">
            <div class="flex w-full justify-between px-[20px]">
              <span>В вашей корзине</span>
              <span class="text-[#5D6C7B]">0 товара</span>
            </div>
          </div>
          <div
            class="absolute bottom-0 flex h-[76px] w-full items-center justify-between px-[20px]"
          >
            <div class="flex flex-col">
              <span class="text-[#5D6C7B]">Сумма: </span>
              <span class="text-[18px] font-medium">59 800 ₽</span>
            </div>
            <button
              class="h-[37px] w-[150px] rounded-md bg-[#6F73EE] text-white"
            >
              Оформить заказ
            </button>
          </div>
        </div>
      </div>
    </div>
  </header>
  <header class="bg-[#F4F7FB]">
    <div class="container mx-auto max-w-[1220px] px-[10px] py-[10px]">
      <div class="flex items-center gap-[50px]">
        <span>О магазине</span>
        <div class="flex items-center gap-[10px]">
          <span>Доставка и оплата</span>
          <span class="rounded-2xl bg-[#6F73EE] px-[10px] py-[3px] text-white"
            >Доступна рассрочка</span
          >
        </div>
        <span>Тест-драйв</span>
        <span>Блог</span>
        <span>Контакты</span>
        <div class="flex items-center gap-[10px]">
          <span>Акции</span>
          <span class="rounded-2xl bg-[#6F73EE] px-[10px] py-[3px] text-white"
            >%</span
          >
        </div>
      </div>
    </div>
  </header>
</template>
<script setup>
import { ref } from "vue";

const isNumOpen = ref(false);
const isOpen = ref(false);
const isOpenCategory = ref(false)
</script>
