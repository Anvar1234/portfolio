<template>
  <footer class="relative bg-gray-900/80 border-t border-blue-500/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-12">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
        <div class="md:col-span-2">
          <h3 class="accent font-bold text-2xl mb-4">Mary.dev</h3>
          <p class="max-w-md text-blue-200 text-sm leading-relaxed mb-6">
            Full-Stack Developer &amp; UI/UX Designer creating digital
            experiences that combine innovation with elegant design.
          </p>
          <div class="flex gap-4">
            <a
              v-for="(icon, i) in [EnvelopeIcon, PhoneIcon, MapPinIcon]"
              :key="i"
              href="#contact"
              aria-label="Contact"
              class="p-3 rounded-lg bg-blue-500/20 text-blue-400 hover:bg-blue-500/30 transition-all"
              ><component :is="icon" class="size-5"
            /></a>
          </div>
        </div>
        <div>
          <h3 class="text-white font-bold mb-4">Quick Links</h3>
          <ul class="space-y-3">
            <li v-for="link in links" :key="link">
              <a
                :href="'#' + link.toLowerCase()"
                class="text-blue-200 hover:text-blue-400 text-sm"
                >{{ link }}</a
              >
            </li>
          </ul>
        </div>
        <div>
          <h3 class="text-white font-bold mb-4">Services</h3>
          <ul class="space-y-3">
            <li v-for="service in services" :key="service">
              <a
                href="#services"
                class="text-blue-200 hover:text-blue-400 text-sm"
                >{{ service }}</a
              >
            </li>
          </ul>
        </div>
      </div>
      <div
        class="border-t border-blue-500/20 mt-8 pt-8 flex flex-col md:flex-row justify-between items-center text-blue-300 text-sm"
      >
        <p>© 2026 Mary. All rights reserved</p>
        <div class="flex gap-6 mt-4 md:mt-0">
          <a href="#">Privacy Policy</a><a href="#">Terms of Service</a>
        </div>
      </div>
    </div>
  </footer>
</template>
<script setup>
import { EnvelopeIcon, MapPinIcon, PhoneIcon } from "@heroicons/vue/24/outline";
const links = [
  "Home",
  "About",
  "Services",
  "Projects",
  "Testimonials",
  "Contact",
];
const services = [
  "Web Development",
  "Mobile Development",
  "UI/UX Design",
  "Technical Writing",
  "Consultation",
];
</script>
