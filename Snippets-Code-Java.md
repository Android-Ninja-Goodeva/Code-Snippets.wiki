Welcome in my Snippets Code Java Wiki!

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

# B. Java Functions
Berikut merupakan implementasi f`unction-function` yang sudah kami pelajari untuk penggunaan beberapa aplikasi, dimana function-function ini sangat membantu `pengembangan aplikasi` yang pernah kami kerjakan, sebagai berikut

### 1. Membuat Unit Testing
Dari situs resmi `Google Android Developoer`, Unit Testing merupakan, 

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/informasi-unit-testing.PNG)

#### **a. Sesuaikan Library pada `build.gradle` pada project `Android Studio IDE` kita**

Apa yang harus di perhatikan? Di file `build.gradle` tingkat teratas aplikasi, tentukan library berikut sebagai dependensi:

```.build.gradle
    dependencies {
        // Required -- JUnit 4 framework
        testImplementation 'junit:junit:4.12'
        // Optional -- Robolectric environment
        testImplementation 'androidx.test:core:1.0.0'
        // Optional -- Mockito framework
        testImplementation 'org.mockito:mockito-core:1.10.19'
    }
```

#### **b. Menyertakan Dependency Framework**

Jika pengujian Kita berinteraksi dengan beberapa dependensi framework Android, atau berinteraksi dengan dependensi tersebut secara kompleks, gunakan artefak Robolectric yang diberikan oleh Pengujian AndroidX. Robolectric menjalankan kode framework Android asli dan kode framework native palsu di JVM lokal atau di perangkat sebenarnya.

Contoh berikut menunjukkan cara membuat pengujian unit yang menggunakan Robolectric:

Masih pada file `app/build.gradle` tambahkan / sesuaikan seperti tampak pada snippet kode dibawah ini

```.build.gradle
    android {
        // ...
        testOptions {
            unitTests.includeAndroidResources = true
        }
    }
```

#### **c. Menyertakan dependensi tiruan**

Secara default, Plugin Android untuk Gradle menjalankan pengujian unit lokal Kita terhadap versi modifikasi library android.jar, yang tidak berisi kode aktual. Sebagai gantinya, metode yang memanggil ke class Android dari pengujian unit Kita akan memunculkan pengecualian. Perilaku ini memastikan Kita hanya menguji kode Kita dan tidak bergantung pada perilaku tertentu dari platform Android (yang belum dibuat atau ditiru secara eksplisit). 

Simplenya kita men-test function / sebuah kode tertentu di class / activity pada aplikasi kita ke dalam unit testing kita

Masih pada file yang sama seperti diatas, sesuaikan snippet kodingan berikut

```.build.gradle
    android {
      ...
      testOptions {
        unitTests.returnDefaultValues = true
      }
    }
```

Sumber atau referensi : [Membuat Unit Testing - Google Android Developer](https://developer.android.com/training/testing/unit-testing/local-unit-tests?hl=id&authuser=2)

Pada dasarnya, `Unit testing` ketika project android `dibuat pertama kali` di Android Studio itu akan otomatis dibuatkan package khusus untuk `unit test` yaitu seperti tampak pada gambar dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/project-android.png)

#### **d. Membuat class untuk Unit Testing Mandiri**

Untuk dapat menguji coba kodingan kita dengan unit test, alangkah baiknya kita buat lebih dahulu class tersendiri yang kita akan buat untuk menguji kodingan kita

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/step-membuat-class-unit-test.png)

Untuk membuat class tersebut, `(1)` kita klik kanan pada package `id.septiyadi.unittestingandroid (test)` pastikan pada package yang memiliki lable `(test)` artinya memang khusus untuk melakukan testing disini, `(2)` Pilih `New` `(3)` Pilih `Java Class`, kemudian berikan nama seperti tampak pada gambar dibawah ini / sesuaikan dengan kebutuhan

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/membuat-file-unit-test-class.PNG)

Pilih tipe file `Class`, jika sudah tekan `Enter` pada keyboard, dan berikut adalah hasilnya

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/result-membuat-class-unitest.PNG)

Done disini kita sudah dapat bekerja dan melakukan Unit Testing kodingan disini, tanpa harus debug aplikasi yang lumayan lama, disini kita dapat mempersingkat waktu dengan fokus 1 tujuan

#### **e. Mengeksekusi Function dalam Class Unit Test**

Diatas kita sudah membuat Class untuk melakukan Unit Testing Kodingan, selanjutnya kita akan menambahkan sebuah function test dengan annotation `@Test` pada module tersebut agar dapat dieksekusi untuk melakukan testing,

Pastikan menambahkan Annotation @Test seperti dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/annotation-test.PNG)

Berikut snippet dari kodingan 

```.java
    @Test
    public void printOutHallo() {
        System.out.println("Hallo, ini function pertama saya dalam Unit Test!");
    }
```

Untuk menjalankannya / mengeksekusinya cukup simple, yaitu dengan menekan tombol / icon `Run` pada `sisi kiri kodingan` / module function tersebut

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/run-test.PNG)

dan berikut hasil output dari eksekusinya

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/hasil-eksekusi-unit-test.PNG)

Kesimpulannya, untuk membuat sebuah function untuk menguji sebuah kodingan, harus ditambahkan `Annotation @Test` pada bagian atas module tersebut dibuat