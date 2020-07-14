### Pada praktikum kali ini akan membuat _CRUD_ yang berhubungan dengan _Form Login_ pada praktikum sebelumnya. Untuk membuat _CRUD_ dengan _Codeigniter_ dan _Modal Bootstrap_, yang diperlukan adalah:

1. _Codeigniter v4.0.2_
2. _JQuery v3.4.1 (https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css)_
3. _Bootstrap v4.4.x (https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css)_

### Berikut adalah cara-caranya:

1. Jangan lupa untuk menjalankan _xampp_ terlebih dahulu, klik _start_ pada _Apache_ dan _MySQL_.
   ![1](https://user-images.githubusercontent.com/62320002/87394511-168b6d00-c5da-11ea-91f0-7b52f63cb914.PNG)

2. Lalu buatlah 3 buah file baru pada folder _Controllers_ dengan nama _user_login.php_, pada folder _Models_ dengan nama _user_model.php_, dan pada folder _Views_ dengan nama _user_view.php_.

   ![2](https://user-images.githubusercontent.com/62320002/87394521-19865d80-c5da-11ea-80d2-84a64d5e347c.PNG)

3. Berikut adalah code pada file _user_model.php_.
   ![3](https://user-images.githubusercontent.com/62320002/87395462-a2ea5f80-c5db-11ea-8195-982234626c1b.PNG)

4. Berikut adalah code pada file _user_login.php_.
   ![4](https://user-images.githubusercontent.com/62320002/87394534-1d19e480-c5da-11ea-8985-78d16c271996.PNG)
   ![5](https://user-images.githubusercontent.com/62320002/87394544-1f7c3e80-c5da-11ea-8c34-18ba2af24cab.PNG)

5. Berikut adalah code pada file _user_view.php_.
   ![6](https://user-images.githubusercontent.com/62320002/87394563-23a85c00-c5da-11ea-8186-7da7d9696f89.PNG)
   ![7](https://user-images.githubusercontent.com/62320002/87394573-26a34c80-c5da-11ea-8182-fe618405e498.PNG)
   ![8](https://user-images.githubusercontent.com/62320002/87394586-2a36d380-c5da-11ea-9eb8-edc5fcc2cc80.PNG)
   ![9](https://user-images.githubusercontent.com/62320002/87394593-2c992d80-c5da-11ea-985c-af3e6fa76a8d.PNG)
   ![10](https://user-images.githubusercontent.com/62320002/87394600-2efb8780-c5da-11ea-806b-97a77a3b0f6d.PNG)
   ![11](https://user-images.githubusercontent.com/62320002/87394606-315de180-c5da-11ea-80cb-6b18edb76e75.PNG)

6. Pada file _login.php_ yang telah dibuat pada praktikum sebelumnya ubahlah sedikit codenya menjadi seperti pada gambar dibawah ini, yaitu pada code 
  _echo"<script>document,location.href='user_login/index'</script>";_.
   ![12](https://user-images.githubusercontent.com/62320002/87401095-e2b54500-c5e3-11ea-8a1e-379ac945aa4f.PNG)

7. Kemudian ketiklah di _Google_ yaitu _localhost/login/public/user_login/index_ dan akan muncul tampilan seperti pada gambar dibawah ini yang menandakan code-code diatas telah benar dan selanjutnya akan mencoba untuk melakukan _Create_, _Edit_, dan _Delete_.
   ![tampilan user](https://user-images.githubusercontent.com/62320002/87404567-80127800-c5e8-11ea-8c9c-984baed3d7ae.PNG)

8. Berikut adalah tampilan yang akan muncul jika mengklik button _Add User_.
   ![tampilan add user](https://user-images.githubusercontent.com/62320002/87404602-8d2f6700-c5e8-11ea-93d9-553394608f54.PNG)

9. Berikut adalah tampilan yang akan muncul jika mengklik button _Edit_.
   ![tampilan edit](https://user-images.githubusercontent.com/62320002/87404612-8f91c100-c5e8-11ea-9d17-fafe0e34d27b.PNG)

10. Berikut adalah tampilan yang akan muncul jika mengklik button _Delete_.
    ![tampilan delete](https://user-images.githubusercontent.com/62320002/87404619-93254800-c5e8-11ea-99d2-ac5f44a84aa6.PNG)

11. Berikut adalah tampilan percobaan melakukan edit data pada user _Jo_, disini yang akan diedit atau diganti adalah nama belakangnya yang semula 
   _Alexander_ menjadi _Arthur_.
    ![tampilan edit arthur](https://user-images.githubusercontent.com/62320002/87404684-a89a7200-c5e8-11ea-8421-e541bee9928a.PNG)

12. Setelah klik _Update_ maka akan muncul tampilan seperti pada gambar dibawah ini, terlihat bahwa nama belakangnya telah berubah menjadi _Arthur_.
    ![tampilan berubah jo](https://user-images.githubusercontent.com/62320002/87404698-adf7bc80-c5e8-11ea-9252-adcc71d5573d.PNG)

13. Selanjutnya melakukan percobaan menambah user baru. Klik button _Add User_, lalu isilah _First Name_, _Last Name_, _Email_, dan _Password_ sesuai 
    dengan keinginan user seperti pada gambar dibawah ini.
    ![tampilan add user martin](https://user-images.githubusercontent.com/62320002/87404721-b3ed9d80-c5e8-11ea-8dbc-f41f1ca96e85.PNG)

14. Setelah itu klik _Save_ dan berikut adalah tampilan _Add User_ ketika user _Martin Garrix_ telah ditambahkan.
    ![tampilan martin](https://user-images.githubusercontent.com/62320002/87404733-b7812480-c5e8-11ea-9409-73679856a79d.PNG)

15. Jika menghapus user _Martin_ maka akan muncul tampilan seperti pada gambar dibawah ini (kembali pada tampilan seperti pada No.12).
    ![tampilan berubah jo](https://user-images.githubusercontent.com/62320002/87404743-bbad4200-c5e8-11ea-819e-c13205cfe867.PNG)