<template>
  <section
    class="relative w-full overflow-hidden min-h-screen flex items-center"
  >
    <div
      class="w-full px-5 sm:px-8 md:px-12 lg:px-8 max-w-5xl lg:max-w-7xl mx-auto relative z-10"
    >
      <div class="grid lg:grid-cols-2 gap-10 xl:gap-14 items-center">
        <div class="flex flex-col md:mt-0 mt-20 justify-center">
          <div
            class="text-white text-center lg:text-left"
            data-aos="fade-right"
          >
            <h1
              class="text-white font-bold text-4xl md:text-5xl lg:text-6xl leading-tight"
            >
              Hi, I'm <span class="accent">Mary</span> 👋
            </h1>
            <p
              class="text-blue-200 font-medium text-lg md:text-xl mt-4"
              data-aos="fade-right"
              data-aos-delay="100"
            >
              Full-Stack Developer &amp; UI/UX Enthusiast
            </p>
          </div>
          <p
            class="text-gray-300 pt-6 text-center lg:text-left mx-auto max-w-xl text-lg leading-relaxed"
            data-aos="fade-right"
            data-aos-delay="200"
          >
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Facilis
            illo ducimus adipisci! Voluptatum odit aspernatur ab sint dolorem
            ipsa officia nam
          </p>
          <div
            class="flex items-center gap-4 pt-8 flex-col sm:flex-row sm:w-max sm:mx-auto lg:mx-0"
            data-aos="fade-up"
            data-aos-delay="300"
          >
            <a
              href="#contact"
              class="primary md:px-10 relative group w-full sm:w-max from-blue-600 to-cyan-600 hover:from-blue-500 hover:to-cyan-500"
              >Contact Me
              <ArrowRightIcon
                class="w-5 h-5 group-hover:translate-x-1 transition-transform"
            /></a>
            <button
              class="secondary md:px-10 group w-full sm:w-max"
              @click="printCV"
            >
              <ArrowDownTrayIcon
                class="w-5 h-5 group-hover:translate-y-1 transition-transform"
              />Download CV
            </button>
          </div>
          <div
            class="flex items-center justify-center lg:justify-start gap-8 pt-12"
            data-aos="fade-up"
            data-aos-delay="400"
          >
            <div v-for="(value, key) in stats" :key="key" class="text-center">
              <div
                class="text-2xl font-bold"
                :class="key === 'Years' ? 'text-cyan-400' : 'text-blue-400'"
              >
                {{ value }}
              </div>
              <div class="text-blue-200 text-sm">{{ key }}</div>
            </div>
          </div>
        </div>
        <div class="lg:h-full flex justify-center lg:justify-end">
          <div class="relative w-full max-w-md lg:max-w-lg">
            <div
              class="overflow-hidden rounded-[50%_40%_30%_45%/60%_30%_65%_30%] shadow-2xl bg-linear-to-r from-blue-600 to-cyan-600"
              data-aos="zoom-in"
              data-aos-delay="500"
            >
              <img
                src="/hero.png"
                alt="Mary"
                class="w-full aspect-square object-cover"
              />
            </div>
            <div
              class="absolute -top-2 -right-2 w-10 h-10 bg-blue-400/60 rounded-full blur-md animate-pulse"
            ></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import { ArrowDownTrayIcon, ArrowRightIcon } from "@heroicons/vue/16/solid";
const stats = { Projects: "50+", Years: "3+", Clients: "40+" };
function printCV() {
  window.print();
}
</script>
