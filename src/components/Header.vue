<template>
  <header class="border-b">
    <div class="container mx-auto max-w-[1220px] px-[10px] py-[12px]">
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
          <img src="../img/plus.svg" alt="" />
        </div>
      </div>
    </div>
  </header>
  <header class="my-[30px]">
    <div
      class="container mx-auto flex max-w-[1220px] items-center justify-between px-[10px] py-[12px]"
    >
      <span class="text-[30px] font-bold uppercase">kugoo</span>
      <button
        class="h-[40px] w-[115px] rounded-md bg-[#6F73EE] font-bold text-white"
      >
        Каталог
      </button>
      <div
        class="search-bar relative flex h-[40px] w-[760px] items-center rounded border-2 border-[#6F73EE]"
      >
        <select
          class="ml-[4px] h-[32px] w-[75px] appearance-none rounded-md bg-[#F4F7FB] text-center"
        >
          <option>Везде</option>
          <option>В магазине</option>
          <option>На сайте</option>
        </select>

        <input
          type="text"
          placeholder="Искать самокат KUGO"
          class="ml-[5px] h-full w-[480px] outline-none"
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
        <span class="text-[14px]">Корзина</span>
      </div>
    </div>
  </header>
  <header class="bg-[#F4F7FB]">
    <div class="container mx-auto max-w-[1220px] px-[10px] py-[10px]">
      <div class="flex gap-[50px] items-center">
        <span>О магазине</span>
        <div class="flex gap-[10px] items-center">
          <span>Доставка и оплата</span>
          <span class="bg-[#6F73EE] py-[3px] px-[10px] text-white rounded-2xl">Доступна рассрочка</span>
        </div>
        <span>Тест-драйв</span>
        <span>Блог</span>
        <span>Контакты</span>
        <div class="flex gap-[10px] items-center">
          <span>Акции</span>
          <span class="bg-[#6F73EE] py-[3px] px-[10px] text-white rounded-2xl">%</span>
        </div>
      </div>
    </div>
  </header>
</template>
