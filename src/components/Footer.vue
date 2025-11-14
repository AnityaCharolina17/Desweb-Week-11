<template>
  <footer class="bg-[#0f182e] text-white mt-20 pt-20 pb-10">
    <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-12 px-10">

      <!-- Kolom 1 -->
      <div>
        <div class="flex items-center gap-3 mb-4">
          <img src="/logo.png" class="w-10" />
          <div>
            <h2 class="text-lg font-semibold">Galeri RupaKarya Balikpapan</h2>
            <p class="text-sm text-gray-400">Local Business Platform</p>
          </div>
        </div>
        <p class="text-gray-400 leading-relaxed">
          Platform digital yang menghubungkan produk-produk berkualitas dari UMKM lokal
          Balikpapan dengan pelanggan di seluruh Indonesia.
        </p>

        <div class="flex gap-3 mt-5">
          <div class="p-3 bg-gray-700 rounded-lg cursor-pointer">📘</div>
          <div class="p-3 bg-gray-700 rounded-lg cursor-pointer">📸</div>
        </div>
      </div>

      <!-- Kolom 2 -->
      <div>
        <h3 class="font-semibold mb-4">Navigasi</h3>
        <ul class="space-y-2 text-gray-300">
          <li>Beranda</li>
          <li>Produk</li>
          <li>Kategori</li>
          <li>Tentang Kami</li>
          <li><router-link to="/contact">Kontak</router-link></li>
        </ul>
      </div>

      <!-- Kolom 3 -->
      <div>
        <h3 class="font-semibold mb-4">Kontak</h3>
        <p class="text-gray-300">📍 Jl. Giri Rejo II, Balikpapan</p>
        <p class="mt-3 text-gray-300">📞 +62 812 6351 4671</p>
        <p class="mt-1 text-gray-300">📧 info@umkmbalikpapan.id</p>
      </div>

    </div>

    <p class="text-center text-gray-500 text-sm mt-16">
      © 2025 Galeri RupaKarya Balikpapan. All rights reserved.
    </p>
  </footer>
</template>
