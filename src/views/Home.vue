<template>
  <div>

    <Navbar />

  <!-- HERO -->
<section class="relative h-[480px] bg-[url('/hero.png')] bg-cover bg-center bg-no-repeat flex items-center px-20">

  <!-- Overlay -->
  <div class="absolute inset-0 bg-[#0f162c]/65"></div>

  <!-- CONTENT -->
  <div class="relative text-white max-w-2xl">

    <!-- TITLE -->
    <h1 class="text-[48px] font-semibold leading-tight">
      Galeri RupaKarya Balikpapan
    </h1>

    <!-- SUBTITLE -->
    <p class="mt-4 text-[18px] opacity-90 leading-relaxed">
      Menghubungkan produk lokal berkualitas dengan pelanggan di seluruh Indonesia
      melalui platform yang terintegrasi dan mudah digunakan.
    </p>

    <!-- SEARCH -->
    <div class="relative mt-6 w-[280px]">
      <input
        type="text"
        placeholder="Cari produk..."
        class="w-full px-4 py-2 rounded-lg text-white-900 shadow"
      />
      <button class="absolute right-2 top-1.5">
        🔍
      </button>
    </div>

    <!-- BUTTONS -->
    <div class="flex gap-6 mt-7">
      <button class="bg-white text-gray-900 px-7 py-3 rounded-lg font-medium shadow-md">
        Jelajahi Produk →
      </button>

      <button class="bg-white text-gray-900 px-7 py-3 rounded-lg font-medium shadow-md">
        Pelajari Lebih Lanjut →
      </button>
    </div>
  </div>

</section>


    <!-- OVERVIEW -->
    <section class="max-w-7xl mx-auto py-16 px-10">
      <h2 class="text-xl font-semibold mb-2">Mengapa Memilih Kami</h2>
      <p class="text-gray-600 max-w-2xl mb-10">
        Platform terpercaya yang menghubungkan UMKM lokal dengan pasar yang lebih luas.
      </p>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

        <OverviewCard>
          <template #icon>✔️</template>
          <template #title>Terverifikasi</template>
          <template #text>
            Semua UMKM mitra telah melalui proses verifikasi kualitas.
          </template>
        </OverviewCard>

        <OverviewCard>
          <template #icon>🎯</template>
          <template #title>Jangkauan Luas</template>
          <template #text>
            Produk lokal dapat menjangkau pasar nasional dengan lebih mudah.
          </template>
        </OverviewCard>

        <OverviewCard>
          <template #icon>👥</template>
          <template #title>Komunitas Kuat</template>
          <template #text>
            Bergabung dengan komunitas UMKM yang saling mendukung.
          </template>
        </OverviewCard>

      </div>
    </section>

    <!-- PRODUK UNGGULAN -->
    <section class="max-w-7xl mx-auto px-10 mb-20">
      <h2 class="text-xl font-semibold mb-2">Produk Unggulan</h2>
      <p class="text-gray-600 mb-10">
        Temukan produk-produk terbaik dari UMKM lokal Balikpapan.
      </p>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

        <!-- Card 1 -->
        <div class="bg-white rounded-xl border overflow-hidden shadow">
          <img src="/produk1.png" class="w-full h-60 object-cover" />
          <div class="p-5">
            <p class="text-xs text-gray-500">KERAJINAN</p>
            <h3 class="font-semibold text-lg">Kain Batik Khas Kalimantan</h3>
            <p class="text-gray-500 text-sm">Batik Borneo Asri</p>
            <p class="mt-3 font-semibold">Rp 250.000</p>
          </div>
        </div>

        <!-- Card 2 -->
        <div class="bg-white rounded-xl border overflow-hidden shadow">
          <img src="/produk2.png" class="w-full h-60 object-cover" />
          <div class="p-5">
            <p class="text-xs text-gray-500">MAKANAN</p>
            <h3 class="font-semibold text-lg">Kue Kering Tradisional</h3>
            <p class="text-gray-500 text-sm">Dapur Mama Sari</p>
            <p class="mt-3 font-semibold">Rp 75.000</p>
          </div>
        </div>

        <!-- Card 3 -->
        <div class="bg-white rounded-xl border overflow-hidden shadow">
          <img src="/produk3.png" class="w-full h-60 object-cover" />
          <div class="p-5">
            <p class="text-xs text-gray-500">FASHION</p>
            <h3 class="font-semibold text-lg">Tas Anyaman Rotan</h3>
            <p class="text-gray-500 text-sm">Rotan Kreasi</p>
            <p class="mt-3 font-semibold">Rp 180.000</p>
          </div>
        </div>

      </div>
    </section>

    <!-- CTA -->
    <section class="bg-[#0f182e] text-white text-center py-20 px-10">
      <h2 class="text-lg font-medium">Bergabung Bersama Kami</h2>
      <p class="mt-3 max-w-2xl mx-auto leading-relaxed">
        Daftarkan UMKM Anda dan raih peluang bisnis yang lebih luas.
      </p>

      <div class="flex justify-center gap-6 mt-10">
        <button class="bg-white text-gray-900 px-8 py-3 rounded-lg font-semibold">
          Daftar Sekarang 
        </button>
        <button class="bg-white text-gray-900 px-8 py-3 rounded-lg font-semibold">
          Pelajari Lebih Lanjut
        </button>
      </div>
    </section>

    <Footer />

  </div>
</template>

<script>
import Navbar from '../components/Navbar.vue'
import Footer from '../components/Footer.vue'
import OverviewCard from '../components/OverviewCard.vue'

export default {
  components: { Navbar, Footer, OverviewCard }
}
</script>
