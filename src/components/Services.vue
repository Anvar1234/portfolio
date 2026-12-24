<template>
  <section class="relative py-20 overflow-hidden" id="services">
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          My <span class="accent">Services</span>
        </h2>
        <p class="text-blue-200 text-lg">
          Comprehensive digital solutions tailored to your business needs
        </p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(service, index) in services"
          :key="service.id"
          data-aos="fade-up"
          :data-aos-delay="index * 100 + 200"
          class="group relative p-8 panel hover:-translate-y-2"
        >
          <div
            class="w-16 h-16 bg-linear-to-br from-blue-500/20 to-cyan-500/20 rounded-xl flex items-center justify-center border border-blue-400/30 mb-6 group-hover:scale-110 transition-transform"
          >
            <component :is="service.icon" class="w-8 h-8 text-blue-400" />
          </div>
          <h3
            class="text-xl font-bold text-white mb-3 group-hover:text-blue-400 transition-colors duration-300"
          >
            {{ service.name }}
          </h3>
          <p class="text-blue-100 leading-relaxed">{{ service.desc }}</p>
          <div
            class="absolute bottom-4 right-4 opacity-0 group-hover:opacity-100 transition-opacity"
          >
            <ArrowRightIcon class="w-6 h-6 text-cyan-400" />
          </div>
        </div>
      </div>
      <div class="text-center mt-16" data-aos="fade-up" data-aos-delay="800">
        <a href="#contact" class="secondary"
          >Get In Touch <ChatBubbleLeftRightIcon class="size-5"
        /></a>
      </div>
    </div>
  </section>
</template>
<script setup>
import {
  ArrowRightIcon,
  ChatBubbleLeftRightIcon,
  CodeBracketIcon,
  ComputerDesktopIcon,
  DevicePhoneMobileIcon,
  DocumentTextIcon,
  EnvelopeIcon,
  PaintBrushIcon,
} from "@heroicons/vue/24/outline";
import { shallowRef } from "vue";
const services = shallowRef(
  [
    { name: "Web Development", icon: CodeBracketIcon },
    { name: "Technical Writing", icon: DocumentTextIcon },
    { name: "Mobile Development", icon: DevicePhoneMobileIcon },
    { name: "Email Marketing", icon: EnvelopeIcon },
    { name: "UI/UX Design", icon: PaintBrushIcon },
    { name: "Web Design", icon: ComputerDesktopIcon },
  ].map((service, index) => ({
    ...service,
    id: index + 1,
    desc: "Lorem ipsum dolor sit amet consectetur adipisicing elit. Beatae officiis perferendis illo",
  })),
);
</script>
