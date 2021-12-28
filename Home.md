Welcome to the Code-Snippets wiki!

### Java Logging Expectation

```.java
// Define diluar method (ex: onCreate), context masih dalam 1 class
private static final Logger LOG = LoggerFactory.getLogger(AbstractChartFragment.class);

@Override
public abstract String getTitle();

// Lakukan Mengambilan Log dengan contoh seperti ini
LOG.info("" + getTitle() + ": number of samples:" + samples.size());
```
berikut outputnya
```.shell
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
I/nodomain.freeyourgadget.gadgetbridge.activities.charts.AbstractChartFragment: Activity: number of samples:1442
```