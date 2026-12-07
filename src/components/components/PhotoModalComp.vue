<template>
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
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const selectedImage = ref(null)

const openModal = (url, alt) => {
    if (!url) return
    selectedImage.value = { url, alt }
}

const closeModal = () => {
    selectedImage.value = null
}

const handleKeyDown = (e) => {
    if (e.key === 'Escape' && selectedImage.value) {
        closeModal()
    }
}

defineExpose({ openModal, closeModal })

onMounted(() => window.addEventListener('keydown', handleKeyDown))
onUnmounted(() => window.removeEventListener('keydown', handleKeyDown))
</script>