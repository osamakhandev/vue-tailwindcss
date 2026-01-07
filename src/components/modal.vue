<template>
<!-- Backdrop -->
<div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/40 backdrop-blur-[2px]"
    @click.self="cancel"
>
    <!-- Modal -->
    <div
        class="bg-white rounded-[12px] w-[540px] h-[616px] p-[32px] animate-fadeIn shadow-[0_10px_30px_0_rgba(0,0,0,0.2)]"
    >
        <div
            class="bg-white w-full mb-[32px]"
        >
            <div class="flex items-start">
                <img
                    :src="item.icon"
                    alt="icon"
                    class="w-[36px] h-[36px] rounded-full"
                />
                <div class="ms-[24px]">
                    <div class="flex items-center">
                        <h3 class="font-medium text-[20px] text-[#171C26]">{{ item.title }}</h3>
                        <span class="ms-[16px] text-[12px] text-[#464F60] font-normal">{{ item.time }}</span>
                    </div>
                    <p class="mt-[16px] text-[14px] text-[#464F60] font-normal">{{ item.message }}</p>
                </div>
            </div>
        </div>
        <div class="ps-[60px]">
            <button
                @click="view"
                class="w-auto h-[44px] px-[16px] py-[12px] bg-[#5E5ADB] text-white text-[16px] leading-[20px] cursor-pointer transition shadow-[0_0_0_1_rgba(70, 79, 96, 0.16)] rounded-[6px]"
            >
            View on {{ item.title }}
            </button>
        </div>
        <div class="border-t border-t-[1px] border-[#E9EDF5] my-[32px]"></div>
        <h2 class="text-[24px] font-semibold text-[#464F60] mb-[32px]">Similar Messages</h2>
        <div v-for="index in 3" :key="index"
            class="bg-white mb-[32px]"
        >
            <div class="flex items-start">
                <img
                    :src="item.icon"
                    alt="icon"
                    class="w-[36px] h-[36px] rounded-full"
                />
                <div class="ms-[24px]">
                    <div class="flex items-center">
                        <h3 class="font-medium text-[20px] text-[#171C26]">{{ item.title }}</h3>
                        <span class="ms-[16px] text-[12px] text-[#464F60] font-normal">{{ item.time }}</span>
                    </div>
                    <p class="mt-[16px] text-[14px] text-[#464F60] font-normal">{{ item.message }}</p>
                </div>
            </div>
        </div>        
    </div>
</div>
</template>

<script setup>
    const props = defineProps({
        isOpen: Boolean,
        item: {
            type: Object,
            default: {
                icon: '',
                title: '',
                message: '',
                time: '',
                read: false,
            }
        }
    })

    const emits = defineEmits(['cancel', 'view'])
    const cancel = () => emits('cancel')
    const view = () => emits('view')
</script>

<style scoped>
@keyframes fadeIn {
from {
    opacity: 0;
    transform: scale(0.95);
}
to {
    opacity: 1;
    transform: scale(1);
}
}

.animate-fadeIn {
    animation: fadeIn 0.2s ease-out;
}
</style>
