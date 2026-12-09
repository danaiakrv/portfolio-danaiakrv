<template>
<section id="web" class="section-style-dark">
<div class="section-inner">
<h2 ref="typingTitle" class="pixelify-sans-pxlfont typing-title"> >> Web Development</h2>
    <ProjectCardRight
        title="Taiyaki Webshop"
        description="This semester project is a responsive webshop for taiyakis, a traditional Japanese dessert.
        The application includes user registration and login, profile management, review creation and management and
        a checkout process."
        :tags="['Vue.js', 'JavaScript', 'CSS', 'Java Spring Boot', 'MySQL', 'Docker', 'Git']"
        projectUrl="https://github.com/viktormandlbauer/taiyaki"
        imageUrl1="/images/taiyakiweb/frame_taiyakiweb1.png"
        imageUrl2="/images/taiyakiweb/frame_taiyakiweb2.png"
        imageUrl3="/images/taiyakiweb/frame_taiyakiweb3.png"
        imageUrl4="/images/taiyakiweb/frame_taiyakiweb4.png"
        imageAlt1="Taiyaki homepage design showing the brand identity and layout"
        imageAlt2="Taiyaki product page showing product details and a customer review"
        imageAlt3="Taiyaki user profile page showing account details"
        imageAlt4="Taiyaki admin page for adding, searching and managing user accounts"
        windowTitle="WEB.TAIYAKI.HTML"
        windowColor="light"
    />
    <ProjectCardLeft
        title="Plantie House Webshop"
        description="Plantie House is a modern online marketplace where users can browse and purchase a variety of
        plants and accessories. The application includes user registration and login, profile management and a checkout process."
        :tags="['HTML', 'CSS', 'JavaScript', 'Node.js', 'Express', 'SQLite', 'Git']"
        projectUrl="https://github.com/Enquaza/plantie-webshop"
        imageUrl1="/images/plantieweb/frame_plantieweb1.png"
        imageUrl2="/images/plantieweb/frame_plantieweb2.png"
        imageUrl3="/images/plantieweb/frame_plantieweb3.png"
        imageUrl4="/images/plantieweb/frame_plantieweb4.png"
        imageAlt1="Plantie House homepage design showing the brand identity and layout"
        imageAlt2="Taiyaki product page showing multiple products and their details"
        imageAlt3="Taiyaki checkout page showing three products added to the cart"
        imageAlt4="Taiyaki user profile showing orders with an option to view receipts"
        windowTitle="WEB.PLANTIEHOUSE.HTML"
        windowColor="light"
    />
</div>
</section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import ProjectCardLeft from '../templates/ProjectCardLeft.vue'
import ProjectCardRight from '../templates/ProjectCardRight.vue'

const typingTitle = ref(null)

onMounted(() => {
  const target = document.getElementById('frontend')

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
    typing 2.5s steps(17, end) forwards,
    blink-dark 0.75s step-end 2.5s infinite;
}

@keyframes typing {
  from { width: 0; }
  to { width: 17.7ch; }
}
</style>