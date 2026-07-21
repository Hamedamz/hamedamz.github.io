<script setup lang="ts">
import HERO from "~/data/hero";
import type {Publication} from "~/data/types";

type PublicationProps = {
  pub: Publication;
}

const props = defineProps<PublicationProps>()

const videoRef = ref<HTMLVideoElement | null>(null);
const isPaused = ref(false);

const toggleVideo = () => {
  if (videoRef.value) {
    if (videoRef.value.paused) {
      videoRef.value.play();
    } else {
      videoRef.value.pause();
    }
  }
};

</script>

<template>
  <article class="flex flex-wrap sm:flex-nowrap gap-8">
    <figure class="sm:basis-2/5 relative">
      <template v-if="pub.video">
        <div class="relative cursor-pointer" @click="toggleVideo">
          <video
              ref="videoRef"
              :src="pub.video"
              class="aspect-[3/2] rounded-2xl ring-1 ring-slate-200 object-cover w-full"
              autoplay
              loop
              muted
              playsinline
              @play="isPaused = false"
              @pause="isPaused = true"
          ></video>
          <div v-show="isPaused" class="absolute inset-0 flex items-center justify-center bg-black bg-opacity-30 rounded-2xl">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 text-white opacity-80" viewBox="0 0 24 24" fill="currentColor">
              <path fill-rule="evenodd" d="M2.25 12c0-5.385 4.365-9.75 9.75-9.75s9.75 4.365 9.75 9.75-4.365 9.75-9.75 9.75S2.25 17.385 2.25 12zm14.024-.983a1.125 1.125 0 010 1.966l-5.603 3.113A1.125 1.125 0 019 15.113V8.887c0-.857.921-1.4 1.671-.983l5.603 3.113z" clip-rule="evenodd" />
            </svg>
          </div>
        </div>
      </template>
      <template v-else>
        <img
            :src="pub.image"
            class="aspect-[3/2] rounded-2xl ring-1 ring-slate-200 object-contain w-full"
            alt="photo of Hamed Alimohammadzadeh"
        >
      </template>
    </figure>

    <div class="sm:basis-3/5">
      <p class="text-sm font-light text-slate-500">
        {{ pub.publisher }} {{ pub.year }}
      </p>

      <header class="mt-3 text-base font-medium text-slate-900 tracking-tight">
        <h2>{{ pub.title }}</h2>
      </header>

      <p class="mt-1 text-sm text-slate-700">
      <span
          class="me-2 inline-block"
          :class="{'font-light': author !== HERO.my_name}"
          v-for="(author, i) in pub.authors"
      >
        {{ author }}<template v-if="i < pub.authors.length - 1">,</template>
      </span>
      </p>

      <p class="mt-4 text-sm text-slate-500"> {{ pub.summary }} </p>

      <footer class="mt-6">
        <a
            class="text-sm capitalize transition-colors text-slate-600 border-gray-200 inline-block rounded-full px-4 py-1 me-4 mb-4 bg-slate-100 hover:bg-slate-200"
            v-for="resource in pub.resources"
            :href="resource.link"
            target="_blank"
        >
          {{ resource.name }}
        </a>
      </footer>
    </div>
  </article>
</template>

<style scoped>

</style>