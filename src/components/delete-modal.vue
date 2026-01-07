<template>
<!-- Backdrop -->
<div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/40 backdrop-blur-[2px]"
    @click.self="cancel"
>
    <!-- Modal -->
    <div
    class="bg-white rounded-xl shadow-[12px] w-[440px] h-[182px] p-4 animate-fadeIn"
    >
        <h2 class="text-[20px] font-bold text-[#171C26] mb-[10px]">
            Delete Notification
        </h2>
        <p class="text-[16px] text-[#464F60] mb-[30px]">
            Are you sure you want to delete this notification? <br />
            If you delete it, it will be permanently lost.
        </p>
        <div class="flex justify-center gap-3 ">
            <button
                @click="cancel"
                style="box-shadow: 0px 0px 0px 1px #464F6029;"
                class="w-[82px] h-[32px] px-[12px] py-[6px] text-[#464F60] text-[16px] leading-[20px] cursor-pointer transition shadow-[0_0_0_1_rgba(70, 79, 96, 0.16)] rounded-[6px]"
            >
            Cancel
            </button>
            <button
                @click="confirmDelete"
                class="w-[76px] h-[32px] bg-[#D1293D] px-[12px] py-[6px] text-[16px] leading-[20px] text-white cursor-pointer transition shadow-[0_0_0_1_rgba(209, 41, 61, 1)] rounded-[6px]"
            >
                Delete
            </button>
        </div>
    </div>
</div>
</template>

<script setup>
    const props = defineProps({
    isOpen: Boolean,
    })

    const emits = defineEmits(['cancel', 'confirm'])

    const cancel = () => emits('cancel')
    const confirmDelete = () => emits('confirm')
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
