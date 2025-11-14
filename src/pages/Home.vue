<script setup>
import bungaotak from '../assets/bunga-otak.png'
</script>
<template>
  <div class="bg-[#ffe9ec]">

    <!-- HERO -->
    <section class="max-w-6xl mx-auto px-4 py-16 grid md:grid-cols-2 gap-8">
      <div>
        <h1 class="text-4xl font-bold text-[#d86478] leading-snug mb-4">
          Mindmate  
          <br />
          Teman Digital untuk Kesehatan Mentalmu
        </h1>
        <p class="text-gray-700">
          Mindmate adalah aplikasi untuk membantu memantau suasana hati,
          refleksi diri, dan menyediakan tips sehat mental yang mudah dipahami.
        </p>
      </div>

      <img :src="bungaotak" class="w-full" />
    </section>

    <!-- overview -->
    <section class="max-w-4xl mx-auto px-4 py-12 bg-white rounded-xl shadow-md">
      <h2 class="text-2xl font-semibold mb-4 text-[#d86478]">Apa itu Mindmate?</h2>
      <p>
        Mindmate dirancang sebagai aplikasi pendamping harian untuk mengecek kondisi 
        emosional, melakukan journaling, dan memahami pola mood pengguna.
      </p>
    </section>

    <!-- FITUR -->
    <section class="max-w-6xl mx-auto px-4 py-16">
      <h2 class="text-3xl font-bold text-center text-[#d86478] mb-10">
        Temukan Fitur yang Membantumu Lebih Bahagia
      </h2>

      <div class="space-y-4">
        <div class="p-4 bg-white shadow rounded-lg flex justify-between">
          <span>Mood Journal</span>
          <button class="text-[#d86478]">Read</button>
        </div>

        <div class="p-4 bg-white shadow rounded-lg flex justify-between">
          <span>Refleksi Diri</span>
          <button class="text-[#d86478]">Read</button>
        </div>

        <div class="p-4 bg-white shadow rounded-lg flex justify-between">
          <span>Mood Tracker</span>
          <button class="text-[#d86478]">Read</button>
        </div>

        <div class="p-4 bg-white shadow rounded-lg flex justify-between">
          <span>Quotes Positif</span>
          <button class="text-[#d86478]">Read</button>
        </div>
      </div>
    </section>
  </div>
</template>