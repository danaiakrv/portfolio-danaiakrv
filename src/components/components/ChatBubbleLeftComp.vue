<template>
<div class="mb-10 lg:mb-0">
    <div class="chat-bubble rounded-lg">
        <div class="relative z-10">
            <p>
                <slot />
            </p>
        </div>
        <svg class="chat-tip" width="24" height="24" viewBox="0 0 24 24" aria-hidden="true">
            <polygon points="16,16 24,16 24,24 8,24" fill="#FF698C" />
            <polygon points="16,0 16,16 0,16" fill="#ffffff" />
        </svg>
    </div>
</div>
</template>

<style scoped>
.chat-bubble {
    position: relative;
    background-color: white;
    border-bottom-left-radius: 0;
    box-shadow:
        inset 4px 4px 0px rgba(255, 255, 255, 0.25),
        8px 8px 0px #FF698C;
}

.chat-tip {
    position: absolute;
    bottom: -8px;
    left: -16px;
    z-index: 20;
    display: block;
    pointer-events: none;
}
</style>