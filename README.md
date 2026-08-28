<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Database Klien CRM</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            500: '#3b82f6',
                            600: '#2563eb',
                            700: '#1d4ed8',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Mencegah scroll horizontal dan mengatur tampilan mobile */
        body {
            -webkit-tap-highlight-color: transparent;
            background-color: #f3f4f6;
        }
        
        /* Tampilan seperti aplikasi mobile jika dibuka di desktop */
        .app-container {
            max-width: 480px;
            margin: 0 auto;
            background-color: #f9fafb;
            min-height: 100vh;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
            position: relative;
            padding-bottom: 70px; /* Space for bottom nav */
        }

        .hide-scroll::-webkit-scrollbar {
            display: none;
        }
        .hide-scroll {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        
        /* Animasi transisi halaman */
        .fade-in {
            animation: fadeIn 0.3s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="text-gray-800 antialiased">

<div class="app-container flex flex-col">
    <!-- Header -->
    <header class="bg-brand-600 text-white p-4 shadow-md sticky top-0 z-20">
        <div class="flex justify-between items-center">
            <h1 class="text-lg font-bold tracking-wide"><i class="fa-solid fa-users-viewfinder mr-2"></i> KlienDB</h1>
            <button onclick="showView('add')" class="bg-white text-brand-600 p-2 rounded-full w-8 h-8 flex items-center justify-center shadow hover:bg-gray-100 transition">
                <i class="fa-solid fa-plus"></i>
            </button>
        </div>
    </header>

    <!-- Modal Konfirmasi / Notifikasi (Pengganti Alert) -->
    <div id="notification-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center hidden">
        <div class="bg-white rounded-xl p-6 w-11/12 max-w-sm text-center shadow-2xl transform scale-95 transition-transform duration-200" id="notification-content">
            <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                <i class="fa-solid fa-check text-3xl text-green-500"></i>
            </div>
            <h3 class="text-xl font-bold mb-2 text-gray-800" id="notification-title">Sukses</h3>
            <p class="text-gray-600 mb-6" id="notification-message">Data berhasil disimpan.</p>
            <button onclick="closeNotification()" class="w-full bg-brand-600 text-white font-semibold py-3 rounded-lg hover:bg-brand-700 transition">
                Tutup
            </button>
        </div>
    </div>

    <!-- MAIN VIEWS -->
    <main class="flex-grow overflow-y-auto hide-scroll p-4" id="main-content">
        <!-- View: Dashboard (Home) -->
        <div id="view-home" class="view-section fade-in">
            <div class="grid grid-cols-2 gap-4 mb-6">
                <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center justify-center">
                    <span class="text-gray-500 text-xs font-semibold uppercase tracking-wider mb-1">Total Klien</span>
                    <span class="text-3xl font-bold text-brand-600" id="stat-total-clients">0</span>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex flex-col items-center justify-center">
                    <span class="text-gray-500 text-xs font-semibold uppercase tracking-wider mb-1">Repeat Order</span>
                    <span class="text-3xl font-bold text-green-500" id="stat-total-orders">0</span>
                </div>
            </div>

            <div class="flex justify-between items-center mb-4">
                <h2 class="text-lg font-bold text-gray-800">Klien Terbaru</h2>
                <button onclick="showView('list')" class="text-brand-600 text-sm font-medium">Lihat Semua</button>
            </div>
            
            <div id="recent-clients-list" class="space-y-3">
                <!-- Data Klien Terbaru akan di-render di sini -->
            </div>
        </div>

        <!-- View: Daftar Klien -->
        <div id="view-list" class="view-section hidden fade-in">
            <div class="mb-4 relative">
                <i class="fa-solid fa-search absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400"></i>
                <input type="text" id="search-client" placeholder="Cari nama klien..." class="w-full pl-10 pr-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-transparent" onkeyup="renderClientList()">
            </div>
            
            <div class="flex gap-2 mb-4 overflow-x-auto hide-scroll pb-2" id="filter-container">
                <button class="filter-btn active bg-brand-600 text-white px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap" data-source="Semua">Semua</button>
                <button class="filter-btn bg-white text-gray-600 border border-gray-200 px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap" data-source="Instagram">Instagram</button>
                <button class="filter-btn bg-white text-gray-600 border border-gray-200 px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap" data-source="Facebook">Facebook</button>
                <button class="filter-btn bg-white text-gray-600 border border-gray-200 px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap" data-source="Tiktok">Tiktok</button>
                <button class="filter-btn bg-white text-gray-600 border border-gray-200 px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap" data-source="Referensi">Referensi</button>
                <button class="filter-btn bg-white text-gray-600 border border-gray-200 px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap" data-source="Lainnya">Lainnya</button>
            </div>

            <div id="all-clients-list" class="space-y-3">
                <!-- Semua Data Klien akan di-render di sini -->
            </div>
        </div>

        <!-- View: Tambah Klien -->
        <div id="view-add" class="view-section hidden fade-in">
            <h2 class="text-xl font-bold text-gray-800 mb-6">Tambah Klien Baru</h2>
            
            <form id="add-client-form" class="space-y-5" onsubmit="handleFormSubmit(event)">
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nama Lengkap</label>
                    <input type="text" id="input-name" required class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-brand-500 transition" placeholder="Masukkan nama klien">
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Sumber Kedatangan</label>
                    <select id="input-source" required class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-brand-500 bg-white transition">
                        <option value="" disabled selected>Pilih sumber...</option>
                        <option value="Instagram">Instagram</option>
                        <option value="Facebook">Facebook</option>
                        <option value="Tiktok">Tiktok</option>
                        <option value="Referensi">Referensi (Teman/Keluarga)</option>
                        <option value="Walk-in">Datang Langsung (Walk-in)</option>
                        <option value="Lainnya">Lainnya</option>
                    </select>
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Tanggal Bergabung / Transaksi</label>
                    <input type="date" id="input-date" required class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-brand-500 transition">
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Jumlah Transaksi Awal</label>
                    <div class="flex items-center space-x-4">
                        <input type="number" id="input-orders" value="1" min="1" required class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-none focus:ring-2 focus:ring-brand-500 transition">
                        <span class="text-gray-500 text-sm">kali</span>
                    </div>
                </div>

                <div class="pt-4">
                    <button type="submit" class="w-full bg-brand-600 text-white font-bold py-3.5 rounded-xl shadow-lg hover:bg-brand-700 active:transform active:scale-95 transition-all">
                        Simpan Data Klien
                    </button>
                </div>
            </form>
        </div>
    </main>

    <!-- Bottom Navigation -->
    <nav class="bg-white border-t border-gray-200 fixed bottom-0 w-full max-w-[480px] z-20 pb-safe">
        <div class="flex justify-around items-center h-16">
            <button onclick="showView('home')" class="nav-btn active flex flex-col items-center justify-center w-full h-full text-brand-600 transition-colors" data-target="home">
                <i class="fa-solid fa-chart-pie text-xl mb-1"></i>
                <span class="text-[10px] font-medium">Dashboard</span>
            </button>
            <button onclick="showView('list')" class="nav-btn flex flex-col items-center justify-center w-full h-full text-gray-400 hover:text-brand-500 transition-colors" data-target="list">
                <i class="fa-solid fa-users text-xl mb-1"></i>
                <span class="text-[10px] font-medium">Klien</span>
            </button>
            <button onclick="showView('add')" class="nav-btn flex flex-col items-center justify-center w-full h-full text-gray-400 hover:text-brand-500 transition-colors" data-target="add">
                <i class="fa-solid fa-user-plus text-xl mb-1"></i>
                <span class="text-[10px] font-medium">Tambah</span>
            </button>
        </div>
    </nav>
</div>

<script>
    // --- STATE MANAGEMENT ---
    // Menyimpan data di memori aplikasi (Satu sesi)
    let clients = [
        // Data dummy awal agar aplikasi tidak kosong saat pertama dibuka
        { id: 1718000000001, name: "Andi Saputra", source: "Instagram", date: "2026-08-15", repeatOrders: 3, lastUpdated: new Date().toISOString() },
        { id: 1718000000002, name: "Budi Santoso", source: "Facebook", date: "2026-08-20", repeatOrders: 1, lastUpdated: new Date().toISOString() },
        { id: 1718000000003, name: "Siti Aminah", source: "Referensi", date: "2026-08-25", repeatOrders: 5, lastUpdated: new Date().toISOString() },
        { id: 1718000000004, name: "Dewi Lestari", source: "Tiktok", date: "2026-08-27", repeatOrders: 2, lastUpdated: new Date().toISOString() },
    ];

    let currentFilter = 'Semua';

    // --- INISIALISASI ---
    window.onload = function() {
        // Set tanggal hari ini sebagai default di form
        document.getElementById('input-date').valueAsDate = new Date();
        updateDashboard();
        renderClientList();
        setupFilters();
    };

    // --- NAVIGASI ---
    function showView(viewId) {
        // Sembunyikan semua section
        document.querySelectorAll('.view-section').forEach(el => {
            el.classList.add('hidden');
        });
        
        // Tampilkan yang dipilih
        document.getElementById(`view-${viewId}`).classList.remove('hidden');

        // Update warna tombol navigasi
        document.querySelectorAll('.nav-btn').forEach(btn => {
            if(btn.dataset.target === viewId) {
                btn.classList.add('text-brand-600');
                btn.classList.remove('text-gray-400');
            } else {
                btn.classList.remove('text-brand-600');
                btn.classList.add('text-gray-400');
            }
        });

        // Jika buka list, render ulang agar data terbaru muncul
        if (viewId === 'list') {
            renderClientList();
        }
        
        // Jika buka home, update statistik
        if (viewId === 'home') {
            updateDashboard();
        }
    }

    // --- NOTIFIKASI CUSTOM ---
    function showNotification(title, message, isSuccess = true) {
        const modal = document.getElementById('notification-modal');
        const content = document.getElementById('notification-content');
        const titleEl = document.getElementById('notification-title');
        const messageEl = document.getElementById('notification-message');
        const iconDiv = content.querySelector('div');
        const icon = content.querySelector('i');

        titleEl.textContent = title;
        messageEl.textContent = message;

        if (isSuccess) {
            iconDiv.className = "w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4";
            icon.className = "fa-solid fa-check text-3xl text-green-500";
        } else {
            iconDiv.className = "w-16 h-16 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4";
            icon.className = "fa-solid fa-exclamation text-3xl text-red-500";
        }

        modal.classList.remove('hidden');
        setTimeout(() => {
            content.classList.remove('scale-95');
            content.classList.add('scale-100');
        }, 10);
    }

    function closeNotification() {
        const modal = document.getElementById('notification-modal');
        const content = document.getElementById('notification-content');
        
        content.classList.remove('scale-100');
        content.classList.add('scale-95');
        
        setTimeout(() => {
            modal.classList.add('hidden');
        }, 200);
    }

    // --- LOGIKA DATA & RENDERING ---
    // Format Tanggal Indonesia
    function formatDate(dateString) {
        const options = { year: 'numeric', month: 'short', day: 'numeric' };
        return new Date(dateString).toLocaleDateString('id-ID', options);
    }

    // Mendapatkan icon berdasarkan sumber
    function getSourceIcon(source) {
        switch(source.toLowerCase()) {
            case 'instagram': return '<i class="fa-brands fa-instagram text-pink-500"></i>';
            case 'facebook': return '<i class="fa-brands fa-facebook text-blue-600"></i>';
            case 'tiktok': return '<i class="fa-brands fa-tiktok text-black"></i>';
            case 'referensi': return '<i class="fa-solid fa-users text-green-500"></i>';
            case 'walk-in': return '<i class="fa-solid fa-person-walking text-orange-500"></i>';
            default: return '<i class="fa-solid fa-link text-gray-500"></i>';
        }
    }

    // Tambah Klien Baru
    function handleFormSubmit(event) {
        event.preventDefault();
        
        const name = document.getElementById('input-name').value;
        const source = document.getElementById('input-source').value;
        const date = document.getElementById('input-date').value;
        const orders = parseInt(document.getElementById('input-orders').value);

        if (!name || !source || !date) {
            showNotification('Error', 'Harap lengkapi semua data!', false);
            return;
        }

        const newClient = {
            id: Date.now(),
            name: name,
            source: source,
            date: date,
            repeatOrders: orders,
            lastUpdated: new Date().toISOString()
        };

        // Simpan ke array state
        clients.push(newClient);
        
        // Reset form
        document.getElementById('add-client-form').reset();
        document.getElementById('input-date').valueAsDate = new Date();

        showNotification('Berhasil!', `Data klien ${name} telah disimpan.`);
        
        // Update view di background
        updateDashboard();
        
        // Pindah ke daftar setelah delay dikit
        setTimeout(() => {
            closeNotification();
            showView('list');
        }, 1500);
    }

    // Tambah Repeat Order
    function addRepeatOrder(id) {
        const index = clients.findIndex(c => c.id === id);
        if (index !== -1) {
            clients[index].repeatOrders += 1;
            clients[index].lastUpdated = new Date().toISOString();
            
            showNotification('Repeat Order!', `Berhasil menambah order untuk ${clients[index].name}. Total order: ${clients[index].repeatOrders}`);
            
            updateDashboard();
            renderClientList();
        }
    }

    // --- UPDATE UI ---
    // Update Dashboard Data
    function updateDashboard() {
        const totalClients = clients.length;
        const totalOrders = clients.reduce((sum, client) => sum + client.repeatOrders, 0);

        document.getElementById('stat-total-clients').textContent = totalClients;
        document.getElementById('stat-total-orders').textContent = totalOrders;

        // Render 3 klien terbaru
        const recentList = document.getElementById('recent-clients-list');
        recentList.innerHTML = '';
        
        const sortedClients = [...clients].sort((a, b) => new Date(b.lastUpdated) - new Date(a.lastUpdated)).slice(0, 3);
        
        if (sortedClients.length === 0) {
            recentList.innerHTML = '<p class="text-center text-gray-500 text-sm py-4">Belum ada data klien.</p>';
            return;
        }

        sortedClients.forEach(client => {
            recentList.innerHTML += createClientCard(client);
        });
    }

    // Setup Filter Buttons
    function setupFilters() {
        const filterBtns = document.querySelectorAll('.filter-btn');
        filterBtns.forEach(btn => {
            btn.addEventListener('click', (e) => {
                // Remove active class from all
                filterBtns.forEach(b => {
                    b.classList.remove('bg-brand-600', 'text-white', 'active');
                    b.classList.add('bg-white', 'text-gray-600');
                });
                // Add active class to clicked
                e.target.classList.add('bg-brand-600', 'text-white', 'active');
                e.target.classList.remove('bg-white', 'text-gray-600');
                
                currentFilter = e.target.dataset.source;
                renderClientList();
            });
        });
    }

    // Render Full Client List with Search & Filter
    function renderClientList() {
        const searchQuery = document.getElementById('search-client').value.toLowerCase();
        const listContainer = document.getElementById('all-clients-list');
        listContainer.innerHTML = '';

        let filteredClients = clients.filter(client => {
            const matchSearch = client.name.toLowerCase().includes(searchQuery);
            const matchFilter = currentFilter === 'Semua' || client.source === currentFilter;
            return matchSearch && matchFilter;
        });

        // Urutkan berdasarkan yang paling sering order
        filteredClients.sort((a, b) => b.repeatOrders - a.repeatOrders);

        if (filteredClients.length === 0) {
            listContainer.innerHTML = `
                <div class="text-center py-10">
                    <div class="w-16 h-16 bg-gray-100 rounded-full flex items-center justify-center mx-auto mb-3">
                        <i class="fa-solid fa-box-open text-2xl text-gray-400"></i>
                    </div>
                    <p class="text-gray-500 font-medium">Tidak ada data ditemukan.</p>
                </div>
            `;
            return;
        }

        filteredClients.forEach(client => {
            listContainer.innerHTML += createClientCard(client);
        });
    }

    // Komponen HTML untuk Kartu Klien
    function createClientCard(client) {
        return `
            <div class="bg-white p-4 rounded-xl shadow-sm border border-gray-100 flex items-center justify-between transition hover:shadow-md">
                <div class="flex items-start space-x-3">
                    <div class="w-10 h-10 rounded-full bg-gray-50 border border-gray-100 flex items-center justify-center text-lg mt-1">
                        ${getSourceIcon(client.source)}
                    </div>
                    <div>
                        <h3 class="font-bold text-gray-800 text-[15px] leading-tight">${client.name}</h3>
                        <p class="text-xs text-gray-500 mt-1"><i class="fa-regular fa-calendar mr-1"></i> ${formatDate(client.date)}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <span class="inline-block px-2 py-0.5 bg-blue-50 text-brand-600 text-[10px] font-bold rounded-md border border-blue-100 uppercase">${client.source}</span>
                            <span class="text-xs font-semibold text-green-600 bg-green-50 px-2 py-0.5 rounded-md"><i class="fa-solid fa-rotate mr-1"></i>${client.repeatOrders} Order</span>
                        </div>
                    </div>
                </div>
                <button onclick="addRepeatOrder(${client.id})" class="h-10 px-3 bg-brand-50 text-brand-600 rounded-lg font-semibold text-sm hover:bg-brand-100 transition border border-brand-100 flex flex-col items-center justify-center">
                    <i class="fa-solid fa-plus text-[10px] mb-0.5"></i>
                    <span class="text-[10px] uppercase">Order</span>
                </button>
            </div>
        `;
    }
</script>
</body>
</html>
