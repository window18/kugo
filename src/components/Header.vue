<template>
  <header class="border-b">
    <div class="container relative mx-auto max-w-[1220px] px-[10px] py-[12px]">
      <div class="flex items-center justify-between py-[11px]">
        <nav class="flex h-[18px] items-center gap-[30px]">
          <span
            class="cursor-pointer text-[#5D6C7B] transition-all hover:text-black"
            >Сервис</span
          >
          <span
            class="cursor-pointer text-[#5D6C7B] transition-all hover:text-black"
            >Сотрудничество</span
          >
          <span
            class="cursor-pointer text-[#5D6C7B] transition-all hover:text-black"
            >Заказать звонок</span
          >
          <div class="flex items-center gap-[10px]">
            <div
              class="h-[15px] w-[15px] cursor-pointer bg-[url(../img/icon-viber.svg)] bg-no-repeat transition-all hover:bg-[url(../img/viber.png)]"
            ></div>
            <div
              class="h-[15px] w-[15px] cursor-pointer bg-[url(../img/icon-whatsapp.svg)] bg-no-repeat transition-all hover:bg-[url(../img/003-whatsapp.png)]"
            ></div>
            <div
              class="h-[15px] w-[15px] cursor-pointer bg-[url(../img/icon-telegram.svg)] bg-no-repeat transition-all hover:bg-[url(../img/003-telegram.png)]"
            ></div>
          </div>
        </nav>
        <div class="flex h-[18px] items-center gap-[10px]">
          <span class="cursor-pointer" @click="isNumOpen = !isNumOpen"
            >+7 (800) 505-54-61</span
          >
          <transition name="fade" mode="out-in">
            <img
              :key="isNumOpen"
              v-if="isNumOpen"
              src="../img/plus-active.svg"
              alt=""
              class="w-[20px] cursor-pointer"
              @click="isNumOpen = !isNumOpen"
            />
            <img
              v-else
              src="../img/plus.svg"
              alt=""
              class="w-[20px] cursor-pointer"
              @click="isNumOpen = !isNumOpen"
            />
          </transition>
        </div>
      </div>
      <div
        v-if="isNumOpen"
        class="fixed inset-0 z-10"
        @click="isNumOpen = false"
      >
        <div
          class="absolute right-[340px] top-[60px] h-[256px] w-[247px] rounded-md bg-white shadow-xl"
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
        class="relative h-[40px] w-[115px] rounded-md font-bold text-white transition-all hover:bg-[#8185F9]"
        @click="isOpenCategory = !isOpenCategory"
        :class="isOpenCategory ? 'bg-[#8185F9]' : 'bg-[#6F73EE]'"
      >
        <div class="absolute left-[15px] top-[10px]">
          <span
            class="block h-[2px] w-4 rounded bg-white transition-all duration-300 group-hover:w-7"
          ></span>
          <span
            class="mt-1.5 block h-[2px] w-4 rounded bg-white transition-all duration-300 group-hover:w-7"
          ></span>
          <transition name="fade" mode="out-in">
            <span
              class="float-right mt-1.5 block h-[2px] w-4 rounded bg-white transition-all duration-300 group-hover:w-5"
              v-if="isOpenCategory"
            ></span>
            <span
              class="float-right mt-1.5 block h-[2px] w-2 rounded bg-white transition-all duration-300 group-hover:w-5"
              v-else
            ></span>
          </transition>
        </div>

        <span class="absolute bottom-[10px] right-[15px]">Каталог</span>
      </button>
      <div
        v-if="isOpenCategory"
        class="fixed inset-0 z-10"
        @click="isOpenCategory = false"
      >
        <div
          class="absolute left-[490px] top-[160px] flex h-[242px] w-[652px] items-center rounded-md bg-white px-[10px] shadow-2xl"
          @click.stop
        >
          <div
            class="flex h-[223px] w-[235px] items-center justify-center rounded-xl bg-[#F4F7FB]"
          >
            <div class="flex h-[180px] w-[177px] flex-col gap-[15px]">
              <span class="text-[16px] font-medium">Электросамокаты</span>
              <span class="text-[16px] font-medium">Электроскутеры</span>
              <span class="text-[16px] font-medium">Электровелосипеды</span>
              <span class="text-[16px] font-medium">Робот-пылесосы</span>
              <span class="text-[16px] font-medium">Весы</span>
            </div>
          </div>
          <div class="flex">
            <div
              class="ml-[45px] mr-[70px] flex h-[180px] w-[100px] flex-col gap-[10px]"
            >
              <span class="mb-[5px] text-[16px] font-medium">Особенности</span>
              <span class="text-[14px] text-gray-600">Внедорожный</span>
              <span class="text-[14px] text-gray-600">Городской</span>
              <span class="text-[14px] text-gray-600">Зимний</span>
              <span class="text-[14px] text-gray-600">С сиденьем</span>
              <span class="text-[14px] text-gray-600">Без сиденья</span>
            </div>
            <div class="flex h-[118px] w-[150px] flex-col gap-[10px]">
              <span class="mb-[5px] text-[16px] font-medium">Для кого</span>
              <span class="text-[14px] text-gray-600"
                >Для детей и подростков</span
              >
              <span class="text-[14px] text-gray-600">Для взрослых</span>
              <span class="text-[14px] text-gray-600">Для пенсионеров</span>
            </div>
          </div>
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
      <div class="flex h-[20px] w-[190px] items-center gap-[25px]">
        <div class="cursor-pointer w-[40px] h-[30px] hover:bg-[#F4F7FB] flex items-center justify-center rounded-full transition-all">
          <img class="w-[20px]" src="../img/01.svg" alt="" />
        </div>
        <div class="cursor-pointer w-[40px] h-[30px] hover:bg-[#F4F7FB] flex items-center justify-center rounded-full transition-all">
          <img class="w-[20px]" src="../img/02.svg" alt="" />
        </div>
        <div
          class="flex h-[40px] w-[100px] cursor-pointer items-center justify-center gap-[8px] rounded-full hover:bg-[#F4F7FB]"
          :class="isOpen ? 'bg-[#F4F7FB]' : 'bg-transparent'"
          @click="isOpen = !isOpen"
        >
          <img class="w-[15px]" src="../img/03.svg" alt="" />
          <span class="cursor-pointer text-[12px]">Корзина</span>
        </div>
      </div>
      <div v-if="isOpen" class="fixed inset-0 z-10" @click="isOpen = false">
        <div
          class="absolute right-[340px] top-[160px] h-[335px] w-[305px] rounded-xl bg-white shadow"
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
        <span class="cursor-pointer transition-all hover:text-[#6F73EE]"
          >О магазине</span
        >
        <div class="flex items-center gap-[10px]">
          <span class="cursor-pointer transition-all hover:text-[#6F73EE]"
            >Доставка и оплата</span
          >
          <span class="rounded-2xl bg-[#6F73EE] px-[10px] py-[3px] text-white"
            >Доступна рассрочка</span
          >
        </div>
        <span class="cursor-pointer transition-all hover:text-[#6F73EE]"
          >Тест-драйв</span
        >
        <span class="cursor-pointer transition-all hover:text-[#6F73EE]"
          >Блог</span
        >
        <span class="cursor-pointer transition-all hover:text-[#6F73EE]"
          >Контакты</span
        >
        <div class="flex items-center gap-[10px]">
          <span class="cursor-pointer transition-all hover:text-[#6F73EE]"
            >Акции</span
          >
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
const isOpenCategory = ref(false);
</script>
<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition:
    0.4s ease,
    transform 0.4s ease;
}
.fade-enter-from,
.fade-leave-to {
  transform: scale(0.9);
}
</style>
