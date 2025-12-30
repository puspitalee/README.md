🎩 HandsMen Threads: Elevating Salesforce Automation
Solusi CRM Modern untuk Revolusi Industri Fashion Pria

📖 Deskripsi Project
HandsMen Threads adalah sebuah inovasi sistem manajemen data berbasis Salesforce yang dirancang untuk merevolusi operasional bisnis dan mempererat hubungan dengan pelanggan. Project ini fokus pada pembangunan model data yang kokoh serta otomatisasi proses bisnis yang menjamin integritas data langsung dari antarmuka pengguna (UI).

🚀 Fitur Unggulan & Otomatisasi
Project ini mengintegrasikan berbagai alur kerja cerdas untuk efisiensi maksimal:

Dynamic Loyalty Program: Status loyalitas pelanggan (Gold, Silver, Bronze) diperbarui secara otomatis berdasarkan riwayat pembelian menggunakan Scheduled Flow setiap pukul 02:00 AM.

Automated Order Confirmations: Pengiriman email konfirmasi otomatis segera setelah pesanan divalidasi untuk meningkatkan engagement pelanggan.

Proactive Stock Alerts: Notifikasi email otomatis kepada tim gudang jika stok unit berada di bawah 5, mencegah terjadinya stockout.

Scheduled Bulk Order Updates: Pemrosesan pesanan massal setiap tengah malam untuk sinkronisasi catatan finansial dan penyesuaian inventaris secara akurat.

🛠️ Arsitektur Teknis
Custom Data Model: Implementasi objek khusus seperti HandsMen_Customer__c dan HandsMen_Order__c untuk struktur data yang terpersonalisasi.

Apex Logic: Penggunaan Apex Classes seperti InventoryBatchJob dan OrderTriggerHandler untuk menangani logika bisnis yang kompleks.

Data Integrity: Validasi sistem pada level UI untuk memastikan akurasi data yang krusial bagi pengambilan keputusan bisnis.

📂 Struktur Repositori
Semua komponen metadata Salesforce tersimpan dalam folder: force-app/main/default/
