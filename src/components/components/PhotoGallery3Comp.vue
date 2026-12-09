<template>
<div class="grid grid-cols-1 lg:grid-cols-3 gap-5 mt-2 lg:mt-5">
    <!-- 1st supporting image -->
    <div>
        <div class="flex items-center justify-center">
            <WindowComp :color="gWindowColor" class="pop pop-1" :title=gWindowTitle>
                <img :src="gImage1"  :alt="gImageAlt1" class="cursor-pointer" @click="openModal(gImage1, gImageAlt1)">
            </WindowComp>
        </div>
    </div>
    <!-- 2nd supporting image -->
    <div>
        <div class="flex items-center justify-center">
            <WindowComp :color="gWindowColor" class="pop pop-2" :title=gWindowTitle>
                <img :src="gImage2"  :alt="gImageAlt2" class="cursor-pointer" @click="openModal(gImage2, gImageAlt2)">
            </WindowComp>
        </div>
    </div>
    <!-- 3rd supporting image -->
    <div>
        <div class="flex items-center justify-center">
            <WindowComp :color="gWindowColor" class="pop pop-3" :title=gWindowTitle>
                <img :src="gImage3" :alt="gImageAlt3" class="cursor-pointer" @click="openModal(gImage3, gImageAlt3)">
            </WindowComp>
        </div>
    </div>
</div>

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
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import WindowComp from './WindowComp.vue'

defineProps({
    gImage1: { type: String },
    gImage2: { type: String },
    gImage3: { type: String },
    gImageAlt1: { type: String },
    gImageAlt2: { type: String },
    gImageAlt3: { type: String },
    gWindowTitle: { type: String },
    gWindowColor: { type: String }
});

const selectedImage = ref(null);

const openModal = (url, alt) => {
    if (!url) return;
    selectedImage.value = { url, alt };
};

const closeModal = () => {
    selectedImage.value = null;
};

const handleKeyDown = (e) => {
    if (e.key === 'Escape' && selectedImage.value) {
        closeModal();
    }
};

onMounted(() => window.addEventListener('keydown', handleKeyDown));
onUnmounted(() => window.removeEventListener('keydown', handleKeyDown));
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