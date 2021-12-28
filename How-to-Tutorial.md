Welcome to the How to Tutorial wiki!

# A. How to Part #1
Berikut merupakan tutorial bagian #1 yang membahas beberapa tips dan trik 

### 1. Mengubah `Terminal (CMD)` di Windows 10 pada `Android Studio IDE` menjadi `Git Bash`

Pada dasarnya `Terminal / CMD` pada Android Studio IDE di Windows 10 itu default di set ke `cmd.exe`

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/to-setup-first.PNG)

Dan jika kita `memanggil terminal` dalam `Android Studio IDE` kita, maka akan tampak seperti gambar dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/tampilan-terminal-di-as.PNG)

Ada beberapa alasan kenapa kita mengubah dari `CMD` ke `Git Bash`, karena `tidak memungkinkannya beberapa command yang di eksekusi, khususnya dalam bekerja dengan git melalui shell`

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/cmd-as.PNG)

#### **a. Mengubah Jalur Path access ke `Bash.exe` dari `Git`**

Pada bagian ini, klik icon Folder pada field `Shell Path`, kemudian akan muncul kotak dialog

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/setup-to-git-bash.PNG)

Kemudian arahkan ke file `bash.exe`, yang berada di path `C:\Program Files\Git\bin`, Pilih lalu kemudian tekan `OK`, Pastikan tampak seperti gambar dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/accept-setup-git-bash.PNG)

#### **b. Menjalankan Git bash pada Android Studio IDE**

`Apply` kemudian `tekan OK` untuk menyetujui perubahan, Kemudian ketika kita memanggil Terminal di Android Studio IDE kita akan tampak seperti dibawah ini

![](https://github.com/Android-Ninja-Goodeva/Code-Snippets/blob/master/captures/setup-to-git-bash-done.PNG)

Kesimpulannya, terkadang melakukan beberapa command di CMD tidak support dibanding menjalankannya di git Bash, seperti command operasi AND, OR atau yang lainnya