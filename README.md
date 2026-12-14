===========================================
 DOCPO - ALTERNATIF MICROSOFT 365
 SUPPORT MULTI AI HELP
===========================================

Docpo bisa dipakai LANGSUNG lewat browser, tanpa install
apa pun, di semua device (Windows, Mac, Linux, Android,
iPhone/iPad). Bisa juga dipasang sebagai aplikasi (mode
PWA) supaya tampil seperti aplikasi biasa.

Preview App
<img width="2542" height="1182" alt="image" src="https://github.com/user-attachments/assets/57ab7412-d0ad-43f2-a922-2e3b06463f46" />
<img width="2556" height="1176" alt="image" src="https://github.com/user-attachments/assets/44f8708b-afe2-4828-b704-45ff04d821f3" />
<img width="2544" height="1188" alt="image" src="https://github.com/user-attachments/assets/6d9100a7-0f61-4d74-81c0-65f64652447d" />
<img width="2555" height="1176" alt="image" src="https://github.com/user-attachments/assets/d903c0f2-42d2-434d-8488-f35bb99e2b58" />

-------------------------------------------
OPSI 1 - AKSES LANGSUNG LEWAT BROWSER (REKOMENDASI)
-------------------------------------------
Buka alamat berikut di browser (Chrome/Edge/Firefox/
Safari):

    https://docpo161.ct.ws/

- Tidak perlu install Node.js
- Tidak perlu download atau extract apa pun
- Jalan di semua device: PC, laptop, HP, tablet
- Pastikan perangkat terhubung ke internet

-------------------------------------------
OPSI 2 - PASANG SEBAGAI APLIKASI (MODE PWA)
-------------------------------------------
Buka https://docpo161.ct.ws/ lalu pasang:

ANDROID (Chrome)
1. Ketuk menu titik tiga (kanan atas)
2. Pilih "Install app" / "Instal aplikasi"
   (atau "Add to Home screen")
3. Konfirmasi, ikon Docpo muncul di layar utama

IPHONE / IPAD (Safari)
1. Ketuk tombol Share (kotak dengan panah ke atas)
2. Pilih "Add to Home Screen"
3. Ketuk "Add"

WINDOWS / MAC / LINUX (Chrome atau Edge)
1. Klik ikon install di sebelah kanan address bar
   (atau menu titik tiga > "Install Docpo")
2. Klik "Install"
3. Docpo terbuka di jendela sendiri dan bisa dibuka
   dari Start Menu / Launchpad / Desktop

Keuntungan mode PWA:
- Tampil layar penuh seperti aplikasi asli
- Ikon di layar utama / desktop
- Buka lebih cepat tanpa mengetik alamat

-------------------------------------------
OPSI 3 - JALANKAN SECARA LOKAL (OPSIONAL)
-------------------------------------------
Pakai opsi ini kalau mau menjalankan di komputer sendiri.

SYARAT: Node.js versi 18 ke atas.
Cek dengan membuka Terminal/Command Prompt lalu ketik:

    node -v

Jika error "command not found" / "tidak dikenali",
install dulu dari https://nodejs.org (pilih versi LTS).

Paket ini sudah termasuk node_modules, jadi TIDAK perlu
install dependency tambahan.

WINDOWS
1. Extract file Docpo.zip
2. Buka folder hasil extract
3. Double-click "start.bat"
4. Tunggu sampai muncul: Ready on http://localhost:3000
5. JANGAN tutup jendela hitam selama app dipakai
6. Buka browser, akses: http://localhost:3000

MAC / LINUX
1. Extract file docpo-release.zip
2. Buka Terminal, masuk ke folder hasil extract:

       cd ~/Downloads/Docpo

   (tips: ketik "cd " lalu drag foldernya ke Terminal)
3. Beri izin (sekali saja):  chmod +x start.sh
4. Jalankan:                 ./start.sh
5. Tunggu sampai muncul: Ready on http://localhost:3000
6. JANGAN tutup Terminal selama app dipakai
7. Buka browser, akses: http://localhost:3000

AKSES DARI HP DI JARINGAN WIFI YANG SAMA
Jika server lokal sudah jalan di komputer, HP bisa
mengaksesnya lewat IP komputer tersebut, misalnya:

       http://192.168.1.xx:3000

(cek IP dengan "ipconfig" di Windows atau
"ifconfig" / "ip a" di Mac/Linux)

Menghentikan aplikasi lokal: tekan CTRL + C di jendela
Command Prompt/Terminal.

-------------------------------------------
MASALAH UMUM
-------------------------------------------
- Halaman web tidak terbuka / lambat
  -> Cek koneksi internet, lalu refresh. Coba hapus
     cache browser atau buka lewat mode Incognito.

- Tombol "Install" PWA tidak muncul
  -> Gunakan Chrome/Edge (Android & desktop) atau
     Safari (iPhone). Pastikan membuka lewat https://
     dan bukan di dalam browser bawaan aplikasi lain
     (mis. browser di dalam WhatsApp/Instagram).

- "node is not recognized" / "node: command not found"
  (khusus opsi lokal)
  -> Node.js belum terpasang. Install dari nodejs.org.

- Jendela langsung tertutup sendiri (opsi lokal)
  -> Jalankan lewat Command Prompt/Terminal yang sudah
     terbuka (jangan double-click) supaya pesan error
     terbaca dan bisa dilaporkan.

- "This site can't be reached" di localhost:3000
  -> Pastikan jendela Command Prompt/Terminal masih
     terbuka dan tulisan "Ready on http://localhost:3000"
     sudah muncul.

- Port 3000 sudah dipakai aplikasi lain
  -> Tutup aplikasi yang memakai port 3000, atau hubungi
     pembuat aplikasi untuk mengubah port.

-------------------------------------------
CATATAN
-------------------------------------------
Aplikasi ini sudah support offline dan online.
