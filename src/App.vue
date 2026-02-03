<script setup>
import ProfileCard from './components/ProfileCard.vue';

</script>

<template>
  <div class="flex flex-wrap md:flex-row items-center justify-center gap-8 min-h-screen bg-linear-to-br from-amber-400 via-orange-400 to-orange-600 p-10">
    <ProfileCard 
      background="./src/assets/background01.jpg"
      profileimg="./src/assets/profile01.jpg"
      name="Kittihengcharoen Chaemprasert"
      subheading="Dev 19 BKK"
      followers="185"
      following="175"
      projects="190"
      facebook="https://facebook.com"
      instagram="https://instagram.com"
      linkedin="https://linkedin.com"
    />
    
    <ProfileCard 
      background="./src/assets/background02.jpg"
      profileimg="./src/assets/profile02.jpg"
      name="Papan Boonyakijmaitree"
      subheading="Student 19 BKK"
      followers="443"
      following="421"
      projects="19"
      facebook="https://facebook.com"
      instagram="https://instagram.com"
      linkedin="https://linkedin.com"
    />

    <ProfileCard 
      background="./src/assets/background03.jpg"
      profileimg="./src/assets/profile03.jpg"
      name="Chayanon Maksakarn"
      subheading="UxUi Design 19 TH"
      followers="477"
      following="450"
      projects="20"
      facebook="https://facebook.com"
      instagram="https://instagram.com"
      linkedin="https://linkedin.com"
    />
  </div>
</template>

<style scoped></style>
