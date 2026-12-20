<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CBT SMPN 1 Cabangbungin</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Dukungan Rumus Matematika (KaTeX) -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js"></script>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen pb-20">

  <!-- 1. HALAMAN LOGIN -->
  <div id="view-login" class="max-w-md mx-auto mt-10 p-6 bg-white rounded-xl shadow-md">
    <h1 class="text-2xl font-bold text-center text-blue-700 mb-1">CBT Online</h1>
    <p class="text-center text-sm text-slate-500 mb-6">SMPN 1 Cabangbungin</p>

    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium mb-1">NIS / Nomor Peserta</label>
        <input id="inp-nis" type="text" placeholder="Contoh: 202784111" class="w-full p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
      </div>
      <div>
        <label class="block text-sm font-medium mb-1">Token Ujian</label>
        <input id="inp-token" type="text" placeholder="Masukkan Token" class="w-full p-3 border rounded-lg uppercase focus:outline-none focus:ring-2 focus:ring-blue-500">
      </div>
      <button onclick="mulaiUjian()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold p-3 rounded-lg transition">
        Mulai Ujian
      </button>
      <p id="login-msg" class="text-sm text-red-600 text-center font-medium"></p>
    </div>
  </div>

  <!-- 2. HALAMAN UJIAN -->
  <div id="view-ujian" class="hidden max-w-2xl mx-auto p-4">
    <!-- Header Sticky -->
    <div class="flex justify-between items-center bg-white p-3 rounded-lg shadow mb-4 sticky top-2 z-10">
      <div>
        <div class="text-xs text-slate-500">Soal <span id="nomor-aktif">1</span> / <span id="total-soal">0</span></div>
        <div id="nama-siswa-hdr" class="text-sm font-semibold truncate max-w-[150px]">Siswa</div>
      </div>
      <div class="text-right">
        <div class="text-xs text-red-500 font-semibold">Pelanggaran: <span id="jml-pelanggaran">0</span>/<span id="max-pelanggaran">3</span></div>
        <div id="timer" class="text-lg font-bold text-blue-700">60:00</div>
      </div>
    </div>

    <!-- Area Soal -->
    <div class="bg-white p-5 rounded-xl shadow mb-4">
      <div id="teks-soal" class="text-base md:text-lg mb-4 leading-relaxed"></div>
      <div id="gambar-soal" class="mb-4 flex justify-center"></div>
      <div id="wadah-opsi" class="space-y-3"></div>
    </div>

    <!-- Tombol Navigasi -->
    <div class="flex justify-between items-center gap-2">
      <button onclick="pindahSoal(-1)" class="px-4 py-2 bg-slate-300 hover:bg-slate-400 rounded-lg font-medium">← Sebelumnya</button>
      <button onclick="toggleRagu()" id="btn-ragu" class="px-4 py-2 bg-yellow-400 hover:bg-yellow-500 text-slate-900 rounded-lg font-medium">Ragu-ragu</button>
      <button onclick="pindahSoal(1)" id="btn-next" class="px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white rounded-lg font-medium">Berikutnya →</button>
    </div>

    <div class="mt-4 flex gap-2">
      <button onclick="toggleDaftarSoal()" class="flex-1 py-2 bg-white border border-slate-300 rounded-lg font-medium shadow-sm">
        Daftar Soal
      </button>
      <button onclick="konfirmasiSelesai()" class="flex-1 py-2 bg-green-600 hover:bg-green-700 text-white rounded-lg font-semibold shadow-sm">
        Selesai & Kirim
      </button>
    </div>

    <!-- Grid Daftar Soal (Hidden) -->
    <div id="panel-daftar" class="hidden mt-4 p-4 bg-white rounded-xl shadow">
      <div class="font-semibold mb-2 text-sm">Pilih Nomor Soal:</div>
      <div id="grid-soal" class="grid grid-cols-5 sm:grid-cols-8 gap-2"></div>
    </div>
  </div>

  <!-- 3. HALAMAN SELESAI -->
  <div id="view-selesai" class="hidden max-w-md mx-auto mt-10 p-6 bg-white rounded-xl shadow-md text-center">
    <div class="w-16 h-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-4 text-3xl">✓</div>
    <h2 class="text-2xl font-bold text-slate-800 mb-2">Ujian Selesai!</h2>
    <p class="text-sm text-slate-500 mb-4">Silakan screenshot halaman ini sebagai bukti.</p>
    
    <div class="bg-slate-50 p-4 rounded-lg text-left space-y-2 text-sm mb-4 border">
      <div><strong>NIS:</strong> <span id="res-nis"></span></div>
      <div><strong>Nama:</strong> <span id="res-nama"></span></div>
      <div><strong>Kelas:</strong> <span id="res-kelas"></span></div>
      <div><strong>Benar:</strong> <span id="res-benar"></span></div>
      <div><strong>Pelanggaran:</strong> <span id="res-pelanggaran"></span></div>
      <div class="text-lg font-bold text-blue-700 pt-2 border-t">Skor Akhir: <span id="res-skor"></span></div>
    </div>
    <p id="status-kirim" class="text-xs text-slate-500"></p>
  </div>

  <!-- ========================================== -->
  <!-- KONFIGURASI UJIAN (UBAH DI SINI SAJA)      -->
  <!-- ========================================== -->
  <script>
    const TOKEN_RESMI = "UJIAN2026";     // Ganti token ujian di sini
    const DURASI_MENIT = 60;             // Lama ujian dalam menit
    const MAX_PELANGGARAN = 3;           // Batas pindah tab sebelum otomatis selesai
    const API_URL_HASIL = "";            // Opsional: isi URL /exec Google Apps Script jika mau simpan nilai ke Sheets

    // State Aplikasi
    let state = {
      aktif: false,
      nis: "",
      nama: "",
      kelas: "",
      soal: [],
      indeks: 0,
      jawaban: {},
      ragu: {},
      pelanggaran: 0,
      sisaDetik: DURASI_MENIT * 60,
      timerId: null
    };

    function shuffle(arr) {
      const a = [...arr];
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    }

    async function mulaiUjian() {
      const nis = document.getElementById('inp-nis').value.trim();
      const token = document.getElementById('inp-token').value.trim().toUpperCase();
      const msg = document.getElementById('login-msg');

      if (!nis || !token) {
        msg.innerText = "Masukkan NIS dan Token Ujian!";
        return;
      }

      if (token !== TOKEN_RESMI.toUpperCase()) {
        msg.innerText = "Token ujian salah!";
        return;
      }

      msg.innerText = "Memuat data...";

      try {
        // 1. Cek NIS di siswa.json
        const resSiswa = await fetch('./siswa.json');
        if (!resSiswa.ok) throw new Error("siswa.json tidak ditemukan");
        const daftarSiswa = await resSiswa.json();
        const dataSiswa = daftarSiswa.find(s => String(s.nis).trim() === nis);

        if (!dataSiswa) {
          msg.innerText = "NIS tidak terdaftar!";
          return;
        }

        // 2. Ambil soal di soal.json
        const resSoal = await fetch('./soal.json');
        if (!resSoal.ok) throw new Error("soal.json tidak ditemukan");
        const daftarSoal = await resSoal.json();

        state.nis = dataSiswa.nis;
        state.nama = dataSiswa.nama;
        state.kelas = dataSiswa.kelas;
        state.soal = shuffle(daftarSoal).map(s => ({ ...s, opsi: shuffle(s.opsi) }));
        state.aktif = true;

        document.documentElement.requestFullscreen?.().catch(() => {});
        document.getElementById('view-login').classList.add('hidden');
        document.getElementById('view-ujian').classList.remove('hidden');
        document.getElementById('nama-siswa-hdr').innerText = dataSiswa.nama;
        document.getElementById('total-soal').innerText = state.soal.length;
        document.getElementById('max-pelanggaran').innerText = MAX_PELANGGARAN;

        mulaiTimer();
        renderSoal();
      } catch (e) {
        msg.innerText = "Gagal membaca siswa.json / soal.json. Pastikan kedua file sudah di-upload ke GitHub dengan nama yang tepat.";
      }
    }

    function renderSoal() {
      const s = state.soal[state.indeks];
      document.getElementById('nomor-aktif').innerText = state.indeks + 1;
      document.getElementById('teks-soal').innerHTML = s.pertanyaan;

      const wadahGambar = document.getElementById('gambar-soal');
      wadahGambar.innerHTML = s.gambar ? `<img src="${s.gambar}" class="max-h-60 rounded-lg border">` : "";

      const wadahOpsi = document.getElementById('wadah-opsi');
      wadahOpsi.innerHTML = "";
      s.opsi.forEach(o => {
        const terpilih = state.jawaban[s.id] === o.key;
        const btn = document.createElement('button');
        btn.className = `w-full text-left p-3 rounded-lg border transition ${terpilih ? 'bg-blue-100 border-blue-600 font-semibold' : 'bg-slate-50 border-slate-300 hover:bg-slate-100'}`;
        btn.innerHTML = o.text;
        btn.onclick = () => {
          state.jawaban[s.id] = o.key;
          renderSoal();
          renderGrid();
        };
        wadahOpsi.appendChild(btn);
      });

      // Render rumus matematika KaTeX jika ada
      if (window.renderMathInElement) {
        renderMathInElement(document.getElementById('view-ujian'), {
          delimiters: [
            { left: '$$', right: '$$', display: true },
            { left: '$', right: '$', display: false }
          ]
        });
      }

      renderGrid();
    }

    function pindahSoal(arah) {
      const baru = state.indeks + arah;
      if (baru >= 0 && baru < state.soal.length) {
        state.indeks = baru;
        renderSoal();
      }
    }

    function toggleRagu() {
      const id = state.soal[state.indeks].id;
      state.ragu[id] = !state.ragu[id];
      renderGrid();
    }

    function toggleDaftarSoal() {
      document.getElementById('panel-daftar').classList.toggle('hidden');
      renderGrid();
    }

    function renderGrid() {
      const grid = document.getElementById('grid-soal');
      grid.innerHTML = "";
      state.soal.forEach((s, idx) => {
        const btn = document.createElement('button');
        let warna = "bg-slate-200 text-slate-800";
        if (state.ragu[s.id]) warna = "bg-yellow-400 text-slate-900";
        else if (state.jawaban[s.id]) warna = "bg-green-500 text-white";
        if (idx === state.indeks) warna += " ring-2 ring-blue-700";

        btn.className = `p-2 rounded font-semibold text-sm ${warna}`;
        btn.innerText = idx + 1;
        btn.onclick = () => {
          state.indeks = idx;
          renderSoal();
        };
        grid.appendChild(btn);
      });
    }

    function mulaiTimer() {
      state.timerId = setInterval(() => {
        if (!state.aktif) return;
        state.sisaDetik--;
        const m = String(Math.floor(state.sisaDetik / 60)).padStart(2, '0');
        const d = String(state.sisaDetik % 60).padStart(2, '0');
        document.getElementById('timer').innerText = `${m}:${d}`;
        if (state.sisaDetik <= 0) {
          selesaikanUjian("Waktu habis!");
        }
      }, 1000);
    }

    // Anti-Curang: Deteksi pindah tab / keluar aplikasi
    document.addEventListener("visibilitychange", () => {
      if (document.hidden && state.aktif) {
        state.pelanggaran++;
        document.getElementById('jml-pelanggaran').innerText = state.pelanggaran;
        if (state.pelanggaran >= MAX_PELANGGARAN) {
          selesaikanUjian("Batas pelanggaran tercapai!");
        } else {
          alert(`PERINGATAN! Jangan keluar dari halaman ujian. Pelanggaran ke-${state.pelanggaran} dari ${MAX_PELANGGARAN}.`);
        }
      }
    });

    function konfirmasiSelesai() {
      const terjawab = Object.keys(state.jawaban).length;
      if (confirm(`Anda sudah menjawab ${terjawab} dari ${state.soal.length} soal. Yakin ingin mengakhiri ujian?`)) {
        selesaikanUjian("Ujian selesai.");
      }
    }

    function selesaikanUjian(alasan) {
      state.aktif = false;
      clearInterval(state.timerId);

      // Hitung Skor
      let benar = 0;
      let totalBobot = 0;
      let bobotDiperoleh = 0;

      state.soal.forEach(s => {
        const b = Number(s.bobot) || 1;
        totalBobot += b;
        if (state.jawaban[s.id] === s.kunci) {
          benar++;
          bobotDiperoleh += b;
        }
      });

      const skorAkhir = totalBobot > 0 ? Math.round((bobotDiperoleh / totalBobot) * 100) : 0;

      // Tampilkan Halaman Selesai
      document.getElementById('view-ujian').classList.add('hidden');
      document.getElementById('view-selesai').classList.remove('hidden');
      document.getElementById('res-nis').innerText = state.nis;
      document.getElementById('res-nama').innerText = state.nama;
      document.getElementById('res-kelas').innerText = state.kelas;
      document.getElementById('res-benar').innerText = `${benar} / ${state.soal.length}`;
      document.getElementById('res-pelanggaran').innerText = state.pelanggaran;
      document.getElementById('res-skor').innerText = skorAkhir;

      // Kirim ke Google Sheets jika API_URL_HASIL diisi
      if (API_URL_HASIL) {
        document.getElementById('status-kirim').innerText = "Mengirim nilai ke server...";
        fetch(API_URL_HASIL, {
          method: "POST",
          body: JSON.stringify({
            action: "submit",
            nis: state.nis,
            nama: state.nama,
            kelas: state.kelas,
            benar: benar,
            skor: skorAkhir,
            pelanggaran: state.pelanggaran
          })
        }).then(() => {
          document.getElementById('status-kirim').innerText = "Nilai berhasil tersimpan di server.";
        }).catch(() => {
          document.getElementById('status-kirim').innerText = "Gagal mengirim otomatis, pastikan Anda screenshot halaman ini.";
        });
      }
    }
  </script>
</body>
</html>
