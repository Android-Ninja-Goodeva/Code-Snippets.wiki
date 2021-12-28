Welcome in my Snippets Wiki!

# A. Java Logging Expectation
Berikut merupakan beberapa potongan kodingan untuk menampilkan output ke dalam log ada beberapa cara dan metode

### 1. Membuat Logger dan Mengidentifikasi Class kedalam Output

```.java
// Define diluar method (ex: onCreate), context masih dalam 1 class
private static final Logger LOG = LoggerFactory.getLogger(AbstractChartFragment.class);

// Lakukan Mengambilan Log dengan contoh seperti ini di mana kita ingin trace data tertentu
LOG.info("" + getTitle() + ": number of samples:" + samples.size());
```
berikut outputnya
```.shell
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
```

### 2. Beberapa Tipe Log untuk Men-trace kodingan pada Logcat Android Studio
Dalam penerapannya terdapat beberapa tipe, yaitu Verbose, Error, Info, Debug, Warn dan Assert, kita akan coba beberapa penerapan ke semua tipe tersebut sesuai dengan kebutuhan kita

#### **a. Tipe Log `Error` dan `Info`**

Biasanya digunakan untuk `mentrace kodingan`, misal jika diperlukan kita ingin `melihat output data dari API` seperti tampak pada gambar dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/logcat-tipe-error.PNG)

Dan berikut merupakan potongan kodingan untuk penerapannya di Android Studio, `pastikan untuk melakukan logging` di semua tipe `harus ada di dalam class`, bukan `file java biasa`, karna `Log` merupakan `library bawaan dari Android Studio` sendiri

```.java
Log.e("Keyword", "Message");
```
Dengan `mendefinisikan keyword` yang unik, kita dapat men`cari` / men-`trace` kodingan atau data yang ingin `kita harapkan` dan dimunculkan ke logcat, seperti tampak gambar dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/search-keyword-log.PNG)

Klik pada bagian `Run`, kemudian tekan `CTRL + F` untuk melakukan mencarian, pastekan keyword yang kita maksudkan kedalam `field search area`

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/logcat-tracing.png)

```.java
Log.i("Keyword", "Message");
```