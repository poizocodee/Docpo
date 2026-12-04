===========================================
 DOCPO  - ALTERNATIF MICROSOFT 365 SUPPORT MULTI AI HELP  
===========================================

Paket ini berisi aplikasi yang sudah siap dijalankan.
Anda TIDAK perlu install dependency tambahan (sudah
termasuk di dalam folder node_modules).

Preview App
<img width="2555" height="1177" alt="image" src="https://github.com/user-attachments/assets/eee7f283-89b0-45bb-9cf1-8f3b13e36b85" />
<img width="2560" height="1184" alt="image" src="https://github.com/user-attachments/assets/0c6bf6a5-c989-4df0-bd23-6a629a0c5b63" />
<img width="2549" height="1188" alt="image" src="https://github.com/user-attachments/assets/53b1423e-f3c6-49b8-a48b-a7cc801bcaea" />

-------------------------------------------
SYARAT SEBELUM MENJALANKAN
-------------------------------------------
Komputer Anda harus sudah terpasang Node.js versi 18
ke atas.

Cek apakah sudah terpasang, buka Terminal/Command Prompt
lalu ketik:

    node -v

Jika muncul error "command not found" atau "tidak
dikenali", download dan install dulu dari:

    https://nodejs.org

(pilih versi LTS, lalu install seperti biasa)

-------------------------------------------
CARA MENJALANKAN - WINDOWS
-------------------------------------------
1. Extract (unzip) file Docpo.zip
2. Buka folder hasil extract
3. Double-click file "start.bat"
4. Akan muncul jendela hitam (Command Prompt).
   Tunggu sampai muncul tulisan:

       Ready on http://localhost:3000

5. JANGAN tutup jendela hitam itu selama aplikasi
   masih mau dipakai.
6. Buka browser (Chrome/Edge/Firefox), lalu akses:

       http://localhost:3000

-------------------------------------------
CARA MENJALANKAN - MAC / LINUX
-------------------------------------------
1. Extract (unzip) file docpo-release.zip
2. Buka aplikasi Terminal
3. Masuk ke folder hasil extract, contoh:

       cd ~/Downloads/Docpo

   (tips: ketik "cd " lalu seret/drag foldernya ke
   jendela Terminal, path akan terisi otomatis)

4. Beri izin jalan untuk start.sh (cukup sekali saja):

       chmod +x start.sh

5. Jalankan:

       ./start.sh

6. Tunggu sampai muncul tulisan:

       Ready on http://localhost:3000

7. JANGAN tutup Terminal itu selama aplikasi masih
   mau dipakai.
8. Buka browser, lalu akses:

       http://localhost:3000

-------------------------------------------
CARA MENJALANKAN - ANDROID
-------------------------------------------
Aplikasi ini tidak dirancang untuk dijalankan langsung
di HP Android. Jika server sudah dijalankan di komputer
(Windows/Mac/Linux) yang terhubung ke jaringan WiFi yang
sama, Anda bisa membuka aplikasinya lewat browser HP
dengan mengakses alamat IP komputer tersebut, misalnya:

       http://192.168.1.xx:3000

(ganti dengan alamat IP lokal komputer yang menjalankan
server; cek dengan command "ipconfig" di Windows atau
"ifconfig"/"ip a" di Mac/Linux)

-------------------------------------------
CARA MENGHENTIKAN APLIKASI
-------------------------------------------
Kembali ke jendela Command Prompt/Terminal yang masih
terbuka, lalu tekan:

       CTRL + C

-------------------------------------------
MASALAH UMUM
-------------------------------------------
- "node is not recognized" / "node: command not found"
  -> Node.js belum terpasang. Install dulu dari
     nodejs.org, lalu coba lagi.

- Jendela langsung tertutup sendiri / tidak ada
  tulisan apa-apa
  -> Jalankan ulang lewat Command Prompt/Terminal yang
     sudah terbuka (jangan double-click), supaya pesan
     errornya kebaca dan bisa dilaporkan.

- Browser menampilkan "This site can't be reached"
  -> Pastikan jendela Command Prompt/Terminal masih
     terbuka dan tulisan "Ready on http://localhost:3000"
     sudah muncul sebelum membuka browser.

- Port 3000 sudah dipakai aplikasi lain
  -> Tutup aplikasi lain yang memakai port 3000, atau
     hubungi pembuat aplikasi untuk mengubah port.

-------------------------------------------
CATATAN
-------------------------------------------
Aplikasi ini terhubung ke database online. Pastikan
komputer Anda terhubung ke internet saat menjalankannya.
