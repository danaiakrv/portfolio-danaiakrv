<template>
<div class="hero" style="background-image: url(/images/banner.png);">
    <div class="hero-overlay"></div>
    <div class="hero-content">
        <div class="w-full max-w-4xl">
            <div class="card card-xl text-rose-100 md:my-20 md:mx-auto pixel-frame">
                <div class="card-body">
                    <WindowComp title="WELCOME.TXT">
                        <div class="p-6 md:py-12 md:px-24">
                            <h1 class="card-title text-7xl pixelify-sans-pxlfont"> Hello World, <br> I'm Danai </h1>
                            <p class="pixelify-sans-pxlfont md:!text-4xl mt-5 mb-10 !text-rose-100"> Welcome to my portfolio!</p>
                            <div class="card-actions mt-5 pixelify-sans-pxlfont"> >>
                                <Tag><a @click="scrollToSection('web')" class="cursor-pointer">Web Dev</a></Tag>
                                <Tag><a @click="scrollToSection('game')" class="cursor-pointer">Game Dev</a></Tag>
                                <Tag><a @click="scrollToSection('ux-ui')" class="cursor-pointer">UX/UI</a></Tag>
                                <Tag><a @click="scrollToSection('design')" class="cursor-pointer">Design</a></Tag>
                            </div>
                        </div>
                    </WindowComp>
                </div>
            </div>
        </div>
    </div>
</div>
</template>

<script setup>
import Tag from './atoms/Tag.vue'
import WindowComp from './components/WindowComp.vue'

function scrollToSection(id) {
  const el = document.getElementById(id);
  if (el) {
    el.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }
}
</script>