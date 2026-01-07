<template>
    <div
        class="border border-[#CBCAFF] rounded-[8px] p-[16px] flex justify-between items-stretch shadow-[0_10px_20px_0_rgba(0,0,0,0.078)] bg-white"
    >
        <!-- Left: Icon + Content -->
        <div class="flex items-start">
            <img
                :src="item.icon"
                alt="icon"
                class="w-[36px] h-[36px] rounded-full"
            />
            <!-- <svg class="w-[36px] h-[36px] rounded-full stroke-[#243c5a]" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15.182 15.182a4.5 4.5 0 0 1-6.364 0M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0ZM9.75 9.75c0 .414-.168.75-.375.75S9 10.164 9 9.75 9.168 9 9.375 9s.375.336.375.75Zm-.375 0h.008v.015h-.008V9.75Zm5.625 0c0 .414-.168.75-.375.75s-.375-.336-.375-.75.168-.75.375-.75.375.336.375.75Zm-.375 0h.008v.015h-.008V9.75Z" />
            </svg> -->
            <div class="ms-[14px]">
                <div class="flex items-center">
                    <h3 class="font-medium text-[20px] text-[#171C26]">{{ item.title }}</h3>
                    <span class="ms-[16px] text-[12px] text-[#464F60] font-normal">{{ item.time }}</span>
                </div>
                <p class="mt-[16px] text-[14px] text-[#464F60] font-normal">{{ item.message }}</p>
            </div>
        </div>
        <div class="flex items-center">
            <span
                v-if="!item.read"
                class="flex items-center bg-[#E1FCEF] text-[#14804A] text-[12px] font-medium rounded-[4px] py-[1px] px-[8px]"
            >
                <span class="bg-[#38A06C] rounded-[2px] me-[6px] h-[6px] w-[6px] block">&nbsp;</span>Unread
            </span>
        </div>
        <!-- Right: Actions -->
        <div class="flex items-center">
            <div class="relative" ref="dropdownRef">
                <button @click="toggleMenu(index)" class="cursor-pointer h-[24px] w-[24] p-[4px] hover:bg-[#EDEDFC] rounded-[4px]" :class="menuOpen ? 'bg-[#EDEDFC]' : ''">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] text-gray-400" viewBox="0 0 20 20" fill="currentColor">
                        <circle cx="10" cy="4" r="2"/>
                        <circle cx="10" cy="10" r="2"/>
                        <circle cx="10" cy="16" r="2"/>
                    </svg>
                </button>
                <!-- Dropdown -->
                <div
                    v-if="menuOpen"
                    class="absolute right-0 mt-1 w-[124px] h-[102px] px-[8px] py-[6px] bg-white border border-gray-200 rounded-[6px] z-10"
                    style="box-shadow: 0px 5px 15px 0px rgba(0,0,0,0.08), 0px 15px 35px -5px rgba(17,24,38,0.15), 0px 0px 0px 1px rgba(152,161,178,0.1);"
                >
                    <button class="block cursor-pointer w-full h-[28px] text-left px-[10px] py-[4px] text-[14px] font-medium text-[#464F60]" @click="select">Select</button>
                    <button class="block cursor-pointer w-full h-[28px] text-left px-[10px] py-[4px] text-[14px] font-medium text-[#464F60]" @click="markAsRead">Mark as read</button>
                    <button class="block cursor-pointer w-full h-[28px] text-left px-[10px] py-[4px] text-[14px] font-medium text-[#D1293D]" @click="showDeleteItemModal">Delete</button>
                </div>
            </div>
        </div>
    </div>
    <delete-modal :isOpen="showDeleteModal" @cancel="handleCancel" @confirm="deleteItem"></delete-modal>
    <modal :isOpen="showModal" @cancel="showModal = false" :item="item" @view="handleItemView"></modal>
</template>
<script setup>
import { ref , onMounted, onBeforeUnmount } from 'vue';
import deleteModal from './delete-modal.vue';
import modal from './modal.vue';

const props = defineProps({
    item: {
        type: Object,
        default: {
            icon: '',
            title: '',
            message: '',
            time: '',
            read: false,
        }
    },
})
const emit = defineEmits(['delete', 'selected', 'mark-as-read'])
const dropdownRef = ref(null);
const menuOpen = ref(false);
const showModal = ref(false);
const showDeleteModal = ref(false);

const toggleMenu = () => {
    menuOpen.value = !menuOpen.value;
};

const select = () => {
    menuOpen.value = false;
    showModal.value = true;
    emit('selected', props.item);
};

const markAsRead = () => {
    menuOpen.value = false;
    emit('mark-as-read', props.item)
};

const showDeleteItemModal = () => {
    menuOpen.value = false;
    showDeleteModal.value = true;
};
const handleCancel = ()=>{
    showDeleteModal.value = false;
}
const deleteItem = ()=>{
    showDeleteModal.value = false;
    emit('delete', props.item);
}
const handleItemView = ()=>{

}
const handleClickOutside = (event) => {
    // if click is outside dropdown, close it
    if (dropdownRef.value && !dropdownRef.value.contains(event.target)) {
            menuOpen.value = false;
    }
};
// add event listener when component mounts
onMounted(() => {
  document.addEventListener("click", handleClickOutside);
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleClickOutside);
});
</script>