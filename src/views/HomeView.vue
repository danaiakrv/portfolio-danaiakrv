<template>
    <div>
        <Navbar />
        <Banner />
        <AboutSection />
        <DividerComponentDark />
        <FrontendSection />
        <DividerComponentLight />
        <GameSection />
        <DividerComponentDark />
        <UxUiSection />
        <DividerComponentLight />
        <DesignSection />
        <BackToTopComponent />
        <Footer />
    </div>
</template>

<script setup>
import Navbar from '../components/Navbar.vue'
import Banner from '../components/Banner.vue'
import AboutSection from '../components/AboutSection.vue'
import FrontendSection from '../components/FrontendSection.vue'
import UxUiSection from '../components/UxUiSection.vue'
import GameSection from '../components/GameSection.vue'
import DesignSection from '../components/DesignSection.vue'
import Footer from '../components/Footer.vue'
import DividerComponentLight from '../components/DividerComponentLight.vue'
import DividerComponentDark from '../components/DividerComponentDark.vue'
import BackToTopComponent from '../components/BackToTopComponent.vue'
</script>