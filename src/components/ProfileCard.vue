<script setup>
defineProps([
    "profileimg",
    "background",
    "name",
    "subheading",
    "followers",
    "following",
    "projects",
    "facebook",  
    "instagram", 
    "linkedin"   
]);
</script>

<template>
    <div class="bg-white shadow-lg rounded-2xl min-[320px] overflow-hidden text-center transition-all duration-300 hover:-translate-y-2">
        <div class="relative min-h-32 bg-cover bg-center" :style="{ backgroundImage: `url(${background})` }">
            <img 
            :src="profileimg" alt="Profile Image" 
            class="inline-block w-32 h-32 rounded-full object-center 
            object-cover border-6 border-white absolute top-full left-1/2 transform -translate-1/2">
        </div>

        <div class="px-6 pt-20 pb-6">
            <h2 class="font-bold text-gray-800 text-2x1 mb-2">{{ name }}</h2>
            <h3 class="text-gray-600 text-lg">{{subheading}}</h3>
            <div class="flex justify-center gap-4 mt-4 text-sm text-orange-500 font-medium">
                <a :href="facebook" target="_blank" class="hover:scale-110 hover:underline transition-transform">Facebook</a>
                <a :href="instagram" target="_blank" class="hover:scale-110 hover:underline transition-transform">Instagram</a>
                <a :href="linkedin" target="_blank" class="hover:scale-110 hover:underline transition-transform">Linkedin</a>
            </div>
        </div>

        <div class="p-6 border-t border-gray-200 flex items-center justify-center gap-6 ">
            <div>
                <h4 class="text-gray-600 text-sm">Followers</h4>
                <p class="font-bold text-gray-800 text-2x1">{{ followers }}</p>
            </div>

            <div>
                <h4 class="text-gray-600 text-sm">following</h4>
                <p class="font-bold text-gray-800 text-2x1">{{ following }}</p>
            </div>

            <div>
                <h4 class="text-gray-600 text-sm">Project</h4>
                <p class="font-bold text-gray-800 text-2x1">{{ projects }}</p>
            </div>
        </div>
    </div>
</template>

<style scoped></style>