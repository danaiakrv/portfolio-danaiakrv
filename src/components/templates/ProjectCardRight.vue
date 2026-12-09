<template>
<div class="mt-15">
    <h3>{{ title }}</h3>
    <div class="grid grid-cols-1 lg:grid-cols-2 lg:mt-10">
        <div class="order-2 lg:order-1">
        <!-- Main image -->
            <div class="flex items-center justify-center">
                <WindowComp :color="windowColor" class="pop" :title=windowTitle>
                    <img :src="imageUrl1" :alt="imageAlt1" class="cursor-pointer" @click="openModal(imageUrl1, imageAlt1)">
                </WindowComp>
            </div>
        </div>
        <div class="order-1 lg:order-2 flex justify-end">
            <ChatBubbleRightComp>
                <div>{{ description }}</div>
                <div v-if="projectUrl" class="flex items-center mt-4">
                    <LinkIcon class="mr-2 !text-darkblack"/>
                    <p class="hover:scale-105">
                        <a :href="projectUrl" class="hover:underline">View Project</a>
                    </p>
                </div>
                <p class="mt-3"> Tools used: </p>
                <div v-if="tags?.length" class="flex flex-wrap gap-2 my-4">
                    <Tag v-for="tag in tags" :key="tag">{{ tag }}</Tag>
                </div>
            </ChatBubbleRightComp>
        </div>
    </div>

    <PhotoGallery3Comp
        :gImage1=imageUrl2
        :gImage2=imageUrl3
        :gImage3=imageUrl4
        :gImageAlt1=imageAlt2
        :gImageAlt2=imageAlt3
        :gImageAlt3=imageAlt4
        :gWindowTitle=windowTitle
        :gWindowColor=windowColor
    />

    <Teleport to="body">
        <Transition
            enter-active-class="transition-opacity duration-200 ease-out"
            enter-from-class="opacity-0"
            enter-to-class="opacity-100"
            leave-active-class="transition-opacity duration-150 ease-in"
            leave-from-class="opacity-100"
            leave-to-class="opacity-0"
        >
            <div
                v-if="selectedImage"
                class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm p-4"
                @click.self="closeModal"
            >
                <button
                    class="absolute top-5 right-5 text-white/80 hover:text-white text-3xl font-light focus:outline-none"
                    aria-label="Close image popup"
                    @click="closeModal"
                >
                    &times;
                </button>

                <img
                    :src="selectedImage.url"
                    :alt="selectedImage.alt"
                    class="max-w-full max-h-[90vh] object-contain rounded-md"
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
import WindowComp from '../components/WindowComp.vue'
import ChatBubbleRightComp from '../components/ChatBubbleRightComp.vue'
import PhotoGallery3Comp from '../components/PhotoGallery3Comp.vue'

defineProps({
    title: { type: String },
    description: { type: String },
    tags: { type: Array },
    projectUrl: { type: String },
    imageUrl1: { type: String },
    imageUrl2: { type: String },
    imageUrl3: { type: String },
    imageUrl4: { type: String },
    imageAlt1: { type: String },
    imageAlt2: { type: String },
    imageAlt3: { type: String },
    imageAlt4: { type: String },
    windowTitle: { type: String },
    windowColor: { type: String }
});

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