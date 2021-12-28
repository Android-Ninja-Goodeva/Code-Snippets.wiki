Welcome in my Snippets Wiki!

# A. Java Logging Expectation
Berikut merupakan beberapa potongan kodingan untuk menampilkan output ke dalam log ada beberapa cara dan metode

### 1. Membuat Logger dan Mengidentifikasi Class kedalam Output

```.java
// Define diluar method (ex: onCreate), context masih dalam 1 class
private static final Logger LOG = LoggerFactory.getLogger(AbstractChartFragment.class);

// Tambahkan blok kode ini jika di dalam Abstract class, jika hanya activity atau fragment tidak perlu di define
@Override
public abstract String getTitle();

// Lakukan Mengambilan Log dengan contoh seperti ini di mana kita ingin trace data tertentu
LOG.info("" + getTitle() + ": number of samples:" + samples.size());
```
berikut outputnya
```.shell
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
```