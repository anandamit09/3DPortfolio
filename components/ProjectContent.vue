<template>
  <div
    ref="rootDiv"
    class="flex flex-row absolute left-0 w-full top-0 h-full justify-center items-center duration-500 transition-all"
  >
    <div class="flex flex-col flex-1 h-4/5 items-start justify-start">
      <!-- image placeholder removed -->
    </div>
    <div
      class="flex flex-col w-[100%] xl:w-[60%] pt-[10vh] xl:pt-0 h-full xl:mt-0 xl:h-4/5 items-center font-serif bg-stone-700/70 backdrop-blur-md rounded-md pb-6"
    >
      <div
        class="w-full my-8 font-serif text-xl md:text-3xl text-stone-200/80 font-bold"
      >
        My Projects & Contributions
      </div>
      <div
        class="w-full h-fit grid grid-cols-1 md:grid-cols-2 gap-4 px-4 overflow-y-scroll"
      >
        <!-- It's A Date -->
        <div
          class="bg-stone-900/40 flex flex-col gap-2 items-start rounded-md pb-4 px-2 pt-2"
        >
          <div class="flex w-full justify-center mt-2">
            <NuxtImg
              src="/images/date.png"
              width="400"
              height="200"
              class="shadow-lg"
              format="webp"
              placeholder
            />
          </div>
          <div class="ml-8 my-2 text-stone-100/80 font-semibold">
            DanDaDan:It's A Date
          </div>
          <div class="ml-4 mr-1 text-stone-100 text-start text-md">
            A quirky, choice-driven dating adventure where every decision 
            shapes the outcome of your perfect (or hilariously awkward) date.
          </div>
          <div class="flex w-full h-full justify-end items-end">
            <a
              class="flex flex-row justify-end items-center gap-1 pr-4 py-2 underline underline-offset-4 text-sm font-sans hover:text-white/60"
              href="https://hentagonist.itch.io/dandadan"
              target="_blank"
              rel="noopener noreferrer"
            >
              PLAY NOW
              <Icon
                name="material-symbols:arrow-right-alt"
                class="duration-300 transition-all text-xl text-stone-200"
              />
            </a>
          </div>
        </div>

        <!-- Leave Management -->
        <div
          class="bg-stone-900/40 flex flex-col gap-2 items-start rounded-md pb-4 px-2 pt-2"
        >
          <div class="flex w-full justify-center mt-2">
            <NuxtImg
              src="/images/leave.png"
              width="400"
              height="200"
              class="shadow-lg"
              format="webp"
              placeholder
            />
          </div>
          <div class="ml-8 my-2 text-stone-100/80 font-semibold">
            Leave Management System
          </div>
          <div class="ml-4 mr-1 text-stone-100 text-start text-md">
            A full-stack Leave Management System enabling employees to check 
            leave balances in real-time through a secure REST API.
          </div>
          <div class="flex w-full h-full justify-end items-end">
            <a
              class="flex flex-row justify-end items-center gap-1 pr-4 py-2 underline underline-offset-4 text-sm font-sans hover:text-white/60"
              href="https://github.com/anandamit09/LeaveManagement"
              target="_blank"
              rel="noopener noreferrer"
            >
              Github
              <Icon
                name="material-symbols:arrow-right-alt"
                class="duration-300 transition-all text-xl text-stone-200"
              />
            </a>
          </div>
        </div>

        <!-- Chess Move -->
        <div
          class="bg-stone-900/40 flex flex-col gap-2 items-start rounded-md pb-4 px-2 pt-2"
        >
          <div class="flex w-full justify-center mt-2">
            <NuxtImg
              src="/images/chesspic.jpg"
              width="400"
              height="200"
              class="shadow-lg"
              format="webp"
              placeholder
            />
          </div>
          <div class="ml-8 my-2 text-stone-100/80 font-semibold">
            Chess Move Calculator
          </div>
          <div class="ml-4 mr-1 text-stone-100 text-start text-md">
            Developed a Chess Move Calculator in Unity using OOP principles, 
            implementing piece-specific movement logic through classes, 
            inheritance, and polymorphism.
          </div>
          <div class="flex w-full h-full justify-end items-end">
            <a
              class="flex flex-row justify-end items-center gap-1 pr-4 py-2 underline underline-offset-4 text-sm font-sans hover:text-white/60"
              href="https://github.com/anandamit09/ChessMoveCalculator"
              target="_blank"
              rel="noopener noreferrer"
            >
              Github
              <Icon
                name="material-symbols:arrow-right-alt"
                class="duration-300 transition-all text-xl text-stone-200"
              />
            </a>
          </div>
        </div>

        <!-- 3DPortfolio -->
        <div
          class="bg-stone-900/40 flex flex-col gap-2 items-start rounded-md pb-4 px-2 pt-2"
        >
          <div class="flex w-full justify-center mt-2">
            <NuxtImg
              src="/images/portfolio_1.png"
              width="400"
              height="200"
              class="shadow-lg"
              format="webp"
              placeholder
            />
          </div>
          <div class="ml-8 my-2 text-stone-100/80 font-semibold">
            Portfolio:3D website
          </div>
          <div class="ml-4 mr-1 text-stone-100 text-start text-md">
            A modern portfolio website built with Nuxt.js and Three.js, 
            featuring interactive 3D graphics, smooth server-side rendering, 
            and engaging animations to showcase projects and skills.
          </div>
          <div class="flex w-full h-full justify-end items-end">
            <a
              class="flex flex-row justify-end items-center gap-1 pr-4 py-2 underline underline-offset-4 text-sm font-sans hover:text-white/60"
              href="https://github.com/anandamit09/3DPortfolio"
              target="_blank"
              rel="noopener noreferrer"
            >
              Github
              <Icon
                name="material-symbols:arrow-right-alt"
                class="duration-300 transition-all text-xl text-stone-200"
              />
            </a>
          </div>
        </div>
      </div>
    </div>
    <div
      class="xl:flex flex-col hidden w-[5%] h-4/5 justify-center items-center"
    >
      <Icon
        name="hugeicons:vertical-scroll-point"
        class="duration-300 transition-all text-4xl text-stone-700/70 animate-pulse"
      />
    </div>
  </div>
</template>

<script lang="ts" setup>
const rootDiv = ref<HTMLElement | null>(null);

onMounted(() => {});
</script>

<style></style>