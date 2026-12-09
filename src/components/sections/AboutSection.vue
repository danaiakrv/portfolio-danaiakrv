<template>
<section id="about" class="section-style-light">
<div class="section-inner">
    <h2 ref="typingTitle" class="pixelify-sans-pxlfont typing-title mb-10"> >> About me</h2>
        <div class="grid gap-4 grid-cols-1 lg:grid-rows-[auto_1fr] items-start">
          <div class="xl:col-span-2">
            <ChatBubbleLeftComp>
              I am a developer by day and an artist by night. Always searching for new ways to make products more
              intuitive, efficient and enjoyable. Driven by my passion for design, I enjoy creating applications that combine
              functionality and visual appeal.
            </ChatBubbleLeftComp>
          </div>
          <div class="lg:row-start-2 xl:col-span-2 xl:row-span-2 xl:row-start-2 xl:mt-10 mb-10 lg:mb-0">
            <div class="lg:grid lg:grid-cols-2 lg:gap-10">
                <div>
                    <h3>My Skills</h3>
                    <div class="grid grid-cols-3 gap-3 sm:gap-4 items-start mt-7">
                      <div class="flex flex-col gap-2 items-center justify-center">
                        <div class="indicator w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <span class="indicator-item badge bg-lightturquoise badge-xs sm:badge-sm !text-darkblack pixelify-sans-pxlfont">FOCUS</span>
                          <img src="/icons/icons_frontend.png" alt="Frontend Development" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">Frontend Development</p>
                      </div>

                      <div class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_backend.png" alt="Backend Development" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">Backend Development</p>
                      </div>

                      <div class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_game.png" alt="Game Development" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">Game Development</p>
                      </div>

                      <div class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_uxui.png" alt="UX/UI Research and Design" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">UX/UI Research & Design</p>
                      </div>

                      <div class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_art.png" alt="Illustration and Design" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">Visual Arts & Design</p>
                      </div>


                    </div>
                </div>
                <div>
                    <h3 class="pt-5 lg:pt-0">Socials</h3>
                    <div class="grid grid-cols-3 gap-3 sm:gap-4 items-start mt-7">
                      <a href="mailto:danaiakrv@gmail.com" target="_blank" rel="noopener noreferrer" aria-label="Email" class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_email.png" alt="E-Mail" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">E-Mail</p>
                      </a>

                      <a href="https://www.linkedin.com/in/danaiakrv/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_linkedin.png" alt="LinkedIn" class="w-full h-full object-contain duration-300 hover:scale-105" >
                        </div>
                        <p class="!text-xs !text-center leading-tight">LinkedIn</p>
                      </a>

                      <a href="https://github.com/danaiakrv" target="_blank" rel="noopener noreferrer" aria-label="GitHub" class="flex flex-col gap-2 items-center justify-center">
                        <div class="w-25 h-25 sm:w-16 sm:h-16 flex items-center justify-center">
                          <img src="/icons/icons_github.png" alt="GitHub" class="w-full h-full object-contain duration-300 hover:scale-105">
                        </div>
                        <p class="!text-xs !text-center leading-tight">GitHub</p>
                      </a>
                    </div>
                </div>
            </div>
          </div>
          <div class="lg:col-start-2 xl:col-start-3 lg:row-span-3 lg:row-start-1 flex justify-center">
            <WindowComp title="ME.PNG">
                <img src="/images/me.png" alt="Portrait" class="w-full max-w-sm lg:w-120 lg:max-w-none mx-auto flex items-center justify-center">
            </WindowComp>
          </div>

        </div>
</div>
</section>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import EnvelopeIcon from '../icons/EnvelopeIcon.vue'
import LinkedInIcon from '../icons/LinkedInIcon.vue'
import GitHubIcon from '../icons/GitHubIcon.vue'
import WindowComp from '../components/WindowComp.vue'
import ChatBubbleLeftComp from '../components/ChatBubbleLeftComp.vue'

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
    typing 1.2s steps(10, end) forwards,
    blink-light 0.75s step-end 1.2s infinite;
}

@keyframes typing {
  from { width: 0; }
  to { width: 10.5ch; }
}
</style>