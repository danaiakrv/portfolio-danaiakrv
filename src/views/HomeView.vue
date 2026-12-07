<template>
    <div>
        <Navbar />
        <Banner />
        <AboutSection />
        <DividerDarkComp />
        <WebSection />
        <DividerLightComp />
        <GameSection />
        <DividerDarkComp />
        <UxUiSection />
        <DividerLightComp />
        <DesignSection />
        <BackToTopComp />
        <Footer />
    </div>
</template>

<script setup>
import Navbar from '../components/Navbar.vue'
import Banner from '../components/Banner.vue'
import Footer from '../components/Footer.vue'

import AboutSection from '../components/sections/AboutSection.vue'
import WebSection from '../components/sections/WebSection.vue'
import GameSection from '../components/sections/GameSection.vue'
import UxUiSection from '../components/sections/UxUiSection.vue'
import DesignSection from '../components/sections/DesignSection.vue'

import DividerLightComp from '../components/components/DividerLightComp.vue'
import DividerDarkComp from '../components/components/DividerDarkComp.vue'
import BackToTopComp from '../components/components/BackToTopComp.vue'
</script>