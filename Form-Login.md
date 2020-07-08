     Tugas kali ini akan membuat Form Login beserta validasinya dengan menggunakan Codeigniter 4 dan Bootstrap 4. Untuk instalisasi CI 4 hanya perlu mendownloadnya di Google dan pilih V4, setelah itu download-lah template Bootstrap di Google juga. Setelah selesai berikut Langkah – langkahnya :

1. _Download_-lah _Codeingniter V4_ di _Google_ dan _download_-lah template _Bootstrap_ di _Google_ juga kemudian ekstrak-lah dan akan tampak seperti 
   pada gambar dibawah ini.
   ![1](https://user-images.githubusercontent.com/62320002/86557950-13f99980-bf82-11ea-968a-cad37577db2d.PNG)

2. Lalu _copy_-lah folder _CodeIgniter_ tersebut dan beri nama _login_, serta letakkan di dalam folder _xampp_ yang kemudian di letakkan pada folder 
  _htdocs_.
   ![2](https://user-images.githubusercontent.com/62320002/86557955-1825b700-bf82-11ea-99ec-dffd8fcbbbb3.PNG)

3. Jangan lupa untuk menjalankan _xampp_, klik _start_ pada _Apache_ dan _MySQL_.
   ![3](https://user-images.githubusercontent.com/62320002/86557960-1cea6b00-bf82-11ea-9f86-4819bd60a387.PNG)

4. Lalu bukalah _Visual Studio Code_ dan open folder _Bootstrap_ tadi.
   ![4](https://user-images.githubusercontent.com/62320002/86557968-22e04c00-bf82-11ea-8ea1-8081e95ce8a1.PNG)

5. Kemudian ketiklahlah _localhost/login/_ di _Google_.
   ![5](https://user-images.githubusercontent.com/62320002/86557978-2a9ff080-bf82-11ea-847d-58c3a739a8c1.PNG)

6. Maka kemudian akan tampil hasil seperti pada gambar dibawah ini.
   ![6](https://user-images.githubusercontent.com/62320002/86557981-2ecc0e00-bf82-11ea-8471-142f22f27e00.PNG)

7. Setelah itu bukalah _PHPMyAdmin_ dan disini akan mulai membuat database yang diperlukan. Buatlah database dengan nama _login_.
   ![7](https://user-images.githubusercontent.com/62320002/86557989-32f82b80-bf82-11ea-925e-55e7c84a9e4f.PNG)

8. Kemudian buatlah table dengan nama _user_ yang terdiri dari 6 kolom.
   ![8](https://user-images.githubusercontent.com/62320002/86557994-37244900-bf82-11ea-8d55-ca093a41753e.PNG)

9. Lalu isilah keterangan pada setiap kolom seperti pada gambar dibawah ini.
   ![9](https://user-images.githubusercontent.com/62320002/86557999-3a1f3980-bf82-11ea-89f3-602290167c91.PNG)

10. Klik _save_ dan setelah itu akan muncul tampilan seperti pada gambar dibawah ini.
    ![tabelbaru](https://user-images.githubusercontent.com/62320002/86558303-350eba00-bf83-11ea-96b1-51a3ed7bc29b.PNG)

11. Lalu bukalah file _App.php_, ubahlah _URL_-nya menjadi _http://localhost/login/public/_.
    ![11](https://user-images.githubusercontent.com/62320002/86558314-3cce5e80-bf83-11ea-9ece-40d3724e28b7.PNG)

12. Kemudian bukalah file _Database.php_, pada code _database_ diisi dengan _login_ sesuai dengan nama yang telah dibuat tadi.
    ![12](https://user-images.githubusercontent.com/62320002/86558319-3f30b880-bf83-11ea-952c-3d10021a8ae1.PNG)

13. Pada bagian _.env_ di _CI ENVIRONMENT_ diubah menjadi _development_.
    ![13](https://user-images.githubusercontent.com/62320002/86558321-4061e580-bf83-11ea-9cfb-33688273fded.PNG)

14. Setelah itu buatlah folder baru dengan nama _template _yang diletakkan pada folder _public_ didalam folder _login_.
    ![14](https://user-images.githubusercontent.com/62320002/86558322-422ba900-bf83-11ea-8166-8bebb9248a5d.PNG)

15. Lalu buatlah file baru didalam folder _template_ tersebut seperti dibawah ini. Yaitu _content.php_, _footer.php_, _header.php_, dan _wrapper.php_.
    ![15](https://user-images.githubusercontent.com/62320002/86558335-46f05d00-bf83-11ea-8d28-157e391d7ad1.PNG)

16. Kemudian isilah code pada file _header.php_ seperti pada gambar dibawah ini.
    ![16](https://user-images.githubusercontent.com/62320002/86558338-48ba2080-bf83-11ea-8408-dedb444fe86d.PNG)

17. Setelah itu isilah code pada file _footer.php_ seperti pada gambar dibawah ini.
    ![17](https://user-images.githubusercontent.com/62320002/86558341-4a83e400-bf83-11ea-98ea-1f5459f1febe.PNG)

18. Selanjutnya isilah code pada file _login.php_ seperti pada gambar dibawah ini.
    ![18](https://user-images.githubusercontent.com/62320002/86558347-4ce63e00-bf83-11ea-9ece-146ee68ee562.PNG)

19. Lanjut isilah code pada file _content.php_ seperti pada gambar dibawah ini.
    ![19](https://user-images.githubusercontent.com/62320002/86558360-54a5e280-bf83-11ea-825e-0bf60438031d.PNG)

20. Dan isilah code pada file _wrapper.php_ seperti pada gambar dibawah ini.
    ![20](https://user-images.githubusercontent.com/62320002/86558364-57083c80-bf83-11ea-937b-92043d873aa4.PNG)

21. Setelah itu isilah code pada file _user.php_ seperti pada gambar dibawah ini.
    ![21](https://user-images.githubusercontent.com/62320002/86558371-596a9680-bf83-11ea-9e0b-5182639d008b.PNG)

22. Kemudian ketiklah _localhost/login/public_ di _Google_ dan akan muncul tampilan _Form Login_ seperti pada gambar dibawah ini.
    ![22](https://user-images.githubusercontent.com/62320002/86558374-5b345a00-bf83-11ea-8388-6b0b77d0b0f1.PNG)

23. Berikut merupakan code yang ada pada file _user.php_ yang dibagian _title_ diisi dengan _$title;_.
    ![23](https://user-images.githubusercontent.com/62320002/86558376-5e2f4a80-bf83-11ea-96bf-7f268e947776.PNG)

24. Berikut merupakan code yang ada pada file _header.php_.
    ![24](https://user-images.githubusercontent.com/62320002/86558379-612a3b00-bf83-11ea-8799-95749655fbc2.PNG)

25. Berikut merupakan code yang ada pada file _footer.php_.
    ![25](https://user-images.githubusercontent.com/62320002/86558387-638c9500-bf83-11ea-9d12-e051f9bee4ba.PNG)

26. Tampilan _Form Login_ sebelum gambar logo ditambahkan pada code.
    ![26](https://user-images.githubusercontent.com/62320002/86558484-a2bae600-bf83-11ea-9295-c8a20fefbe75.PNG)

27. Tampilan _Form Login_ akan tampak seperti pada gambar dibawah ini, lalu akan dilakukan penghapusan login via _social media_, maka tampilan code-nya 
    akan tampak pada penjelasan setelah ini.
    ![27](https://user-images.githubusercontent.com/62320002/86558489-a64e6d00-bf83-11ea-891e-ced3f92c2087.PNG)

28. Berikut merupakan code yang ada pada file _login.php_.
    ![28](https://user-images.githubusercontent.com/62320002/86558491-a9495d80-bf83-11ea-887e-28f186ced09e.PNG)

29. Kemudian tampilan _Form Login_ akan tampak seperti pada gambar dibawah ini.
    ![29](https://user-images.githubusercontent.com/62320002/86558492-ac444e00-bf83-11ea-944e-49a7f2141e2e.PNG)

30. Berikut merupakan code yang ada pada file _user.php_ yang mana menambahkan fungsi _Register_.
    ![30](https://user-images.githubusercontent.com/62320002/86558495-af3f3e80-bf83-11ea-8564-a26c5fac3575.PNG)

31. Lalu akan terlihat tampilan _Register_ seperti pada gambar dibawah ini jika user mengetik _localhost/login/public/user/register_, atau jika user 
    mengklik _Create Account_ yang ada dibagian bawah _Form Login_.
    ![33](https://user-images.githubusercontent.com/62320002/86558775-7d7aa780-bf84-11ea-8629-aa66b6f6d0b5.PNG)

32. Berikut merupakan code yang ada pada file _user.php_.
    ![34](https://user-images.githubusercontent.com/62320002/86558784-82d7f200-bf84-11ea-8f5c-708a870c405c.PNG)

33. Berikut merupakan code yang ada pada file _user.php_.
    ![35](https://user-images.githubusercontent.com/62320002/86558788-853a4c00-bf84-11ea-913a-f5db8fcf5a67.PNG)

34. Kemudian akan muncul tampilan halaman _Register_, lalu isilah data sesuai dengan keinginan user dan klik _Register_ jika sudah mengisi semua kolom.
    ![36](https://user-images.githubusercontent.com/62320002/86558791-88353c80-bf84-11ea-9e06-031c21d6632f.PNG)

35. Berikut adalah hasil yang akan muncul pada tabel database jika user sudah melakukan _Create Account_, sehingga user selanjutnya bisa login dengan 
    memasukkan _Email_ dan _Password_ sesuai dengan yang diinputkan ketika melakukan _Register_ tadi.
    ![37](https://user-images.githubusercontent.com/62320002/86558795-89666980-bf84-11ea-8b9f-651c70208988.PNG)

36. Ini merupakan code pada file_ menu1.css_ yang merupakan file css dari halaman _index.html_.
    ![38](https://user-images.githubusercontent.com/62320002/86558798-8b302d00-bf84-11ea-8d4b-35185a23feb4.PNG)

37. Berikut code yang ada pada file _index.html_ yang mana halaman ini akan muncul jika ketika login memasukkan _Email_ dan _Password _yang benar.
    ![39](https://user-images.githubusercontent.com/62320002/86558802-8ec3b400-bf84-11ea-8326-60278929e46e.PNG)

38. Berikut ini adalah tampilan untuk _Form Login_.
    ![login](https://user-images.githubusercontent.com/62320002/86558815-984d1c00-bf84-11ea-995b-2fd3f44fcc79.PNG)

39. Berikut ini adalah tampilan untuk _Create Account_ atau _Register_ yang mana berfungsi untuk membuat sebuah akun agar user bisa login.
    ![register](https://user-images.githubusercontent.com/62320002/86558821-9aaf7600-bf84-11ea-8c9f-a305424b171b.PNG)

40. Jika saat login memasukkan _Password_ yang salah, maka akan muncul tampilan seperti pada gambar dibawah ini.
    ![paswordsalah](https://user-images.githubusercontent.com/62320002/86933389-b1142800-c164-11ea-9c44-90f0eeba785a.PNG)

41. Jika saat login memasukkan _Email_ yang salah, maka akan muncul tampilan seperti pada gambar dibawah ini.
    ![email salah](https://user-images.githubusercontent.com/62320002/86933451-bc675380-c164-11ea-8a88-338d4a0b9ade.PNG)

42. Jika saat login memasukkan _Email_ dan _Password_ yang salah, maka akan muncul tampilan seperti pada gambar dibawah ini.
    ![salahsemua](https://user-images.githubusercontent.com/62320002/86933430-b8d3cc80-c164-11ea-8a62-d3a4ab946a89.PNG)

43. Jika _Email_ dan _Password_ yang dimasukkan benar dan sesuai dengan yang diinputkan saat _Create Account_, maka akan tampil halaman seperti pada 
    gambar dibawah ini.
    ![indext](https://user-images.githubusercontent.com/62320002/86558837-a438de00-bf84-11ea-9535-cc1ea92be919.PNG)
