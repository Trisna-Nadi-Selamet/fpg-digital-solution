<!-- <script setup>
import { computed, ref } from 'vue';
import logo from './assets/fpg-logo.png';

const whatsappNumber = '6281234567890';
const menuOpen = ref(false);
const activeCategory = ref('Semua');

const services = [
  {
    title: 'Website UMKM',
    category: 'Website',
    description: 'Website profesional untuk memperkenalkan bisnis, produk, layanan dan lokasi usaha.',
    price: 'Mulai Rp750K',
    tags: ['Responsive', 'SEO Basic', 'WhatsApp'],
    accent: 'blue',
  },
  {
    title: 'Landing Page',
    category: 'Website',
    description: 'Halaman promosi yang fokus pada penjualan, campaign, produk atau jasa.',
    price: 'Mulai Rp500K',
    tags: ['Fast', 'Mobile First', 'CTA'],
    accent: 'cyan',
  },
  {
    title: 'Sistem Kasir',
    category: 'Aplikasi',
    description: 'Aplikasi kasir dan stok sederhana untuk membantu pencatatan transaksi usaha.',
    price: 'Mulai Rp1.5JT',
    tags: ['POS', 'Stok', 'Laporan'],
    accent: 'violet',
  },
  {
    title: 'Aplikasi Custom',
    category: 'Aplikasi',
    description: 'Sistem sesuai alur kerja bisnis, mulai dari dashboard sampai laporan.',
    price: 'Diskusi',
    tags: ['Custom', 'Dashboard', 'API'],
    accent: 'blue',
  },
  {
    title: 'Sistem Organisasi',
    category: 'Organisasi',
    description: 'Website dan sistem informasi untuk Karang Taruna, komunitas dan organisasi.',
    price: 'Mulai Rp1JT',
    tags: ['Data', 'Informasi', 'Admin'],
    accent: 'orange',
  },
  {
    title: 'Website Personal',
    category: 'Personal',
    description: 'Portfolio, CV online dan personal branding yang terlihat profesional.',
    price: 'Mulai Rp450K',
    tags: ['Portfolio', 'CV', 'Responsive'],
    accent: 'cyan',
  },
];

const categories = ['Semua', 'Website', 'Aplikasi', 'Organisasi', 'Personal'];

const filteredServices = computed(() => {
  if (activeCategory.value === 'Semua') return services;
  return services.filter((item) => item.category === activeCategory.value);
});

const demoUrl = (title) => `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(`Halo FPG Digital Solution, saya ingin melihat demo untuk ${title}.`)}`;

const orderUrl = (title) => `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(`Halo FPG Digital Solution, saya ingin order ${title}. Mohon info paket dan estimasinya.`)}`;

const scrollTo = (id) => {
  menuOpen.value = false;
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
};

const currentPage = ref(1);

const itemsPerPage = 3;

const totalPages = computed(() => {
  return Math.ceil(filteredServices.value.length / itemsPerPage);
});

const paginatedServices = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;

  const end = start + itemsPerPage;

  return filteredServices.value.slice(start, end);
});
</script> -->

<script setup>
import { computed, ref } from 'vue';
import logo from './assets/fpg-logo.png';

const whatsappNumber = '6281294388977';

const menuOpen = ref(false);

const activeCategory = ref('Semua');

const currentPage = ref(1);

const itemsPerPage = 3;

const categories = ['Semua', 'Website', 'Aplikasi', 'Organisasi', 'Personal'];

const services = [
  {
    title: 'Website UMKM',
    category: 'Website',
    description: 'Website profesional untuk memperkenalkan bisnis, produk, layanan dan lokasi usaha.',
    price: 'Mulai Rp750K',
    tags: ['Responsive', 'SEO Basic', 'WhatsApp'],
    accent: 'blue',
  },

  {
    title: 'Landing Page',
    category: 'Website',
    description: 'Halaman promosi yang fokus pada penjualan, campaign, produk atau jasa.',
    price: 'Mulai Rp500K',
    tags: ['Fast', 'Mobile First', 'CTA'],
    accent: 'cyan',
  },

  {
    title: 'Company Profile',
    category: 'Website',
    description: 'Website profesional untuk perusahaan, usaha dan brand.',
    price: 'Mulai Rp1JT',
    tags: ['Company', 'Responsive', 'SEO'],
    accent: 'blue',
  },

  {
    title: 'Sistem Kasir',
    category: 'Aplikasi',
    description: 'Aplikasi kasir dan stok sederhana untuk membantu pencatatan transaksi usaha.',
    price: 'Mulai Rp1.5JT',
    tags: ['POS', 'Stok', 'Laporan'],
    accent: 'violet',
  },

  {
    title: 'Aplikasi Custom',
    category: 'Aplikasi',
    description: 'Sistem sesuai alur kerja bisnis, mulai dari dashboard sampai laporan.',
    price: 'Diskusi',
    tags: ['Custom', 'Dashboard', 'API'],
    accent: 'blue',
  },

  {
    title: 'Aplikasi Inventory',
    category: 'Aplikasi',
    description: 'Sistem pengelolaan stok barang dan laporan inventory.',
    price: 'Mulai Rp1.5JT',
    tags: ['Inventory', 'Stok', 'Laporan'],
    accent: 'cyan',
  },

  {
    title: 'Sistem Pendaftaran Lomba',
    category: 'Organisasi',
    description: 'Website sistem pendaftaran lomba 17 Agustus untuk masyarakat.',
    price: 'Mulai Rp.150.000,',
    demoUrl: 'https://lomba.fpg-digital-solution.my.id',
    orderUrl: 'https://wa.me/6281294388977',
    tags: ['Data', 'Informasi', 'Admin', 'Peserta'],
    accent: 'orange',
  },

  {
    title: 'Sistem Karang Taruna',
    category: 'Organisasi',
    description: 'Sistem pendataan anggota, kegiatan dan informasi organisasi.',
    price: 'Mulai Rp1JT',
    tags: ['Anggota', 'Kegiatan', 'Admin'],
    accent: 'orange',
  },

  {
    title: 'Website Personal',
    category: 'Personal',
    description: 'Portfolio, CV online dan personal branding yang terlihat profesional.',
    price: 'Mulai Rp450K',
    tags: ['Portfolio', 'CV', 'Responsive'],
    accent: 'cyan',
  },

  {
    title: 'CV Online',
    category: 'Personal',
    description: 'CV digital modern yang mudah dibagikan melalui link.',
    price: 'Mulai Rp350K',
    tags: ['CV', 'Portfolio', 'Link'],
    accent: 'blue',
  },
];

/*
|--------------------------------------------------------------------------
| FILTER CATEGORY
|--------------------------------------------------------------------------
*/

const filteredServices = computed(() => {
  if (activeCategory.value === 'Semua') {
    return services;
  }

  return services.filter((item) => item.category === activeCategory.value);
});

/*
|--------------------------------------------------------------------------
| TOTAL PAGE
|--------------------------------------------------------------------------
*/

const totalPages = computed(() => {
  return Math.ceil(filteredServices.value.length / itemsPerPage);
});

/*
|--------------------------------------------------------------------------
| DATA UNTUK PAGE AKTIF
|--------------------------------------------------------------------------
*/

const paginatedServices = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;

  const end = start + itemsPerPage;

  return filteredServices.value.slice(start, end);
});

/*
|--------------------------------------------------------------------------
| GANTI CATEGORY
|--------------------------------------------------------------------------
*/

function changeCategory(category) {
  activeCategory.value = category;

  // selalu kembali ke halaman 1
  currentPage.value = 1;
}

/*
|--------------------------------------------------------------------------
| GANTI PAGE
|--------------------------------------------------------------------------
*/

function changePage(page) {
  if (page < 1) return;

  if (page > totalPages.value) return;

  currentPage.value = page;

  // scroll kembali ke grid
  document.getElementById('services')?.scrollIntoView({
    behavior: 'smooth',
    block: 'start',
  });
}

/*
|--------------------------------------------------------------------------
| WHATSAPP
|--------------------------------------------------------------------------
*/

const demoUrl = (title) => {
  const message = `Halo FPG Digital Solution, saya ingin melihat demo untuk ${title}.`;

  return `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;
};

const orderUrl = (title) => {
  const message = `Halo FPG Digital Solution, saya ingin order ${title}. Mohon info paket dan estimasinya.`;

  return `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;
};

const consultationUrl = () => {
  const message = 'Halo FPG Digital Solution, saya ingin konsultasi project.';

  return `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;
};

const scrollTo = (id) => {
  menuOpen.value = false;

  document.getElementById(id)?.scrollIntoView({
    behavior: 'smooth',
  });
};
</script>

<template>
  <div class="site">
    <header class="navbar">
      <div class="container nav-inner">
        <button class="brand" @click="scrollTo('home')" aria-label="FPG Digital Solution">
          <img :src="logo" alt="FPG Digital Solution" style="width: 120px; height: 60px" />
        </button>

        <button class="menu-toggle" @click="menuOpen = !menuOpen" aria-label="Buka menu"><span></span><span></span><span></span></button>

        <nav :class="{ open: menuOpen }">
          <button @click="scrollTo('home')">Home</button>
          <button @click="scrollTo('services')">Layanan</button>
          <button @click="scrollTo('partners')">Partner</button>
          <button @click="scrollTo('about')">Tentang</button>
          <button class="nav-cta" @click="scrollTo('contact')">Konsultasi</button>
        </nav>
      </div>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="hero-glow glow-one"></div>
        <div class="hero-glow glow-two"></div>
        <div class="container hero-grid">
          <div class="hero-copy">
            <div class="eyebrow"><span></span> DIGITAL DEVELOPMENT PARTNER</div>
            <h1>Bangun <em>Digital</em> Untuk Bisnismu.</h1>
            <p class="hero-text">Kami membantu UMKM, organisasi dan personal membuat website, aplikasi dan sistem digital yang modern, responsive dan mudah digunakan.</p>
            <div class="hero-actions">
              <button class="btn primary" @click="scrollTo('services')">Lihat Layanan <span>→</span></button>
              <a class="btn ghost" :href="`https://wa.me/${whatsappNumber}`" target="_blank" rel="noreferrer"> Chat WhatsApp </a>
            </div>
            <div class="hero-proof">
              <div><strong>Custom</strong><small>Sesuai kebutuhan</small></div>
              <div><strong>Responsive</strong><small>Mobile & Desktop</small></div>
              <div><strong>Support</strong><small>Setelah launching</small></div>
              <div><strong>Free Maintenance</strong><small>Tiga Bulan Setelah launching</small></div>
            </div>
          </div>

          <div class="hero-visual">
            <div class="orbital orbital-a"></div>
            <div class="orbital orbital-b"></div>
            <div class="code-card">
              <div class="code-top"><span></span><span></span><span></span><b>FPG SYSTEM</b></div>
              <div class="code-line w-90"></div>
              <div class="code-line w-70"></div>
              <div class="code-line w-80"></div>
              <div class="code-line w-45"></div>
              <div class="dashboard-mini">
                <div class="mini-stat"><small>PROJECT</small><strong>24</strong></div>
                <div class="mini-stat"><small>CLIENT</small><strong>18</strong></div>
                <div class="mini-stat"><small>LIVE</small><strong>12</strong></div>
              </div>
              <div class="graph"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
            </div>
            <div class="floating-card card-a">⚡ <b>Fast</b><small>Performance</small></div>
            <div class="floating-card card-b">✓ <b>Custom</b><small>Development</small></div>
          </div>
        </div>
      </section>

      <section class="ticker">
        <div class="ticker-track">
          <span>WEBSITE</span><b>✦</b><span>WEB APP</span><b>✦</b><span>MOBILE APP</span><b>✦</b> <span>POS & INVENTORY</span><b>✦</b><span>DIGITAL SYSTEM</span><b>✦</b> <span>AUTOMATION SYSTEM</span><b>✦</b><span>GENERATE FILE APP </span
          ><b>✦</b><span>CONVERT APP</span><b>✦</b><span>ENGGINE APP</span><b>✦</b><span>E-COMERCE APP</span><b>✦</b><span>API</span><b>✦</b><span>SAP</span><b>✦</b><span>E-MAIL APP</span>
        </div>
      </section>

      <section id="services" class="section services">
        <div class="container">
          <div class="section-heading">
            <div>
              <div class="eyebrow dark"><span></span> OUR SERVICES</div>
              <h2>Solusi digital yang <em>dibuat</em> untuk kebutuhan nyata.</h2>
            </div>
            <p>Dari website sederhana sampai aplikasi custom, pilih layanan lalu lihat demo atau langsung order.</p>
          </div>

          <!-- <div class="filters">
            <button v-for="category in categories" :key="category" :class="{ active: activeCategory === category }" @click="activeCategory = category">{{ category }}</button>
          </div> -->
          <div class="filters">
            <button
              v-for="category in categories"
              :key="category"
              :class="{
                active: activeCategory === category,
              }"
              @click="changeCategory(category)"
            >
              {{ category }}
            </button>
          </div>

          <!-- <div class="service-grid">
            <article v-for="item in paginatedServices" :key="item.title" class="service-card">
              <div class="service-icon" :class="item.accent">
                <span v-if="item.category === 'Website'">◈</span>
                <span v-else-if="item.category === 'Aplikasi'">▣</span>
                <span v-else-if="item.category === 'Organisasi'">◎</span>
                <span v-else>◇</span>
              </div>
              <div class="service-category">{{ item.category }}</div>
              <h3>{{ item.title }}</h3>
              <p>{{ item.description }}</p>
              <div class="tags">
                <span v-for="tag in item.tags" :key="tag">{{ tag }}</span>
              </div>
              <div class="card-bottom">
                <strong>{{ item.price }}</strong>
                <div class="card-actions">
                  <a :href="demoUrl(item.title)" target="_blank" rel="noreferrer" class="demo">Demo ↗</a>
                  <a :href="orderUrl(item.title)" target="_blank" rel="noreferrer" class="order">Order →</a>
                </div>
              </div>
            </article>
          </div> -->

          <div class="service-grid">
            <article v-for="item in paginatedServices" :key="item.title" class="service-card">
              <div class="service-icon" :class="item.accent">
                <span> ◈ </span>
              </div>

              <div class="service-category">
                {{ item.category }}
              </div>

              <h3>
                {{ item.title }}
              </h3>

              <p>
                {{ item.description }}
              </p>

              <div class="tags">
                <span v-for="tag in item.tags" :key="tag">
                  {{ tag }}
                </span>
              </div>

              <div class="card-bottom">
                <strong>
                  {{ item.price }}
                </strong>

                <div class="card-actions">
                  <!-- <a :href="demoUrl(item.title)" target="_blank" rel="noreferrer" class="demo"> Demo ↗ </a> -->
                  <a :href="item.demoUrl" target="_blank" rel="noopener noreferrer" class="demo"> Demo ↗ </a>

                  <a :href="orderUrl(item.title)" target="_blank" rel="noreferrer" class="order"> Order → </a>
                </div>
              </div>
            </article>
          </div>

          <!-- PAGINATION -->
          <!-- <div class="pagination" v-if="totalPages > 1">
            <button class="page-arrow" :disabled="currentPage === 1" @click="currentPage--">←</button>

            <button v-for="page in totalPages" :key="page" :class="{ active: currentPage === page }" @click="currentPage = page">
              {{ page }}
            </button>

            <button class="page-arrow" :disabled="currentPage === totalPages" @click="currentPage++">→</button>
          </div> -->

          <!-- PAGINATION -->

          <div class="pagination" v-if="totalPages > 1">
            <button class="page-arrow" :disabled="currentPage === 1" @click="changePage(currentPage - 1)">←</button>

            <button
              v-for="page in totalPages"
              :key="page"
              :class="{
                active: currentPage === page,
              }"
              @click="changePage(page)"
            >
              {{ page }}
            </button>

            <button class="page-arrow" :disabled="currentPage === totalPages" @click="changePage(currentPage + 1)">→</button>
          </div>
        </div>
      </section>

      <section id="partners" class="partners section-dark">
        <div class="container">
          <div class="partner-heading">
            <div>
              <div class="eyebrow"><span></span> PARTNERS</div>
              <h2>Digital untuk siapa saja.</h2>
            </div>
            <p>Solusi bisa disesuaikan untuk usaha, komunitas, organisasi maupun kebutuhan personal.</p>
          </div>
        </div>

        <div class="partner-marquee">
          <div class="partner-track">
            <div class="partner-item"><span>UMKM</span><small>Usaha & Bisnis</small></div>
            <div class="partner-item"><span>KARANG TARUNA</span><small>Organisasi Pemuda</small></div>
            <div class="partner-item"><span>PERSONAL</span><small>Portfolio & Branding</small></div>
            <div class="partner-item"><span>KOMUNITAS</span><small>Community System</small></div>
            <div class="partner-item"><span>SEKOLAH</span><small>Education</small></div>
            <div class="partner-item"><span>UMKM</span><small>Usaha & Bisnis</small></div>
            <div class="partner-item"><span>KARANG TARUNA</span><small>Organisasi Pemuda</small></div>
            <div class="partner-item"><span>PERSONAL</span><small>Portfolio & Branding</small></div>
          </div>
        </div>
      </section>

      <section id="about" class="section about">
        <div class="container about-grid">
          <div class="about-panel">
            <!-- <div class="panel-number">Design</div> -->
            <div class="panel-shape"></div>
            <span>FPG</span>
            <strong>DIGITAL<br />SOLUTION</strong>
          </div>
          <div>
            <div class="eyebrow dark"><span></span> WHY FPG</div>
            <h2>Bukan sekadar dibuat, tapi <em>siap digunakan.</em></h2>
            <p class="about-text">FPG Digital Solution fokus membuat produk digital yang jelas alurnya, nyaman dipakai dan dapat berkembang bersama kebutuhan Anda.</p>
            <div class="benefits">
              <div>
                <b>01</b><span><strong>Desain modern</strong><small>Tampilan profesional dan responsive.</small></span>
              </div>
              <div>
                <b>02</b><span><strong>Teknologi tepat guna</strong><small>Teknologi dipilih berdasarkan kebutuhan.</small></span>
              </div>
              <div>
                <b>03</b><span><strong>Komunikasi langsung</strong><small>Konsultasi mudah melalui WhatsApp.</small></span>
              </div>
              <div>
                <b>04</b><span><strong>Harga Terjangkau</strong><small>Bisa dikomunikasikan melalui WhatsApp dan email</small></span>
              </div>
              <div>
                <b>05</b><span><strong>Free Maintenance</strong><small>Free Maintenance Tiga Bulan Setelah launching</small></span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="contact">
        <div class="container contact-box">
          <div>
            <div class="eyebrow"><span></span> START A PROJECT</div>
            <h2>Punya Ide Digital ? <em>Mari Wujudkan.</em></h2>
            <p>Ceritakan kebutuhan Anda. Kami bantu mulai dari konsep, desain sampai pengembangan.</p>
          </div>
          <a class="btn primary light" :href="`https://wa.me/${whatsappNumber}?text=${encodeURIComponent('Halo FPG Digital Solution, saya ingin konsultasi project.')}`" target="_blank" rel="noreferrer">
            Konsultasi via WhatsApp <span>↗</span>
          </a>
        </div>
      </section>
    </main>

    <footer>
      <div class="container footer-grid">
        <div class="footer-brand">
          <img :src="logo" alt="FPG Digital Solution" />
          <p>Digital development partner untuk bisnis, organisasi dan personal.</p>
        </div>
        <div>
          <h4>Navigasi</h4>
          <button @click="scrollTo('services')">Layanan</button>
          <button @click="scrollTo('partners')">Partner</button>
          <button @click="scrollTo('about')">Tentang</button>
        </div>
        <div>
          <h4>Kontak</h4>
          <a :href="`https://wa.me/${whatsappNumber}`" target="_blank" rel="noreferrer">WhatsApp</a>
          <a href="gmail:nadi.selamet@gmail.com">nadi.selamet@gmail.com</a>
          <span>Indonesia</span>
          <span>0812-9438-8977</span>
        </div>
        <div>
          <h4>Social & Marketplace</h4>
          <a href="#" @click.prevent>Instagram</a>
          <a href="#" @click.prevent>TikTok</a>
          <a href="#" @click.prevent>Facebook</a>
          <a href="#" @click.prevent>Shopee</a>
          <a href="#" @click.prevent>Youtube</a>
        </div>
      </div>
      <div class="container footer-bottom">
        <span>© {{ new Date().getFullYear() }} FPG Digital Solution. All rights reserved.</span>
        <!-- <span>Built with purpose.</span> -->
      </div>
    </footer>
  </div>
</template>
