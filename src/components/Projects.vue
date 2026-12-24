<template>
  <section class="relative py-20 overflow-hidden" id="projects">
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          My <span class="accent">Projects</span>
        </h2>
        <p class="text-blue-200 text-lg">
          A collection of my recent work and creative solutions
        </p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(project, index) in projects"
          :key="project.id"
          class="panel group overflow-hidden hover:-translate-y-2"
          :class="project.bordColor"
          data-aos="fade-up"
          :data-aos-delay="index * 100"
        >
          <div class="relative h-48 overflow-hidden">
            <img
              :src="project.image"
              :alt="project.title"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
            />
            <div
              class="absolute inset-0 bg-linear-to-t from-gray-900/60 to-transparent"
            ></div>
            <span
              class="absolute top-4 right-4 rounded-full text-xs px-3 py-1 font-semibold"
              :class="project.badgColor"
              >{{ project.category }}</span
            >
          </div>
          <div class="p-6">
            <h3 class="font-bold text-xl group-hover:text-blue-400 mb-3">
              {{ project.title }}
            </h3>
            <p class="text-blue-100 text-sm leading-relaxed mb-4">
              {{ project.desc }}
            </p>
            <div class="flex gap-2 flex-wrap mb-4">
              <span
                v-for="tech in project.technolg"
                :key="tech.name"
                class="px-2 py-1 text-xs border rounded"
                :class="tech.class"
                >{{ tech.name }}</span
              >
            </div>
            <div class="flex gap-4">
              <a
                v-for="link in project.links"
                :key="link.name"
                :href="link.url"
                class="flex items-center gap-2 text-sm"
                :class="link.class"
                ><component :is="link.icon" class="size-4" />{{ link.name }}</a
              >
            </div>
          </div>
        </div>
      </div>
      <div class="text-center mt-16" data-aos="fade-up">
        <div class="inline-flex flex-col sm:flex-row gap-4 items-center">
          <a href="#projects" class="primary"
            >View All Projects <ArrowRightIcon class="size-5"
          /></a>
          <a href="#contact" class="secondary"
            ><ChatBubbleLeftRightIcon class="size-5" /> Discuss Project</a
          >
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import {
  ClockIcon,
  CodeBracketIcon,
  EyeIcon,
  ArrowRightIcon,
  ChatBubbleLeftRightIcon,
} from "@heroicons/vue/24/outline";
import { shallowRef } from "vue";
const projects = shallowRef(
  [
    ["E-Commerce Platform", "Full-Stack", ["Vue.js", "Node.js", "MongoDB"]],
    ["Portfolio App", "Portfolio", ["React Native", "Firebase", "Redux"]],
    ["Social Media Platform", "Social", ["Vue.js", "D3.js", "Express"]],
    ["restaurant website", "restaurant", ["React", "Socket.io", "PostgreSQL"]],
    ["Portfolio website", "Portfolio", ["Vue.js", "Tailwind CSS", "AOS"]],
    ["Dashboard", "Dashboard", ["Dashboard"]],
  ].map(([title, category, stack], i) => ({
    id: i + 1,
    title,
    category,
    image: "/project" + (i + 1) + ".png",
    desc: "Lorem ipsum dolor sit amet consectetur adipisicing elit. Dicta rem consequatur officia incidunt provident atque",
    bordColor: i % 2 ? "border-cyan-500/20" : "border-blue-500/20",
    badgColor: i % 2 ? "bg-cyan-500" : "bg-blue-500",
    technolg: stack.map((name, j) => ({
      name,
      class:
        i === 5
          ? "bg-gray-500/20 border-gray-400/30 text-gray-200"
          : (j + i) % 2
            ? "bg-cyan-500/20 border-cyan-400/30 text-cyan-200"
            : "bg-blue-500/20 border-blue-400/30 text-blue-200",
    })),
    links:
      i === 5
        ? [
            {
              name: "In Progress",
              url: "#",
              icon: ClockIcon,
              class: "text-gray-400",
            },
          ]
        : [
            {
              name: "Live Demo",
              url: "#",
              icon: EyeIcon,
              class: "text-blue-400",
            },
            {
              name: "Code",
              url: "#",
              icon: CodeBracketIcon,
              class: "text-cyan-400",
            },
          ],
  })),
);
</script>
