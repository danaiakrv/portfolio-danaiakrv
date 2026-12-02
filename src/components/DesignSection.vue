<template>
<section id="design" class="section-style-light">
<div class="section-inner">
<h2 ref="typingTitle" class="pixelify-sans-pxlfont typing-title"> >> Illustration and Design</h2>
    <ProjectCardSlider
        title="Digital and Traditional Art"
        description="Drawing traditionally has been my passion since childhood. Over time, I learned to create my artworks
        in a digital environment as well. Thanks to my school's specialisation, I gained access to professional software
        that allowed me to further develop my drawing and editing skills."
        :tags="['CC Photoshop', 'Clip Studio Paint', 'Sketchbook']"
        :images="[
            { url: '/images/art/Chibiusa.png', alt: 'Fan art of Chibiusa from Sailor Moon' },
            { url: '/images/art/cover.png', alt: 'Album cover artwork showing a person holding an umbrella' },
            { url: '/images/art/frieren_fanart.png', alt: 'Fan art of Frieren from Frieren' },
            { url: '/images/art/LeeJongSuk.jpg', alt: 'Portrait fan art of Korean actor Lee Jong Suk' },
            { url: '/images/art/solgaleo.jpg', alt: 'Realistic fan art of Pokémon Solgaleo' },
            { url: '/images/art/emiyo_fullpalette_favs.png', alt: 'Character design showing different colour palette variations' },
            { url: '/images/art/drawthisinyourstyle.png', alt: 'Attempt of Draw this in your style-challenge by Pernille Oerum' }
        ]"
        windowTitle="ARTWORKS.COLLECTION"
    />
</div>
</section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import ProjectCardSlider from './templates/ProjectCardSlider.vue'

const typingTitle = ref(null)

onMounted(() => {
  const target = document.getElementById('about')

  const observer = new IntersectionObserver(
    (entries, obs) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          obs.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.5 }
  )

  if (typingTitle.value) {
    observer.observe(typingTitle.value)
  }
})
</script>

<style scoped>
.typing-title.is-visible {
  border-right-color: #FF698C;
  animation:
    typing 2.5s steps(23, end) forwards,
    blink-light 0.75s step-end 2.5s infinite;
}

@keyframes typing {
  from { width: 0; }
  to { width: 23.5ch; }
}
</style>