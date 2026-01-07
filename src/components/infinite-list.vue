<template>
    <div
    ref="scrollContainer"
    class="h-[500px] w-[768px] overflow-y-auto space-y-2"
    >
    <list-item
        v-for="(notification, index) in items"
        :item="notification"
        :key="index"
        @mark-as-read="handleMarkAsRead"
        @delete="handleDelete"
    />
    </div>
</template>

<script setup>
import listItem from './list-item.vue';
import { ref } from 'vue';
import { useInfiniteScroll } from '@vueuse/core';

const scrollContainer = ref(null);
const items = ref([]);
const loading = ref(false);
const finished = ref(false);

// Simulate initial data
const initialData = [
    { id: 1, title: "Reddit", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/reddit.png", read: false },
    { id: 2, title: "Facebook", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/facebook.png", read: true },
    { id: 3, title: "Github", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/github.png", read: false },
    { id: 4, title: "Gmail", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/gmail.png", read: false },
    { id: 5, title: "Instagram", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/instagram.png", read: false },
    { id: 6, title: "Linkedin", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/linkedin.png", read: false },
    { id: 7, title: "Upwork", message: "Malesuada tellus tincidunt fringilla enim, id mauris.", time: "2mins ago", icon: "/icons/upwork.png", read: false },
];
items.value.push(...initialData);

// Infinite scroll setup
useInfiniteScroll(
    scrollContainer,
    async () => {
        if (loading.value || finished.value) return;

        loading.value = true;
        await new Promise(r => setTimeout(r, 300)); // simulate fetch

        const newItems = Array.from({ length: 7 }, (_, i) => {
            const index = Math.floor(Math.random() * 7);
            return {
            id: items.value.length + i + 1,
            title: ["Reddit", "Facebook", "Github", "Gmail", "Instagram", "Linkedin", "Upwork"][index],
            message: "Malesuada tellus tincidunt fringilla enim, id mauris.",
            time: `${i + 1} mins ago`,
            icon: [
                "/icons/reddit.png",
                "/icons/facebook.png",
                "/icons/github.png",
                "/icons/gmail.png",
                "/icons/instagram.png",
                "/icons/linkedin.png",
                "/icons/upwork.png",
            ][index],
            read: false,
            };
        });

        if (!newItems.length) finished.value = true;
        else items.value.push(...newItems);
        // else items.value = newItems;

        loading.value = false;
    },
    {
    distance: 10,
    canLoadMore: () => !finished.value,
    }
);

const handleDelete = (deletedItem) => {
    items.value = items.value.filter((el) => el.id !== deletedItem.id);
};

const handleMarkAsRead = (item) => {
    const idx = items.value.findIndex(el => el.id === item.id);
    if (idx !== -1) items.value[idx].read = true;
};
</script>
