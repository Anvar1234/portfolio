<template>
  <section class="relative py-20 overflow-hidden" id="testimonials">
    <div class="relative z-10 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          Client <span class="accent">Testimonials</span>
        </h2>
        <p class="text-blue-200 text-lg">
          What people say about working with me
        </p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="(testimonial, index) in testimonials"
          :key="testimonial.id"
          data-aos="fade-up"
          :data-aos-delay="index * 100"
          class="panel p-6"
        >
          <div class="flex gap-1 mb-4">
            <StarIcon v-for="n in 5" :key="n" class="size-5 text-yellow-400" />
          </div>
          <p class="text-blue-100 text-sm leading-relaxed mb-6">
            “{{ testimonial.text }}”
          </p>
          <div class="flex items-center gap-4">
            <img
              :src="testimonial.avatar"
              :alt="testimonial.name"
              class="w-12 h-12 rounded-full border-2 border-blue-400/50"
            />
            <div>
              <h4 class="font-semibold">{{ testimonial.name }}</h4>
              <p class="text-sm text-blue-300">{{ testimonial.position }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import { StarIcon } from "@heroicons/vue/24/solid";
const testimonials = [
  { name: "Sarah Johnson", position: "CEO, TechCorp" },
  { name: "Michael Chen", position: "Product Manager" },
  { name: "Emily Davis", position: "Startup Founder" },
].map((person, i) => ({
  ...person,
  id: i + 1,
  avatar: "/person" + (i + 1) + ".png",
  text: "Lorem ipsum dolor sit amet, consectetur adipisicing elit. Earum commodi velit harum",
}));
</script>
