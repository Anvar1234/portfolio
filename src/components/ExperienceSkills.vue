<template>
  <section class="relative py-20 overflow-hidden" id="skills">
    <div class="relative z-10 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16" data-aos="fade-up">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          <span class="accent">Skills</span> &amp; Experience
        </h2>
        <p class="text-blue-200 text-lg">
          My technical expertise and professional journey
        </p>
      </div>
      <div class="grid lg:grid-cols-2 gap-12 lg:gap-16">
        <div data-aos="fade-right">
          <h3 class="flex gap-3 items-center text-2xl font-bold mb-8">
            <CpuChipIcon class="size-7 text-blue-400" />Technical Skills
          </h3>
          <div class="space-y-6">
            <div v-for="skill in skills" :key="skill.id" class="group">
              <div class="flex justify-between items-center mb-3">
                <div class="flex items-center gap-2">
                  <component
                    :is="skill.icon"
                    :class="skill.iconColor"
                    class="size-5"
                  />{{ skill.title }}
                </div>
                <span :class="skill.percentageColor"
                  >{{ skill.percentage }} %</span
                >
              </div>
              <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
                <div
                  class="h-full rounded-full transition-all duration-1000 group-hover:scale-105"
                  :class="skill.gradient"
                  :style="{ width: skill.percentage + '%' }"
                ></div>
              </div>
            </div>
          </div>
          <div class="mt-12">
            <h4
              class="text-xl font-bold text-white mb-6 flex items-center gap-2"
            >
              <Squares2X2Icon class="w-6 h-6 text-cyan-400" />Tech Stack
            </h4>
            <div class="flex flex-wrap gap-3">
              <span
                v-for="tech in techStack"
                :key="tech"
                class="rounded-full border border-blue-400/30 bg-linear-to-r from-blue-500/20 to-cyan-500/20 px-4 py-2 text-sm"
                >{{ tech }}</span
              >
            </div>
          </div>
        </div>
        <div data-aos="fade-left">
          <h3 class="flex gap-3 items-center text-2xl font-bold mb-8">
            <BriefcaseIcon class="size-7 text-cyan-400" />Work Experience
          </h3>
          <div
            v-for="experience in experiences"
            :key="experience.period"
            class="relative border-l-2 pl-8 pb-8"
            :class="experience.borderColor"
          >
            <div
              class="absolute -left-[9px] top-0 size-4 rounded-full"
              :class="experience.dotColor"
            ></div>
            <div class="panel p-6" :class="experience.borderClass">
              <div class="flex flex-wrap justify-between gap-2 mb-3">
                <h4 class="text-lg font-bold">{{ experience.position }}</h4>
                <span :class="experience.dateColor">{{
                  experience.period
                }}</span>
              </div>
              <p class="mb-3 text-blue-400">{{ experience.company }}</p>
              <p class="text-blue-100 text-sm leading-relaxed">
                {{ experience.desc }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import {
  CloudIcon,
  CodeBracketIcon,
  DevicePhoneMobileIcon,
  ServerIcon,
  PaintBrushIcon,
  CpuChipIcon,
  BriefcaseIcon,
  Squares2X2Icon,
} from "@heroicons/vue/24/outline";
const skills = [
  ["Frontend Development", CodeBracketIcon, 90],
  ["Backend Development", ServerIcon, 85],
  ["UI/UX Design", PaintBrushIcon, 88],
  ["Mobile Development", DevicePhoneMobileIcon, 80],
  ["DevOps & Cloud", CloudIcon, 75],
].map(([title, icon, percentage], i) => ({
  id: i + 1,
  title,
  icon,
  percentage,
  iconColor: i % 2 ? "text-cyan-400" : "text-blue-400",
  percentageColor: i % 2 ? "text-cyan-400 text-sm" : "text-blue-400 text-sm",
  gradient:
    i % 2
      ? "bg-linear-to-r from-cyan-500 to-blue-500"
      : "bg-linear-to-r from-blue-500 to-cyan-500",
}));
const techStack = [
  "Vue.js",
  "React",
  "TypeScript",
  "Node.js",
  "Express",
  "MongoDB",
  "PostgreSQL",
  "Tailwind CSS",
  "Figma",
  "AWS",
  "Docker",
  "Git",
  "REST APIs",
  "GraphQL",
];
const experiences = [
  {
    position: "Senior Full-Stack Developer",
    company: "TechCorp Inc.",
    period: "2022 - Present",
    desc: "Lead development of web applications using Vue.js and Node.js. Manage team of 5 developers and collaborate with design team.",
  },
  {
    position: "Frontend Developer",
    company: "Digital Solutions Ltd.",
    period: "2020 - 2022",
    desc: "Developed responsive web applications using React and TypeScript. Implemented modern UI/UX designs and optimized performance.",
  },
  {
    position: "Junior Web Developer",
    company: "StartUp Innovations",
    period: "2019 - 2020",
    desc: "Built and maintained company website. Collaborated with senior developers on various projects and learned modern web technologies.",
  },
].map((job, i) => ({
  ...job,
  id: i + 1,
  borderColor: "border-blue-500/30",
  dotColor: i % 2 ? "bg-cyan-500" : "bg-blue-500",
  borderClass: "border-blue-500/20",
  dateColor: i % 2 ? "text-cyan-400 text-sm" : "text-blue-400 text-sm",
}));
</script>
