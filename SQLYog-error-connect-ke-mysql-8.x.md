jika mengalami masalah koneksi dari sqlyog ke mysql 8.0, jalankan perintah dibawah ini:

```
1| use mysql 
2| ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '123456'; 
3| FLUSH PRIVILEGES;

```
[URL Sumber](https://www.rajlama.com.np/blog/solve-sqlyog-connection-error-error-no-2058-plugin-caching-sha2-password-could-not-be-loaded)