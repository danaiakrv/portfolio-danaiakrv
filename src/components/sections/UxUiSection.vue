<template>
<section id="ux-ui" class="section-style-dark">
<div class="section-inner">
<h2 ref="typingTitle" class="pixelify-sans-pxlfont typing-title"> >> UX Research & Design</h2>
    <ProjectCardLeft
            title="Bachelorproject 2026"
            description="This thesis explores how front-end style guides can support accessibility and usability in web
            applications. A front-end style guide and evaluation artifacts were developed and tested using accessibility
            and usability testing. The results showed slight differences between applications based on the two approaches."
            :tags="['Angular', 'TypeScript', 'SCSS', 'PrimeNG', 'Git']"
            projectUrl="https://github.com/danaiakrv/frontend-style-guide-evaluation"
            imageUrl1="/images/bachelor/frame_taiyaki1.png"
            imageUrl2="/images/bachelor/frame_taiyaki2.png"
            imageUrl3="/images/bachelor/frame_taiyaki3.png"
            imageUrl4="/images/bachelor/frame_taiyaki4.png"
            imageAlt1="Styleguide homepage design showing the brand identity and layout"
            imageAlt2="Styleguide logo system showing logo variations and construction details"
            imageAlt3="Styleguide colour system showing the brand colour palette"
            imageAlt4="Styleguide table component showing the component layout and styling"
            windowTitle="STYLEGUIDE.TAIYAKI.HTML"
            windowColor="light"
    />
    <ProjectCardSlider
        title="Prototype Forest App"
        description="As part of a semester project, a randomly selected mobile application was redesigned in terms of
        UX and UI design. The project focused on the redesign of the “Forest: Focus for Productivity” app by SEEKRTECH CO.
        LTD.. This project included the development of various paper prototypes and the creation and execution of a user testing plan."
        :tags="['Figma', 'Pen & Paper :)']"
        projectUrl="https://www.figma.com/proto/7LuRQjrlIRPWKOz9LfrbDp/Prototype-Forest-App?node-id=4-4&t=ZuSLrFFHspHr1vID-1"
        :images="[
            { url: '/images/forest/forest_crazy8-1.png', alt: 'First Crazy 8 sketch showing an early Forest app concept' },
            { url: '/images/forest/forest_crazy8-2.png', alt: 'Second Crazy 8 sketch showing an early Forest app concept' },
            { url: '/images/forest/forest_crazy8-3.png', alt: 'Third Crazy 8 sketch showing an early Forest app concept' },
            { url: '/images/forest/forest_crazy8-4.png', alt: 'Fourth Crazy 8 sketch showing an early Forest app concept' },
            { url: '/images/forest/forest_paperprototype-1.png', alt: 'First paper prototype of an early Forest app interface' },
            { url: '/images/forest/forest_paperprototype-2.png', alt: 'Second paper prototype of an early Forest app interface' },
            { url: '/images/forest/forest_figma_prototype1.png', alt: 'Forest app prototype in Figma showing the home and forest screens' },
            { url: '/images/forest/forest_figma_prototype2.png', alt: 'Forest app prototype in Figma showing the Friends and Focus Together sections' },
            { url: '/images/forest/forest_figma_prototype3.png', alt: 'Forest app prototype in Figma showing the Profile and Shop sections' }
        ]"
        windowTitle="APP.FOREST.COLLECTION"
        windowColor="light"
    />
</div>
</section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import ProjectCardSlider from '../templates/ProjectCardSlider.vue'
import ProjectCardLeft from '../templates/ProjectCardLeft.vue'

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
  border-right-color: antiquewhite;
  animation:
    typing 2.5s steps(20, end) forwards,
    blink-dark 0.75s step-end 2.5s infinite;
}

@keyframes typing {
  from { width: 0; }
  to { width: 20.7ch; }
}
</style>