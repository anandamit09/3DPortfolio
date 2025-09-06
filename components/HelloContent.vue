<template>
  <div
    class="flex flex-col absolute left-0 h-[100vh] top-0 justify-center items-start"
  >
    <div
      class="flex flex-col w-full h-full items-start justify-center md:ml-10 lg:ml-20 font-serif"
    >
      <div
        class="text-3xl md:text-6xl lg:text-8xl font-bold mb-4 text-stone-700/70 ml-6 md:ml-0"
      >
        Welcome,
      </div>
      <div class="hidden md:block md:ml-2 lg:ml-8 text-stone-700/70">
        Hello, I am Amit, a computer engineering student
      </div>
      <div class="hidden md:block md:ml-2 lg:ml-8 text-stone-700/70">
        passionate about front-end development and game design.
      </div>
      <div
        class="flex md:hidden text-stone-700/70 text-start text-sm ml-4 w-[70vw]"
      >
        Hi I'm Amit, You can explore my portfolio by clicking the menu above
      </div>
      <div class="ml-8 mt-2 flex flex-row justify-center items-center gap-1">
        <span class="ml-1">
          <a 
          href="https://github.com/anandamit09"
          target="_blank"
          rel="noopener noreferrer"
          >
            <Icon
              name="uil:github"
              class="text-yellow-700/50 hover:text-gray-500 duration-300 transition-all text-3xl"
            />
          </a>
        </span>
        <span class="ml-1">
          <a
            href="https://www.linkedin.com/in/amit-anand-4961bb31b/"
            target="_blank"
            rel="noopener noreferrer"
          >
            <Icon
              name="simple-icons:linkedin"
              class="text-yellow-700/50 hover:text-gray-500 duration-300 transition-all text-2xl"
            />
          </a>
        </span>
        <span class="ml-1">
          <a 
          href="https://hentagonist.itch.io/"
          target="_blank"
          rel="noopener noreferrer"
          >
            <Icon
              name="simple-icons:facebook"
              class="text-yellow-700/50 hover:text-gray-500 duration-300 transition-all text-2xl"
            />
          </a>
        </span>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup></script>

<style></style>
