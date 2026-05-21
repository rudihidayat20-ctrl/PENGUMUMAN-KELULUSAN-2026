<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pengumuman Kelulusan Kelas 6 SD</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');
        body { font-family: 'Poppins', sans-serif; }
    </style>
</head>
<body class="bg-slate-100 min-h-screen flex flex-col justify-between">

    <header class="bg-blue-600 text-white text-center py-6 shadow-md">
        <h1 class="text-2xl font-bold tracking-wide">SD NEGERI JAYA MAJU</h1>
        <p class="text-sm opacity-90">Pengumuman Kelulusan Siswa Kelas VI Tahun Ajaran 2025/2026</p>
    </header>

    <main class="flex-grow flex items-center justify-center p-4">
        <div class="bg-white p-8 rounded-2xl shadow-xl w-full max-w-md transition-all duration-300">
            
            <div id="login-box">
                <div class="text-center mb-6">
                    <h2 class="text-xl font-bold text-gray-800">Cek Status Kelulusan</h2>
                    <p class="text-gray-500 text-sm mt-1">Masukkan 10 digit NISN resmi Anda</p>
                </div>
                
                <form id="login-form" onsubmit="cekKelulusan(event)">
                    <div class="mb-5">
                        <label for="nisn" class="block text-sm font-semibold text-gray-700 mb-2">NISN Siswa</label>
                        <input type="number" id="nisn" required placeholder="Contoh: 0123456789" 
                            class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none transition">
                    </div>
                    <button type="submit" 
                        class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 rounded-lg shadow-md transition transform active:scale-95">
                        Periksa Hasil
                    </button>
                </form>
                <p id="error-msg" class="text-red-500 text-sm text-center mt-4 hidden font-medium"></p>
            </div>

            <div id="result-box" class="hidden animate-fade-in">
                <div class="text-center mb-4">
                    <h2 class="text-xl font-bold text-gray-800">Hasil Kelulusan</h2>
                </div>
                
                <div class="border-t border-b border-gray-200 py-4 my-4 space-y-2 text-sm text-gray-700">
                    <div class="flex justify-between"><strong>Nama:</strong> <span id="res-nama">-</span></div>
                    <div class="flex justify-between"><strong>NISN:</strong> <span id="res-nisn">-</span></div>
                    <div class="flex justify-between"><strong>Kelas:</strong> <span id="res-kelas">-</span></div>
                </div>

                <div id="status-badge" class="text-center py-4 rounded-xl font-bold text-xl uppercase tracking-wider my-6">
                    LULUS
                </div>

                <p id="res-catatan" class="text-xs text-gray-500 text-center italic mb-6"></p>

                <button onclick="kembali()" 
                    class="w-full bg-gray-500 hover:bg-gray-600 text-white font-semibold py-2.5 rounded-lg transition text-sm">
                    Kembali
                </button>
            </div>

        </div>
    </main>

    <footer class="bg-gray-800 text-white text-center py-4 text-xs opacity-75">
        &copy; 2026 SDN Jaya Maju. All Rights Reserved.
    </footer>

    <script>
        // DATA SISWA (Silakan edit atau tambah sesuai data sekolah Anda)
        // Pastikan NISN ditulis sebagai string (di dalam tanda kutip)
        const dataSiswa = [
            {
                "nisn": "0123456789",
                "nama": "BUDI SANTOSO",
                "kelas": "VI-A",
                "status": "LULUS",
                "catatan": "Selamat! Silakan ambil SKL di sekolah pada hari Senin pukul 08.00 WIB."
            },
            {
                "nisn": "0987654321",
                "nama": "SITI AMINAH",
                "kelas": "VI-B",
                "status": "LULUS",
                "catatan": "Selamat! Tetap pertahankan prestasimu di jenjang SMP."
            },
            {
                "nisn": "0112233445",
                "nama": "IWAN KURNIAWAN",
                "kelas": "VI-A",
                "status": "DITUNDA",
                "catatan": "Harap segera menghadap Wali Kelas bersama orang tua/wali."
            }
        ];

        function cekKelulusan(event) {
            event.preventDefault(); // Mencegah halaman reload saat submit
            
            const inputNisn = document.getElementById('nisn').value.trim();
            const errorMsg = document.getElementById('error-msg');
            const loginBox = document.getElementById('login-box');
            const resultBox = document.getElementById('result-box');

            // Cari data siswa berdasarkan NISN
            const siswa = dataSiswa.find(s => s.nisn === inputNisn);

            if (siswa) {
                // Sembunyikan pesan error jika ada
                errorMsg.classList.add('hidden');
                
                // Isi data ke tampilan hasil
                document.getElementById('res-nama').innerText = siswa.nama;
                document.getElementById('res-nisn').innerText = siswa.nisn;
                document.getElementById('res-kelas').innerText = siswa.kelas;
                document.getElementById('res-catatan').innerText = siswa.catatan;

                // Atur warna badge berdasarkan status
                const badge = document.getElementById('status-badge');
                badge.innerText = siswa.status;
                
                if (siswa.status === "LULUS") {
                    badge.className = "text-center py-4 rounded-xl font-bold text-xl uppercase tracking-wider my-6 bg-green-100 text-green-700 border-2 border-green-500 animate-bounce";
                } else {
                    badge.className = "text-center py-4 rounded-xl font-bold text-xl uppercase tracking-wider my-6 bg-red-100 text-red-700 border-2 border-red-500";
                }

                // Tukar tampilan box
                loginBox.classList.add('hidden');
                resultBox.classList.remove('hidden');
            } else {
                // Jika NISN tidak ditemukan
                errorMsg.innerText = "NISN tidak ditemukan! Periksa kembali nomor yang Anda masukkan atau hubungi Wali Kelas.";
                errorMsg.classList.remove('hidden');
            }
        }

        function kembali() {
            // Reset form dan tukar tampilan kembali ke login
            document.getElementById('login-form').reset();
            document.getElementById('login-box').remove('hidden');
            document.getElementById('result-box').classList.add('hidden');
            document.getElementById('login-box').classList.remove('hidden');
        }
    </script>
</body>
</html>
