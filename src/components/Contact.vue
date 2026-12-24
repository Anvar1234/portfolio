<template>
  <section class="relative py-20 overflow-hidden" id="contact">
    <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          Get In <span class="accent">Touch</span>
        </h2>
        <p class="text-blue-200 text-lg">
          Let’s work together on your next project
        </p>
      </div>
      <div class="grid lg:grid-cols-2 gap-12">
        <div data-aos="fade-right">
          <h3 class="text-2xl font-bold text-white mb-6">
            Contact Information
          </h3>
          <div class="space-y-6">
            <div
              v-for="item in info"
              :key="item.title"
              class="flex items-center gap-4"
            >
              <component :is="item.icon" class="w-6 h-6 text-blue-400" />
              <div>
                <p class="text-white font-semibold">{{ item.title }}</p>
                <p class="text-blue-200">{{ item.value }}</p>
              </div>
            </div>
          </div>
          <div class="mt-8">
            <h4 class="text-lg font-bold text-white mb-4">Follow Me</h4>
            <div class="flex gap-4">
              <a
                v-for="(icon, i) in socials"
                :key="i"
                href="#"
                :aria-label="'Social ' + (i + 1)"
                class="size-12 flex items-center justify-center text-blue-400 bg-blue-500/20 border border-blue-400/30 rounded-xl hover:bg-blue-500/30"
                ><component :is="icon" class="size-5"
              /></a>
            </div>
          </div>
        </div>
        <div data-aos="fade-left">
          <form class="space-y-6" @submit.prevent>
            <div class="grid sm:grid-cols-2 gap-6">
              <label class="block text-sm font-medium"
                >Name<input class="field" type="text" name="name" required
              /></label>
              <label class="block text-sm font-medium"
                >Email<input class="field" type="email" name="email" required
              /></label>
            </div>
            <label class="block text-sm font-medium"
              >Subject<input class="field" type="text" name="subject" required
            /></label>
            <label class="block text-sm font-medium"
              >Message<textarea
                class="field resize-none"
                rows="5"
                name="message"
                required
              ></textarea>
            </label>
            <button class="primary w-full" type="submit" disabled>Send Message</button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import {
  EnvelopeIcon,
  MapPinIcon,
  PhoneIcon,
  ChatBubbleLeftRightIcon,
  ShareIcon,
  UserGroupIcon,
} from "@heroicons/vue/16/solid";
const info = [
  { title: "Email", icon: EnvelopeIcon, value: "hello@mary.dev" },
  { title: "Phone", icon: PhoneIcon, value: "+1 (555) 123-4567" },
  { title: "Location", icon: MapPinIcon, value: "San Francisco, CA" },
];
const socials = [ChatBubbleLeftRightIcon, UserGroupIcon, ShareIcon];
</script>
