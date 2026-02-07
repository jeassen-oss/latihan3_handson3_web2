Experimen 1
- Cookies: masih ada 
- LocalStorage: masih ada
- SessionStorage:  hilang

Experimen 2
Berapa nilai counter di tab baru : 0
Berapa nilai counter di tab lama : 5

Experimen 3
Cookies: 4 KB
LocalStorage: 5 MB
SessionStorage: 5 MB

Experimen 4
Skenario 1: User Theme Preference (Dark Mode)
Jawaban: LocalStorage
Alasan:
LocalStorage digunakan karena preferensi tema harus tetap tersimpan meskipun browser ditutup. LocalStorage bersifat persisten dan tidak memiliki batas waktu kedaluwarsa, sehingga cocok untuk menyimpan pengaturan antarmuka pengguna seperti tema atau bahasa. Selain itu, data tidak perlu dikirim ke server sehingga lebih efisien.

Skenario 2: Multi-step Form (Wizard)
Jawaban: SessionStorage
Alasan:
SessionStorage sesuai karena data form hanya dibutuhkan selama sesi tab masih terbuka. Ketika pengguna menutup tab atau browser, data otomatis terhapus sehingga tidak menyimpan informasi yang sudah tidak diperlukan. Hal ini cocok untuk form bertahap yang bersifat sementara.

Skenario 3: Session Authentication Token
Jawaban: Cookies (HttpOnly)
Alasan:
Cookies dengan atribut HttpOnly dipilih karena token autentikasi harus dikirim ke server pada setiap request dan harus terlindungi dari serangan XSS. Dengan HttpOnly, JavaScript tidak dapat mengakses token tersebut, sehingga keamanan session lebih terjaga dibandingkan LocalStorage atau SessionStorage.

Skenario 4: Shopping Cart (tanpa login)
Jawaban: LocalStorage
Alasan:
LocalStorage cocok untuk menyimpan data shopping cart karena data harus tetap ada meskipun browser ditutup dan tidak perlu dikirim ke server. Kapasitas LocalStorage lebih besar dibanding cookies, sehingga dapat menyimpan daftar produk dan jumlahnya tanpa membebani request ke server.


Pertanyaan Refleksi

1.Mengapa session token TIDAK boleh disimpan di LocalStorage?
Session token tidak boleh disimpan di LocalStorage karena LocalStorage dapat diakses oleh JavaScript. Jika terjadi serangan XSS (Cross-Site Scripting), penyerang dapat membaca dan mencuri token tersebut, lalu menggunakannya untuk mengambil alih sesi pengguna. Selain itu, LocalStorage tidak memiliki mekanisme perlindungan seperti HttpOnly yang dimiliki oleh cookies.


2.Apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage?
Keuntungan SessionStorage adalah datanya hanya bertahan selama tab atau browser masih terbuka. Jika pengguna menutup tab, data akan otomatis terhapus. Hal ini mencegah data form lama tersimpan terlalu lama dan mengurangi risiko kebocoran data. SessionStorage juga lebih sesuai untuk data sementara seperti form bertahap yang hanya dibutuhkan dalam satu sesi.


3.Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa?
Untuk aplikasi todo list offline-first, storage yang paling tepat adalah LocalStorage (atau IndexedDB untuk skala lebih besar) karena data perlu tersimpan secara permanen di browser meskipun tidak ada koneksi internet atau browser ditutup. Dengan LocalStorage, daftar tugas tetap tersedia saat pengguna kembali membuka aplikasi tanpa perlu koneksi ke server.