## project latihan_carouselview

### Widget Carousel Desain Material.

`CarouselView` menyajikan daftar item yang dapat digulir, yang masing-masing dapat berubah ukuran secara dinamis berdasarkan tata letak yang dipilih.

Material Design 3 memperkenalkan 4 tata letak carousel:

- Multi-browse: Tata letak ini menampilkan setidaknya satu item carousel besar, sedang, dan kecil secara bersamaan. Tata letak ini didukung oleh `CarouselView.weighted`.
- Tidak Terkandung (default): Tata letak ini menampilkan item yang bergulir ke tepi wadah. Tata letak ini didukung oleh `CarouselView`.
- Hero: Tata letak ini menampilkan setidaknya satu item besar dan satu item kecil secara bersamaan. Tata letak ini didukung oleh `CarouselView.weighted`.
- Layar penuh: Tata letak ini menampilkan satu item besar dari tepi ke tepi pada satu waktu dan bergulir secara vertikal. Tata letak layar penuh dapat didukung oleh kedua konstruktor.

Konstruktor default mengimplementasikan model tata letak tanpa wadah. Model ini menampilkan item yang bergulir ke tepi wadah, berperilaku serupa dengan `ListView` di mana semua turunannya berukuran seragam. `CarouselView.weighted` memungkinkan pengaturan ukuran item dinamis. Setiap item diberi bobot yang menentukan porsi area pandang yang ditempatinya. Konstruktor ini membantu membuat tata letak seperti multi-browse dan hero. Untuk mendapatkan tata letak layar penuh, jika `CarouselView` digunakan, atur `itemExtent` ke ukuran layar; jika `CarouselView.weighted` digunakan, atur `flexWeights` agar hanya memiliki satu integer dalam array.

- Cuplikan kode ini menunjukkan cara mendapatkan Carousel layar penuh vertikal dengan menggunakan itemExtent di CarouselView.

    Potongan kode di bawah ini menunjukkan cara mencapai korsel layar penuh vertikal yang sama dengan menggunakan flexWeights di CarouselView.weighted.

    ```dart
    Scaffold(
        body: CarouselView(
            scrollDirection: Axis.vertical,
            itemExtent: double.infinity,
            children: List<Widget>.generate(10, (int index) {
            return Center(child: Text('Item $index'));
            }),
        ),
    ),

    // ...

    Scaffold(
        body: CarouselView.weighted(
            scrollDirection: Axis.vertical,
            flexWeights: const <int>[1], // Or any positive integers as long as the length of the array is 1.
            children: List<Widget>.generate(10, (int index) {
            return Center(child: Text('Item $index'));
            }),
        ),
    ),
    ```
    Dalam `CarouselView.weighted`, bobot adalah proporsi relatif. Misalnya, jika bobot tata letaknya adalah [3, 2, 1], artinya item pertama yang terlihat menempati 3/6 area pandang; item kedua yang terlihat menempati 2/6 area pandang; item terakhir yang terlihat menempati 1/6 area pandang. Saat carousel bergulir, ukuran item terakhir secara bertahap berubah menjadi ukuran item sebelumnya. Akibatnya, ketika item pertama yang terlihat sepenuhnya berada di luar layar, item berikutnya akan mengikuti tata letak yang sama seperti sebelumnya. Penggunaan `CarouselView.weighted` membantu membangun tata letak multi-browse, hero, center-aligned hero, dan layar penuh, seperti yang ditunjukkan dalam spesifikasi Carousel.

    `CarouselController` digunakan untuk mengontrol `CarouselController.initialItem`, yang menentukan item pertama yang diperluas sepenuhnya ketika `CarouselView` atau `CarouselView.weighted` pertama kali ditampilkan. Hal ini mudah untuk CarouselView karena setiap item dalam tampilan memiliki ukuran tetap. Dalam `CarouselView.weighted`, misalnya, jika bobot tata letak adalah [1, 2, 3, 2, 1] dan item awal adalah 4 (item keempat), tampilan akan menampilkan item 2, 3, 4, 5, dan 6 dengan bobot 1, 2, 3, 2, dan 1 secara berurutan.

    Properti `CarouselView.itemExtent` harus bernilai non-null dan menentukan ukuran dasar item. Meskipun item biasanya mempertahankan ukuran ini, item pertama dan terakhir yang terlihat mungkin sedikit terkompresi saat digulir. Properti `shrinkExtent` mengontrol ukuran minimum yang diizinkan untuk item terkompresi ini.

Perbedaan utama antara **`CarouselView`** dan **`CarouselView.weighted`** terletak pada cara item ditampilkan dan proporsi ruang yang diberikan kepada tiap item di dalam tampilan carousel. Keduanya sama-sama digunakan untuk membuat tampilan carousel (geser ke kiri/kanan secara horizontal atau vertikal), tetapi ada perbedaan penting dalam layout dan distribusi ruangnya. Berikut penjelasan detailnya 👇

### 🌀 1. CarouselView — Versi Standar

#### 📌 Fungsi:
Menampilkan daftar item secara carousel biasa, di mana setiap item memiliki ukuran yang sama atau mengikuti ukuran konten secara otomatis.

#### 📊 Ciri-ciri:

- Semua item carousel punya ukuran seragam (misalnya semua punya lebar yang sama jika horizontal).

- Fokus pada scrolling atau swipe antar item.

- Umumnya cocok untuk gambar, kartu, atau widget yang punya ukuran konsisten.

- Contoh sederhana:

    ```dart
    CarouselView(
        itemExtent: 200, // ukuran setiap item tetap
        children: [
            Container(color: Colors.red),
            Container(color: Colors.green),
            Container(color: Colors.blue),
        ],
    )
    ```


#### 📌 Hasil:
Setiap item akan memiliki lebar 200px (atau sesuai itemExtent), sehingga semua item tampak rata dan seragam.

### ⚖️ 2. CarouselView.weighted — Versi Berbasis Bobot

#### 📌 Fungsi:
Menampilkan item dalam carousel dengan lebar atau tinggi yang ditentukan berdasarkan "bobot" (weight) dari masing-masing item. Artinya, ruang antar item bisa berbeda-beda tergantung bobotnya.

#### 📊 Ciri-ciri:

- Item tidak harus punya ukuran yang sama.

- Ukuran tiap item ditentukan oleh nilai weight.

- Cocok jika kamu ingin memberi penekanan atau prioritas pada item tertentu (misalnya item tengah lebih besar dari lainnya).

- Contoh:

    ```dart
    CarouselView.weighted(
        weights: const [1, 2, 1], // item ke-2 akan 2x lebih besar
        children: [
            Container(color: Colors.red),
            Container(color: Colors.green),
            Container(color: Colors.blue),
        ],
    )
    ```


#### 📌 Hasil:

- Item pertama dan ketiga akan punya lebar yang sama.

- Item kedua akan dua kali lebih lebar dari item pertama/ketiga.

- Total ruang dibagi sesuai proporsi: 1 + 2 + 1 = 4 bagian.

    - Item 1: 25%

    - Item 2: 50%

    - Item 3: 25%

#### 🔎 Perbandingan Singkat

|Fitur / Aspek	|CarouselView	|CarouselView.weighted|
|:--------------|:--------------|:--------------------|
📐 Ukuran item	|Seragam (tetap atau otomatis)	|Proporsional berdasarkan weight|
⚙️ Penentuan ukuran	|Ditentukan oleh itemExtent atau konten	|Ditentukan oleh array weights|
🔍 Fokus utama	|Menampilkan item secara konsisten	|Memberi penekanan ukuran pada item tertentu|
📊 Kegunaan umum	|Galeri gambar, kartu seragam	|Dashboard, perbandingan konten, atau tampilan dinamis|
🛠️ Tingkat kontrol ukuran	|Rendah	|Tinggi (dapat disesuaikan per item)|

#### 💡 Tips Penggunaan:

✅ Gunakan `CarouselView` jika semua item harus punya ukuran sama atau tidak perlu perbedaan visual.

✅ Gunakan `CarouselView.weighted` jika ingin item tertentu lebih menonjol atau proporsi ruang harus berbeda.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
