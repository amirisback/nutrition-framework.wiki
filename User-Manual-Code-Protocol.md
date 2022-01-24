## Disclaimer
Penelitian ini bertujuan untuk merancang framework yang mudah digunakan untuk pengembangan aplikasi android dengan topik permasalahan seputar gizi. Framework android ini terdiri dari 3 bagian utama yaitu UI / tampilan, data, method / fungsi. Terdapat 2 pengguna yang terdiri dari pengguna programmer dan pengguna akhir, pengguna programmer memanfaatkan untuk pengembangan aplikasi android, dan pengguna akhir memanfaatkan untuk menyelesaikan permasalahan gizi mereka. Framework di publikasikan menggunakan layanan dari jetpack.io agar pengembang android dapat menggunakannya dengan cara memasang di proyek coding aplikasi yang sedang di kembangkan.

## Kerangka Project 
### Library
Berikut diagram penjelasan mengenai source code yang dapat di implementasi kan terhadap project lain. Modul utama yang dapat di akses oleh project lain dengan bantuan jitpack.io sebagai perantara untuk mengenerate library yaitu Nutrition Core dan Nutrition Framework. Pada Nutrition Core berisi kumpulan data dan method function yang dapat di akses desktop application dan android application, sedangkan untuk Nutrition framework berisi sekumpulan android method function dan UI strucktur yang hanya dapat di panggil di android application dikarenakan modul Nutrition Framework merupakan turunan dari library bawaan Android Google.

![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/image/skeleton-component.png?raw=true)

### Main Project
Pada Main Project menggunakan Struktur MVVM dimana sesuai dengan anjuran dari Google Developer Android.

![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/image/android-architecture.png?raw=true)

## Setup Project
Untuk Detail Setup Project Bisa di [Klik Disini]()

## Penjelasan Detail Project
Untuk Penjelasan Detail Project Bisa di [Klik Disini]()