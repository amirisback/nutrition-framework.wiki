## Disclaimer
Sebelum Memulai Silahkan Baca Dulu [How To Generate Project](https://github.com/amirisback/nutrition-framework/wiki/Generate-New-Project)

## Memulai Menggunakan Nutrition Framework

### Pembuatan Activity Class
1. Buka Module nutritionapp
2. Kemudian masuk sampai package mvvm, kemudian buat package baru, sebagai contoh : vitamina. seperti gambar dibawah ini.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-activity-class/img-pembuatan-activity-class-01.png?raw=true)
3. Setelah itu klik kanan pilih create empty activity
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-activity-class/img-pembuatan-activity-class-02.png?raw=true)
4. Beri nama dengan contoh MainVitaminActivity, tunggu sampai proses selesai.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-activity-class/img-pembuatan-activity-class-03.png?raw=true)
5. Setelah proses build gradle selesai ubah activity tersebut menjadi seperti gambar dibawah ini. Setalah mengubahnya, terdapat 2 fungsi kosong yaitu setupViewModel() dan setupUI(). Anda dapat memanggil component UI XML ID anda didalam fungsi setupUI() tersebut.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-activity-class/img-pembuatan-activity-class-04.png?raw=true)

### Pembuatan Fragment Class
1. Sama seperti pembuatan activity class bedanya adalah disini kita memilih fragment.
2. Setelah membuat fragment class, maka ubah seperti code dibawah ini, fungsinya juga sama seperti pada activity
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-fragment-class/img-pembuatan-fragment-class-01.png?=raw)

### Pembuatan ViewModel Class
1. Buat Class Baru dengan contoh nama : MainVitaminViewModel
2. Kemudian Extend clas tersebut terhadap BaseViewModel seperti gambar dibawah ini
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-viewmodel-class/img-pembuatan-viewmodel-class-01.png?raw=true)
3. Setelah selesai jangan lupa tambahkan dependency injection pada class ViewModelModule.kt seperti contoh di bawah ini
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-viewmodel-class/img-pembuatan-viewmodel-class-02.png?raw=true)
4. ViewModel Selesai Dibuat

### Pemanggilan Fungsi Vitamin
1. Buka ViewModel yang sudah di buat, kemudian buat fungsi seperti contoh di bawah ini dengan nama fungsi getVitaminA()
2. Setelah itu panggil variable repository, kemudian tambahkan “.” Setelah repository akan banyak sekali muncul suggestion fungsi yang sudah di buat, seperti contoh di bawah ini, isikan parameter sesuai permintaan dari fungsi tersebut.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-calling-vitamin-function/img-calling-vitamin-function-01.png?raw=true)
3. Kemudian seperti ini contoh setelah pemanggilan fungsi selesai.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-calling-vitamin-function/img-calling-vitamin-function-02.png?raw=true) 
4. Tambahkan variable livedata agar data dapat update secara otomatis saat proses update dari server dengan cara menambahkan NutriSingleLiveEvent seperti contoh di bawah. Beberapa fungsi sudah menjadi bawaan dari nutritionframework sehingga kita tidak perlu membuat variable baru lagi.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-calling-vitamin-function/img-calling-vitamin-function-02.png?raw=true)
5. ViewModel Selesai

Pembuatan Tampilan Sederhana Menggunakan NutriRecyclerView
1.	Buka Layout XML, contoh disini adalah activity_main_vitamin.xml pada folder res
2.	Kemuadian ubah code xml awal menjadi seperti gambar ini.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-tampilan-class/img-pembuatan-tampilan-class-01.png?raw=true)
3.	Pembuatan Xml Layout dengan NutriRecyclerView Selesai
4.	Kembali ke Activity dan membuat adapter untuk NutriRecyclerView dengan membuat variable dengan nilai kembalian INutriViewAdapter<TipeData> disini kita menggunakan VitaminContent, sehingga menjadi INutriViewAdapter<VitaminContent>, untuk contoh lengkapnya seperti gambar dibawah ini.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-tampilan-class/img-pembuatan-tampilan-class-01.png?raw=true)
5.	Setelah selesai membuat adapter selanjutnya kita membuat fungsi setup untuk NutriRecyclerView dengan cara seperti gambar dibawah ini.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-tampilan-class/img-pembuatan-tampilan-class-02.png?raw=true)
6.	Kita inisiasi ViewModel yang sudah kita buat sebelumnya dengan cara seperti ini. 
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-tampilan-class/img-pembuatan-tampilan-class-03.png?raw=true)

```kotlin
private val mainVitaminViewModel: MainVitaminViewModel by viewModel()
```

7.	Kita panggil viewModelnya dengan cara memanggil mainVitaminViewModel tadi didalam setupViewModel(). Seperti contoh di gambar ini.
![](https://raw.githubusercontent.com/amirisback/nutrition-framework/master/docs/pengganti-sidang/image-user-manual-code-protocol/img-pembuatan-tampilan-class/img-pembuatan-tampilan-class-04.png?raw=true)
8.	Aplikasi Selesai di implementasikan

