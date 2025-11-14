<template>
  <nav class="w-full bg-[#ffd2d8] text-[#333] shadow-sm">
    <div class="max-w-6xl mx-auto flex justify-between items-center py-4 px-4">
      
      <!-- Logo -->
      <h1 class="text-xl font-semibold text-[#d86478]">MINDMATE</h1>

      <!-- Menu -->
      <ul class="hidden md:flex gap-8 font-medium">
        <li><router-link to="/" class="hover:text-[#d86478]">Home</router-link></li>
        <li><router-link to="/about">About Us</router-link></li>
        <li><router-link to="/features">Features</router-link></li>
        <li><router-link to="/articles">Article</router-link></li>
        <li><router-link to="/contact">Contact</router-link></li>
      </ul>

      <button class="hidden md:block bg-white px-4 py-1 rounded-md border">
        Login
      </button>
    </div>
  </nav>
</template>