<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Romantis — Cerita Cinta Kita</title>
  <meta name="description" content="Sebuah halaman web bertema romantis: elegan, lembut, dan penuh nuansa cinta." />

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg-start:#fff1f5; /* pink-50 */
      --bg-end:#ffe4e6;   /* rose-100 */
      --ink:#2b1b1d;      /* deep cocoa */
      --muted:#6b4c4f;    /* soft mocha */
      --accent:#f43f5e;   /* rose-500 */
      --accent-2:#fb7185; /* rose-400 */
      --card:#ffffff; 
      --ring:#fecdd3;     /* rose-200 */
      --shadow: 0 20px 40px rgba(244,63,94,.15);
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; color:var(--ink); 
      font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Cantarell,'Helvetica Neue','Noto Sans',sans-serif;
      background: radial-gradient(1200px 800px at 80% -10%, #ffe0e7 0%, rgba(255,224,231,0) 50%),
                  radial-gradient(1000px 700px at -10% 20%, #ffd9e1 0%, rgba(255,217,225,0) 55%),
                  linear-gradient(180deg, var(--bg-start), var(--bg-end));
      scroll-behavior:smooth;
    }

    /* NAV */
    .nav{
      position:sticky; top:0; z-index:50;
      backdrop-filter:saturate(140%) blur(8px);
      background:rgba(255, 240, 244, .7);
      border-bottom:1px solid var(--ring);
    }
    .nav-inner{max-width:1100px;margin:auto;display:flex;align-items:center;justify-content:space-between;padding:12px 20px}
    .brand{display:flex;align-items:center;gap:10px;font-weight:700;letter-spacing:.5px}
    .brand .logo{width:28px;height:28px;display:inline-grid;place-items:center;border-radius:999px;background:linear-gradient(135deg,var(--accent),var(--accent-2));color:#fff;box-shadow:0 6px 16px rgba(244,63,94,.4)}
    .menu{display:flex;gap:18px}
    .menu a{padding:8px 10px;border-radius:999px;text-decoration:none;color:var(--muted);font-weight:600;opacity:.9}
    .menu a:hover{background:#ffffffaa;color:var(--ink)}

    /* HERO */
    .hero{position:relative;overflow:hidden}
    .hero-inner{max-width:1100px;margin:auto;padding:90px 22px 70px;display:grid;grid-template-columns:1.2fr 1fr;gap:32px;align-items:center}
    .tag{display:inline-block;padding:6px 12px;border:1px solid var(--ring);border-radius:999px;font-size:12px;color:var(--muted);background:#fff;box-shadow:var(--shadow)}
    h1{font-family:'Playfair Display',serif;font-weight:700;font-size:54px;line-height:1.05;margin:16px 0 12px}
    .subtitle{font-size:18px;color:var(--muted)}
    .cta{display:flex;gap:12px;margin-top:22px}
    .btn{appearance:none;border:0;border-radius:999px;padding:12px 18px;font-weight:700;cursor:pointer;box-shadow:var(--shadow)}
    .btn-primary{background:linear-gradient(135deg,var(--accent),var(--accent-2));color:#fff}
    .btn-ghost{background:#fff;color:var(--accent);border:1px solid var(--ring)}

    .card{
      background:var(--card);border-radius:22px;box-shadow:var(--shadow);
      border:1px solid var(--ring);padding:20px
    }

    /* FLOATER HEARTS */
    .hearts{position:absolute;inset:0;overflow:hidden;pointer-events:none}
    .heart{position:absolute;width:18px;height:18px;background:linear-gradient(135deg,var(--accent),var(--accent-2));transform:rotate(45deg);opacity:.18;animation:float 12s linear infinite}
    .heart:before,.heart:after{content:"";position:absolute;width:18px;height:18px;background:inherit;border-radius:50%}
    .heart:before{left:-9px}
    .heart:after{top:-9px}
    @keyframes float{0%{transform:translateY(0) rotate(45deg)}100%{transform:translateY(-120vh) rotate(45deg)}}

    /* SECTIONS */
    section{padding:70px 22px}
    .container{max-width:1100px;margin:auto}
    .section-title{font-family:'Playfair Display',serif;font-size:38px;margin:0 0 14px}
    .section-sub{color:var(--muted);margin-bottom:28px}

    /* STORY */
    .story{display:grid;grid-template-columns:1fr 1fr;gap:22px}
    .story p{margin:0}

    /* QUOTES */
    .quotes{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .quote{font-style:italic;border-left:4px solid var(--accent);padding:16px 16px 16px 14px;background:#fff;border-radius:16px;box-shadow:var(--shadow)}

    /* GALLERY */
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .gallery figure{margin:0;position:relative;overflow:hidden;border-radius:18px;border:1px solid var(--ring);box-shadow:var(--shadow)}
    .gallery img{display:block;width:100%;aspect-ratio:4/3;object-fit:cover;transition:transform .5s ease}
    .gallery figure:hover img{transform:scale(1.06)}

    /* LETTER */
    .letter{display:grid;grid-template-columns:1.1fr .9fr;gap:22px;align-items:start}
    .letter form{display:grid;gap:12px}
    input, textarea{
      font:inherit;padding:12px 14px;border-radius:14px;border:1px solid var(--ring);background:#fff
    }
    textarea{min-height:140px;resize:vertical}
    .note{font-size:12px;color:var(--muted)}

    /* FOOTER */
    footer{padding:36px 22px 70px;color:#67484b}
    .foot{max-width:1100px;margin:auto;display:flex;justify-content:space-between;align-items:center;gap:16px;border-top:1px dashed var(--ring);padding-top:18px}

    /* RESPONSIVE */
    @media (max-width: 980px){
      .hero-inner{grid-template-columns:1fr}
      .story, .quotes{grid-template-columns:1fr}
      .gallery{grid-template-columns:repeat(2,1fr)}
      .letter{grid-template-columns:1fr}
    }
    @media (max-width: 560px){
      .gallery{grid-template-columns:1fr}
      h1{font-size:40px}
    }
  </style>
</head>
<body>
  <!-- NAVBAR -->
  <nav class="nav">
    <div class="nav-inner">
      <div class="brand"><span class="logo">❤</span> Romantis</div>
      <div class="menu">
        <a href="#beranda">Beranda</a>
        <a href="#kisah">Kisah</a>
        <a href="#galeri">Galeri</a>
        <a href="#surat">Surat</a>
      </div>
    </div>
  </nav>

  <!-- HERO -->
  <header id="beranda" class="hero">
    <div aria-hidden="true" class="hearts" id="hearts"></div>
    <div class="hero-inner">
      <div>
        <span class="tag">Sejak 2025 — untuk selamanya</span>
        <h1>"Kamu adalah rumah dari setiap langkah pulangku."</h1>
        <p class="subtitle">Halaman kecil untuk merayakan kisah kita—hangat, sederhana, dan penuh kasih.</p>
        <div class="cta">
          <a class="btn btn-primary" href="#kisah">Baca Kisah Kita</a>
          <a class="btn btn-ghost" href="#surat">Tulis Surat Cinta</a>
        </div>
      </div>
      <div class="card">
        <h3 style="margin:0 0 8px;font-family:'Playfair Display',serif">Detail Kecil yang Berarti</h3>
        <ul style="margin:0;padding-left:18px;color:var(--muted)">
          <li>Tanggal pertama: 20 Agustus 2025</li>
          <li>Lagu favorit: "Penjaga Hati" — Nadhif Basalamah</li>
          <li>Janji sederhana: saling memilih, setiap hari</li>
        </ul>
      </div>
    </div>
  </header>

  <!-- STORY -->
  <section id="kisah">
    <div class="container">
      <h2 class="section-title">Kisah Kita</h2>
      <p class="section-sub">Setiap momen kecil bercerita. Ini beberapa potongan yang kita simpan baik-baik.</p>
      <div class="story">
        <div class="card">
          <h3 style="margin-top:0;font-family:'Playfair Display',serif">Awal Bertemu</h3>
          <p>Kita bertemu tanpa rencana, di tempat yang bahkan tak kita duga.</p>
        </div>
        <div class="card">
          <h3 style="margin-top:0;font-family:'Playfair Display',serif">Tumbuh Bersama</h3>
          <p>Kita belajar tentang sabar, menerima, juga tertawa di hari-hari yang melelahkan. Suaramu selalu berhasil menyederhanakan dunia.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- QUOTES -->
  <section>
    <div class="container">
      <h2 class="section-title">Kutipan Favorit</h2>
      <div class="quotes">
        <div class="quote">"Cinta bukan tentang seberapa lama, tapi seberapa tulus memilih yang sama setiap hari."</div>
        <div class="quote">"Rumah adalah nama lain dari orang yang membuatmu tenang."</div>
        <div class="quote">"Kita mungkin tidak sempurna, tapi kita saling melengkapi."</div>
      </div>
    </div>
  </section>

  <!-- GALLERY -->
  <section id="galeri">
    <div class="container">
      <h2 class="section-title">Galeri Kenangan</h2>
      <p class="section-sub">Ganti gambar di bawah dengan foto-foto kalian (klik untuk memperbesar).</p>
      <div class="gallery" id="gallery">
        <figure><img src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?q=80&w=1200&auto=format&fit=crop" alt="Kenangan 1"/></figure>
        <figure><img src="https://images.unsplash.com/photo-1516979187457-637abb4f9353?q=80&w=1200&auto=format&fit=crop" alt="Kenangan 2"/></figure>
        <figure><img src="https://images.unsplash.com/photo-1487412912498-0447578fcca8?q=80&w=1200&auto=format&fit=crop" alt="Kenangan 3"/></figure>
        <figure><img src="https://images.unsplash.com/photo-1496284777879-ce0bbd36ba19?q=80&w=1200&auto=format&fit=crop" alt="Kenangan 4"/></figure>
        <figure><img src="https://images.unsplash.com/photo-1460364157752-926555421a7e?q=80&w=1200&auto=format&fit=crop" alt="Kenangan 5"/></figure>
        <figure><img src="https://images.unsplash.com/photo-1470137430626-983a37b8ea46?q=80&w=1200&auto=format&fit=crop" alt="Kenangan 6"/></figure>
      </div>
    </div>
  </section>

  <!-- LETTER -->
  <section id="surat">
    <div class="container">
      <h2 class="section-title">Tulis Surat Cinta</h2>
      <p class="section-sub">Kirimkan pesan manismu—pendek saja tak apa, yang penting dari hati.</p>
      <div class="letter">
        <div class="card">
          <form id="loveForm">
            <input type="text" id="name" placeholder="Namamu" required />
            <input type="email" id="email" placeholder="Email penerima (opsional)" />
            <textarea id="message" placeholder="Tuliskan isi surat..." required></textarea>
            <div class="note">Dengan menekan kirim, aplikasi akan membuka email klien default atau menyalin suratmu.</div>
            <div style="display:flex;gap:10px;flex-wrap:wrap">
              <button type="submit" class="btn btn-primary">Kirim</button>
              <button type="button" id="copyBtn" class="btn btn-ghost">Salin Surat</button>
            </div>
          </form>
        </div>
        <div class="card">
          <h3 style="margin-top:0;font-family:'Playfair Display',serif">Tips Isi Surat</h3>
          <ol style="margin:0;padding-left:18px;color:var(--muted)">
            <li>Ceritakan momen kecil yang tak terlupa.</li>
            <li>Sebutkan 3 hal yang kamu syukuri darinya.</li>
            <li>Janji sederhana untuk esok hari.</li>
          </ol>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="foot">
      <div>© <span id="year"></span> Romantis — Dibuat dengan ❤</div>
      <a href="#beranda" style="text-decoration:none;font-weight:700;color:var(--accent)">Kembali ke atas ↑</a>
    </div>
  </footer>

  <!-- LIGHTBOX & HEARTS SCRIPT -->
  <script>
    // Floating hearts generator
    (function hearts(){
      const wrap = document.getElementById('hearts');
      const make = () => {
        const h = document.createElement('span');
        h.className = 'heart';
        h.style.left = Math.random()*100 + 'vw';
        h.style.bottom = '-30px';
        h.style.width = h.style.height = (12 + Math.random()*16) + 'px';
        h.style.opacity = 0.12 + Math.random()*0.2;
        h.style.animationDuration = (8 + Math.random()*8) + 's';
        wrap.appendChild(h);
        setTimeout(()=>h.remove(), 15000);
      };
      for(let i=0;i<16;i++) setTimeout(make, i*500);
      setInterval(make, 900);
    })();

    // Simple lightbox
    (function lightbox(){
      const g = document.getElementById('gallery');
      if(!g) return;
      const overlay = document.createElement('div');
      overlay.style.position='fixed';
      overlay.style.inset='0';
      overlay.style.background='rgba(0,0,0,.6)';
      overlay.style.display='none';
      overlay.style.alignItems='center';
      overlay.style.justifyContent='center';
      overlay.style.zIndex='60';
      overlay.addEventListener('click',()=>overlay.style.display='none');
      const img = document.createElement('img');
      img.style.maxWidth='92vw';
      img.style.maxHeight='86vh';
      img.style.borderRadius='18px';
      img.style.boxShadow='0 30px 60px rgba(0,0,0,.4)';
      overlay.appendChild(img);
      document.body.appendChild(overlay);
      g.querySelectorAll('img').forEach(el=>{
        el.style.cursor='zoom-in';
        el.addEventListener('click',()=>{
          img.src = el.src; overlay.style.display='flex';
        });
      });
    })();

    // Love letter form
    document.getElementById('loveForm').addEventListener('submit', function(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('message').value.trim();
      const subject = encodeURIComponent('Surat Cinta dari ' + (name || 'Aku'));
      const body = encodeURIComponent(msg + '\n\n— ' + (name || 'Aku'));
      if(email){
        window.location.href = `mailto:${email}?subject=${subject}&body=${body}`;
      }else{
        navigator.clipboard.writeText(msg + "\n\n— " + (name || 'Aku'))
          .then(()=> alert('Suratmu disalin ke clipboard. Tempel di chat favoritmu!'))
          .catch(()=> alert('Tidak bisa menyalin otomatis. Silakan salin manual.'));
      }
    });

    document.getElementById('copyBtn').addEventListener('click', ()=>{
      const msg = document.getElementById('message').value.trim();
      const name = document.getElementById('name').value.trim();
      const text = msg ? (msg + "\n\n— " + (name || 'Aku')) : 'Terima kasih sudah singgah di hatiku.';
      navigator.clipboard.writeText(text).then(()=>alert('Disalin!')); 
    });

    // Year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
