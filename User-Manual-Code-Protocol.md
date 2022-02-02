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

### Detail Module
Terdapat 4 module besar utama, terdiri dari buildSrc, nutritionapp, nutritioncore, nurtitionframework.
1. buildSrc, merupakan module yang berisi Setting utama dari main project, module ini berguna sebagai inti dari project untuk keperluan publikasi di playstore
2. nutritionapp, merupakan module yang berisi main source code utama dari aplikasi, semua source code pada module ini akan di proses kedalam aplikasi yang dijalankan
3. nutritioncode, merupakan module yang berisi serangkaian fungsi utama dari aplikasi dimana module ini dapat di delegasikan kedalam project lain sebagai library dan dapat di proses pada project desktop dan android
4. nutritionframework, merupakan module yang berisi serangkaian fungsi utama dari aplikasi dimana module ini dapat di delegasikan kedalam project lain sebagai library dan hanya dapat di proses pada project android

### Detail Module buildSrc
Terdapat 2 Main Class utama yaitu ProjectSetting.kt dan Dependency.kt, Fungsi dari ProjectSetting.kt adalah class yang berisi keperluan untuk publikasi di playstore, sedangkan Dependency.kt adalah class yang berisi version number dari setiap library google yang dibutuhkan.

### Detail Module NutritionCore
Pada module ini fungsi dasar yang terbuat dengan Bahasa kotlin tanpa menggunakan library bawaan dari Google Developer Android, sehingga module ini bisa digunakan atau diproses pada project desktop dan project android. Berikut beberapa fungsi penting yang terdapat pada NutritionCore :
- ConsumeNewsApi
- ConsumeTheMealDbApi
- NutritionApi
- NutriApiClient
- NutriResponse

### Detail Module NutritionFramework
Pada module ini berfokus pada widget dan tampilan dari fungsi android sendiri. sehingga module ini hanya bisa digunakan atau diproses pada project android. Berikut beberapa fungsi penting yang terdapat pada NutritionFramework :
- Layout Xml
- Colors.xml
- Dimens.xml
- Styles.xml
- Widget dan Abstract Class

### Detail Module NutritionApp
Pada Modul ini merupakan module yang berisi main source code utama dari aplikasi, semua source code pada module ini akan di proses kedalam aplikasi yang dijalankan, Berikut component utama yang ada dalam NutritionApp :
-	Letak Activity, Fragment, dan ViewModel untuk aplikasi terdapat dalam package mvvm
-	Letak Untuk Data terdapat dalam package sources

