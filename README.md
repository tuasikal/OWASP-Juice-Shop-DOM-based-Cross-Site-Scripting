OWASP-Juice-Shop-DOM-based-Cross-Site-Scripting

Deskripsi:
DOM-based Cross-Site Scripting (XSS) adalah kerentanan di sisi klien yang terjadi ketika aplikasi web memproses data tidak tepercaya di dalam Document Object Model (DOM) peramban tanpa validasi atau sanitasi yang tepat. Berbeda dengan kerentanan XSS tradisional yang dieksekusi di server, DOM-based XSS memanfaatkan kode JavaScript sisi klien yang secara dinamis menulis data yang dapat dikendalikan pengguna ke halaman. Penyerang dapat menyuntikkan skrip berbahaya melalui parameter URL, fragmen hash, atau sumber sisi klien lainnya yang diproses oleh kode JavaScript rentan, sehingga menyebabkan peramban mengeksekusi kode arbitrer dalam konteks sesi korban.


OWASP-Juice-Shop-XSS

Temuan kerentanan DOM-based Cross-Site Scripting (DOM XSS), catatan rekognisi, penilaian dampak, remediasi, dan referensi OWASP Top 10 pada OWASP Juice Shop (http://localhost:3000) menggunakan Firefox dan Burp Suite Professional.

Ringkasan Temuan

* Jenis Kerentanan: DOM-based Cross-Site Scripting (DOM XSS)
* Aplikasi Target: OWASP Juice Shop (http://localhost:3000)
* Rute dan Parameter Terdampak: /#/search?q=
* Payload Bukti Konsep: <img src=x onerror=alert("XSS")>
* Perilaku yang Diamati: Pengiriman payload melalui parameter q pada rute pencarian sisi klien diproses di dalam DOM peramban dan memicu eksekusi JavaScript berupa kotak dialog alert yang menampilkan teks XSS.

Catatan Teknis dan Rekognisi

* Perilaku Rute Sisi Klien: Fragmen hash (#/search?q=...) ditangani di sisi klien pada Firefox dan mengeksekusi payload yang disuntikkan di dalam DOM, sedangkan pengiriman permintaan HTTP mentah ke / melalui Repeater hanya mengembalikan dokumen HTML dasar aplikasi halaman tunggal (SPA).
* Pengamatan Burp Suite Pro: Peta situs pada tab Target dan pencatatan Logger menangkap permintaan ke /, /robots.txt, /ftp, /ftp/, dan /ftp/quarantine, beserta header respons seperti Access-Control-Allow-Origin: * dan X-Recruiting: /#/jobs.
* Pengujian Intruder: Menyiapkan daftar payload XSS pada Intruder (Simple list, 9 payload) untuk menguji berbagai alternatif event handler dan konteks injeksi.

Dampak

* Eksekusi JavaScript Arbitrer dalam Konteks Peramban: Penyerang dapat menyusun URL berisi payload berbahaya pada parameter q di bawah jalur /#/search?q= dan mengecoh korban untuk membukanya, sehingga mengeksekusi JavaScript arbitrer dalam konteks asal aplikasi.
* Risiko Paparan Sesi dan Data Sensitif: Skrip berbahaya yang dijalankan pada sesi peramban korban dapat berupaya membaca data sisi klien yang dapat diakses (seperti token atau item penyimpanan lokal) maupun melakukan tindakan tidak sah atas nama pengguna, bergantung pada kontrol keamanan peramban dan atribut cookie.
* Phishing dan Manipulasi Antarmuka Pengguna: Penyerang dapat mengubah konten halaman secara dinamis di dalam DOM atau mengelabui pengguna melalui elemen antarmuka dan jendela dialog palsu.

Rekomendasi Remediasi

* Terapkan pengodean keluaran yang sesuai dengan konteks DOM sebelum menulis data dari parameter q ke dalam halaman atau elemen antarmuka.
* Hindari penggunaan fungsi atau properti sink DOM yang tidak aman seperti innerHTML untuk merender masukan pengguna secara langsung, dan gunakan API aman seperti textContent untuk konten berbasis teks.
* Terapkan sanitasi masukan sisi klien menggunakan pustaka sanitasi HTML yang teruji apabila pemformatan kaya memang diperlukan, serta konfigurasikan Content Security Policy (CSP) yang ketat untuk membatasi eksekusi skrip tidak sah.

Log Bukti

* Screenshot_2026-11-29_08_29_54.png: Tab Target Burp Suite Pro yang menampilkan endpoint http://localhost:3000 (/robots.txt, /ftp, /ftp/quarantine, berkas potongan JS) serta temuan informasional CORS.
* Screenshot_2026-11-29_08_30_02.png: Logger Burp Suite Pro yang menampilkan permintaan GET dan respons HTTP 200 dengan header Access-Control-Allow-Origin: * serta X-Recruiting.
* Screenshot_2026-11-29_08_30_32.png: Repeater Burp Suite Pro saat menguji permintaan GET /#/search?q=xss terhadap http://localhost:3000.
* Screenshot_2026-11-29_08_30_58.png: Tab Payloads pada Intruder Burp Suite Pro yang dikonfigurasi dengan 9 payload XSS.
* Screenshot_2026-11-29_08_31_27.png: Tampilan Firefox yang merender payload XSS pada http://localhost:3000/#/search?q= dan memicu kemunculan popup alert XSS.

Referensi

* Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
* OWASP Top 10:2021 - A03:2021 Injection ([https://owasp.org/Top10/A03_2021-Injection/](https://owasp.org/Top10/A03_2021-Injection/))
* OWASP Top 10:2017 - A7:2017 Cross-Site Scripting (XSS)
* CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-site Scripting)
* OWASP Web Security Testing Guide: Testing for DOM-based Cross Site Scripting
* Dokumentasi OWASP Juice Shop: [https://pwning.owasp-juice.shop/](https://pwning.owasp-juice.shop/)
