<template>
<div class="mt-15">
    <h3>{{ title }}</h3>
    <div class="grid grid-cols-1 lg:grid-cols-2 lg:mt-10">
        <div>
            <ChatBubbleLeftComp>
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
            </ChatBubbleLeftComp>
        </div>
        <div>
            <WindowComp :color="windowColor" class="pop" :title=windowTitle>
                <model-viewer
                    :src="modelUrl"
                    alt="3D Model"
                    shadow-intensity="2"
                    camera-controls
                    class="mx-auto"
                />
            </WindowComp>
        </div>
    </div>
</div>
</template>

<script setup>
import { ref } from 'vue'
import Tag from '../atoms/Tag.vue'
import LinkIcon from '../icons/LinkIcon.vue'
import WindowComp from '../components/WindowComp.vue'
import ChatBubbleLeftComp from '../components/ChatBubbleLeftComp.vue'

defineProps({
    title: { type: String },
    description: { type: String },
    tags: { type: Array },
    projectUrl: { type: String },
    modelUrl: { type: String },
    windowTitle: { type: String },
    windowColor: { type: String }
});
</script>

<style scoped>
.pop {
    opacity: 0;
    transform: scale(0.8);
}

.pop.visible {
    animation: pop 0.25s ease-out 0.2s forwards;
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

model-viewer {
    width: 300px;
    height: 300px;
}
</style>