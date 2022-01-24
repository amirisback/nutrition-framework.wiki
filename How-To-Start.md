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
