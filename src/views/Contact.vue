<template>
  <div>

    <Navbar />

    <!-- HERO -->
    <section class="bg-[#0f182e] text-white py-24 px-16">
      <h1 class="text-4xl font-bold">Hubungi Kami</h1>
      <p class="mt-4 max-w-xl">
        Kami siap membantu menjawab pertanyaan Anda.
      </p>
    </section>

    <!-- KONTEN -->
    <section class="max-w-7xl mx-auto py-20 px-10 grid grid-cols-1 md:grid-cols-2 gap-16">

      <!-- INFORMASI -->
      <div>
        <h2 class="font-semibold text-lg mb-3">Informasi Kontak</h2>
        <p class="text-gray-600">
          Jika Anda memiliki pertanyaan atau ingin mendaftarkan UMKM Anda,
          silakan hubungi kami melalui informasi berikut.
        </p>

        <div class="mt-6 space-y-4 text-gray-700">
          <p>📍 Jl. Giri Rejo II, Balikpapan</p>
          <p>📞 +62 812 6351 4671</p>
          <p>📧 info@galerirupakarya.id</p>
          <p>⏰ Senin - Jumat, 08.00 - 17.00 WITA</p>
        </div>

        <iframe
          class="mt-8 w-full h-64 rounded-xl border"
          src="https://www.google.com/maps/embed?pb=!1m17!1m12!1m3!1d3989.0204556799786!2d116.87606247496534!3d-1.145863598843167!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m2!1m1!2zMcKwMDgnNDUuMSJTIDExNsKwNTInNDMuMSJF!5e0!3m2!1sid!2sid!4v1759501319100!5m2!1sid!2sid">
        </iframe>
      </div>

      <!-- FORM -->
      <div class="bg-[#f5f8fc] p-6 rounded-xl border">
        <h3 class="font-semibold text-lg mb-5">Kirim Pesan</h3>

        <form class="space-y-4">
          <input type="text" class="w-full p-3 rounded-lg border" placeholder="Nama Lengkap *" />
          <input type="email" class="w-full p-3 rounded-lg border" placeholder="Email *" />
          <input type="text" class="w-full p-3 rounded-lg border" placeholder="Nomor Telepon" />
          <input type="text" class="w-full p-3 rounded-lg border" placeholder="Subjek *" />
          <textarea class="w-full p-3 rounded-lg border h-32" placeholder="Pesan *"></textarea>

          <button class="w-full bg-[#0f182e] text-white p-3 rounded-lg">
            ✈ Kirim Pesan
          </button>
        </form>
      </div>
    </section>

    <Footer />

  </div>
</template>

<script>
import Navbar from '../components/Navbar.vue'
import Footer from '../components/Footer.vue'

export default {
  components: { Navbar, Footer }
}
</script>
