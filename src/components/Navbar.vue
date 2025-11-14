<template>
  <nav class="w-full bg-white px-10 py-4 flex items-center justify-between border-b">
    
    <!-- Logo + Text -->
    <div class="flex items-center gap-4">
      <img src="/logo.png" class="w-16 h-16 rounded-lg object-cover" />

      <div class="leading-tight">
        <h1 class="text-sm font-semibold text-[#1b1f2a]">
          Galeri RupaKarya Balikpapan
        </h1>
        <p class="text-[12px] text-gray-500">Local Business Platform</p>
      </div>
    </div>

    <!-- Menu -->
    <ul class="flex items-center gap-12 text-[15px] font-medium">
      <li>
        <router-link :class="linkClass('/')" to="/">Beranda</router-link>
      </li>
      <li><a class="hover:text-blue-600">Produk</a></li>
      <li><a class="hover:text-blue-600">Kategori</a></li>
      <li><a class="hover:text-blue-600">Tentang Kami</a></li>
      <li>
        <router-link :class="linkClass('/contact')" to="/contact">Kontak</router-link>
      </li>
    </ul>

  </nav>
</template>

<script>
export default {
  methods: {
    linkClass(path) {
      return this.$route.path === path
        ? "text-blue-600"
        : "text-gray-600 hover:text-blue-600";
    }
  }
};
</script>
