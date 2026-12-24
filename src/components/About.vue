<template>
  <section
    class="relative py-20 overflow-hidden min-h-screen flex items-center"
    id="about"
  >
    <div
      class="w-full px-5 sm:px-8 md:px-12 lg:px-8 max-w-5xl lg:max-w-7xl mx-auto relative z-10"
    >
      <div class="grid lg:grid-cols-2 gap-10 xl:gap-14 items-center">
        <div class="lg:h-full flex justify-center lg:justify-start">
          <div
            class="relative max-w-md grid grid-cols-2 gap-4 p-6 border border-blue-400/40 rounded-3xl backdrop-blur-sm"
          >
            <div
              v-for="image in aboutImage"
              :key="image.id"
              :data-aos="image.animation"
              :data-aos-delay="image.delay"
              class="relative p-2 rounded-2xl group"
              :class="image.gradient"
            >
              <div class="overflow-hidden rounded-xl">
                <img
                  :src="image.src"
                  :alt="image.alt"
                  class="w-full aspect-[9/10] object-cover group-hover:scale-110 transition-transform duration-500"
                />
              </div>
              <div
                class="absolute -top-2 -right-2 text-white text-xs px-2 py-1 rounded-full font-semibold"
                :class="image.badgeColor"
              >
                {{ image.badge }}
              </div>
            </div>
            <div
              class="absolute -bottom-4 left-1/2 transform -translate-x-1/2 z-20 bg-linear-to-r from-blue-500 to-cyan-500 px-8 py-3 rounded-xl text-center font-bold shadow-xl"
            >
              3+ Years Experience
            </div>
          </div>
        </div>
        <div class="text-center lg:text-left">
          <h2 class="text-5xl lg:text-6xl font-bold" data-aos="fade-left">
            About <span class="accent">Me</span>
          </h2>
          <p
            class="text-blue-200 font-medium text-lg md:text-xl mt-4"
            data-aos="fade-left"
            data-aos-delay="100"
          >
            Full-Stack Developer &amp; UI/UX Designer
          </p>
          <p
            class="text-gray-300 pt-6 text-lg leading-relaxed"
            data-aos="fade-left"
            data-aos-delay="200"
          >
            Lorem ipsum dolor sit amet consectetur, adipisicing elit.
            Exercitationem aperiam quibusdam saepe ad voluptatem debitis quos
            eligendi corrupti quam illum voluptate, quia, odit porro, tenetur
            repellat earum nihil nesciunt
          </p>
          <div
            class="grid grid-cols-1 sm:grid-cols-2 gap-6 pt-8 text-left"
            data-aos="fade-left"
            data-aos-delay="300"
          >
            <div v-for="skill in skills" :key="skill.title">
              <div class="flex items-center gap-3 mb-3">
                <component
                  :is="skill.icon"
                  class="w-6 h-6"
                  :class="skill.iconColor"
                />
                <h3 class="text-lg font-bold text-white">{{ skill.title }}</h3>
              </div>
              <p class="text-blue-100 text-sm">{{ skill.desc }}</p>
            </div>
          </div>
          <div
            class="flex gap-4 pt-8 flex-col sm:flex-row"
            data-aos="fade-up"
            data-aos-delay="400"
          >
            <a
              v-for="button in ctaButtons"
              :key="button.id"
              :href="button.href"
              class="group"
              :class="button.classes"
              ><component
                :is="button.icon"
                class="w-5 h-5"
                :class="button.iconclass"
              />{{ button.text }}</a
            >
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import {
  ArrowRightIcon,
  ChatBubbleLeftRightIcon,
  CodeBracketSquareIcon,
  ServerIcon,
  CubeIcon,
  WrenchScrewdriverIcon,
} from "@heroicons/vue/24/outline";
const aboutImage = ["Professional", "Creative", "Developer", "Designer"].map(
  (badge, i) => ({
    id: i + 1,
    src: "/about" + (i + 1) + ".png",
    alt: "Mary - " + badge + " Photo",
    badge,
    gradient:
      i % 2
        ? "bg-linear-to-r from-cyan-500 to-blue-600"
        : "bg-linear-to-r from-blue-600 to-cyan-600",
    badgeColor: i % 2 ? "bg-cyan-500" : "bg-blue-500",
    animation: "zoom-in",
    delay: 200 + i * 100,
  }),
);
const skills = [
  {
    icon: CodeBracketSquareIcon,
    iconColor: "text-blue-400",
    title: "Frontend",
    desc: "Vue js, React, Javascript, Typescript, Tailwind CSS",
  },
  {
    icon: ServerIcon,
    iconColor: "text-cyan-400",
    title: "Backend",
    desc: "Node js, Express, MongoDB, SQL, REST APIs",
  },
  {
    icon: CubeIcon,
    iconColor: "text-cyan-400",
    title: "Design",
    desc: "UI/UX Design, Figma, Responsive Design, Prototyping",
  },
  {
    icon: WrenchScrewdriverIcon,
    iconColor: "text-blue-400",
    title: "Tools",
    desc: "Git, Docker, AWS, VSCode, Webpack",
  },
];
const ctaButtons = [
  {
    id: 1,
    text: "View Portfolio",
    href: "#projects",
    icon: ArrowRightIcon,
    iconclass: "ml-2 group-hover:translate-x-1 transition-transform",
    classes: "primary from-blue-600 to-cyan-600",
  },
  {
    id: 2,
    text: "Contact Me",
    href: "#contact",
    icon: ChatBubbleLeftRightIcon,
    iconclass: "mr-2",
    classes: "secondary",
  },
];
</script>
