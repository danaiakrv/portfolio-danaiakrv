<template>
<div class="mt-15">
    <h3>{{ title }}</h3>
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
        <div>
            <p class="mt-3 lg:mr-10">{{ description }}</p>
            <div v-if="projectUrl" class="flex items-center mt-4">
                <LinkIcon class="mr-2"/>
                <p class="hover:scale-105">
                    <a :href="projectUrl" class="hover:underline">View Project</a>
                </p>
            </div>
            <p class="mt-3">Tools used:</p>
            <div v-if="tags?.length" class="flex flex-wrap gap-2 my-4">
                <Tag v-for="tag in tags" :key="tag">{{ tag }}</Tag>
            </div>
        </div>
        <!-- Main image -->
        <div class="flex items-center justify-center cursor-pointer">
            <WindowComponent color="light" class="pop" :title=windowTitle>
                <img :src="imageUrl1" :alt="imageAlt1" @click="openModal(imageUrl1, imageAlt1)">
            </WindowComponent>
        </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-3 gap-2 mt-2 lg:mt-5">
        <!-- 1st supporting image -->
        <div class="flex items-center justify-center cursor-pointer">
            <WindowComponent color="light" class="pop pop-1" :title=windowTitle>
                <img :src="imageUrl2" :alt="imageAlt2" @click="openModal(imageUrl2, imageAlt2)">
            </WindowComponent>
        </div>
        <!-- 2nd supporting image-->
        <div class="flex items-center justify-center cursor-pointer">
            <WindowComponent color="light" class="pop pop-2" :title=windowTitle>
                <img :src="imageUrl3" :alt="imageAlt3" @click="openModal(imageUrl3, imageAlt3)">
            </WindowComponent>
        </div>
        <!-- 3rd supporting image -->
        <div class="flex items-center justify-center cursor-pointer">
            <WindowComponent color="light" class="pop pop-3" :title=windowTitle>
                <img :src="imageUrl4" :alt="imageAlt4" @click="openModal(imageUrl4, imageAlt4)">
            </WindowComponent>
        </div>
    </div>

    <Teleport to="body">
        <Transition name="modal">
            <div
                v-if="selectedImage"
                class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm p-4"
                @click.self="closeModal"
            >
                <button
                    class="absolute top-5 right-5 text-white/80 hover:text-white text-3xl"
                    aria-label="Close image popup"
                    @click="closeModal"
                >
                    &times;
                </button>
                <img
                    :src="selectedImage.url"
                    :alt="selectedImage.alt"
                    class="modal-img max-w-full max-h-[90vh] object-contain rounded-md"
                >
            </div>
        </Transition>
    </Teleport>
</div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Tag from '../atoms/Tag.vue'
import LinkIcon from '../icons/LinkIcon.vue'
import WindowComponent from '../WindowComponent.vue'

defineProps({
    title: String,
    description: String,
    tags: Array,
    projectUrl: String,
    imageUrl1: String,
    imageUrl2: String,
    imageUrl3: String,
    imageUrl4: String,
    imageAlt1: String,
    imageAlt2: String,
    imageAlt3: String,
    imageAlt4: String,
    windowTitle: { type: String }
})

const selectedImage = ref(null)
const openModal = (url, alt) => { if (url) selectedImage.value = { url, alt } }
const closeModal = () => { selectedImage.value = null }
const handleKeyDown = (e) => { if (e.key === 'Escape') closeModal() }

let observer = null

onMounted(() => {
    window.addEventListener('keydown', handleKeyDown)

    observer = new IntersectionObserver(
        (entries) => {
            entries.forEach((entry) => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible')
                    observer.unobserve(entry.target)
                }
            })
        },
        { threshold: 0.15 }
    )

    document.querySelectorAll('.pop').forEach((el) => observer.observe(el))
})

onUnmounted(() => {
    window.removeEventListener('keydown', handleKeyDown)
    observer?.disconnect()
})
</script>

<style scoped>
.pop {
    opacity: 0;
    transform: scale(0.8);
}

.pop.visible {
    animation: pop 0.25s ease-out 0.2s forwards;
}

.pop.pop-1.visible { animation-delay: 0.15s; }
.pop.pop-2.visible { animation-delay: 0.30s; }
.pop.pop-3.visible { animation-delay: 0.45s; }

.modal-enter-active .modal-img {
    animation: pop 0.25s ease-out forwards;
}

.modal-leave-active {
    transition: opacity 0.15s ease;
    opacity: 0;
}

@keyframes pop {
    from {
        opacity: 0;
        transform: scale(0.8);
    }
    to {
        opacity: 1;
        transform: scale(1);
    }
}
</style>