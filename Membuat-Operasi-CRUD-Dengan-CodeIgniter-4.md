Setelah sebelumnya membuat form login, selanjutnya membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Yang mana akan menggunakan database yang sebelumnya telah dibuat.

## 1. Membuat fungsi untuk menampilkan data
Langkah yang pertama yaitu membuat fungsi untuk menampilkan data yang ada di database. Buka `Mdl_user` yang berada di */app/model* kemudian tambahkan fungsi `get_user` seperti berikut.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/1.jpg)

## 2. Membuat halaman user view
Selanjutnya membuat halaman untuk menampilkan datanya yang berada di */app/views* beri nama file `user_view.php`. kemudian tambahkan kode seperti ini.
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <script>
      $(function() {
         $('#save').click(function() {
            $('#myForm').submit()
            $('#tambahdata').modal('hide')
         })
      })
   </script>

   <title>User</title>
<style rel="stylesheet" type="text/css">
    .thead{
	  background: #73B7F7;
    }
    </style>
</head>

<body>

   <div class="container mt-3">
      <h1>Hello, <?= session()->get('username'); ?>!</h1>
      <a class="btn btn-primary" href="/user/tambahdata" role="button">Add</a>
      <table class="table mt-3">
      <table class="table table-hover " >
         <thead class="thead">
            <tr>
               <th scope="col">Id</th>
               <th scope="col">Username</th>
               <th scope="col">Email</th>
               <th scope="col">Tools</th>
            </tr>
         </thead>
         <tbody>
            <?php foreach ($user as $row) : ?>
               <tr>
                  <td><?= $row['id']; ?></td>
                  <td><?= $row['username']; ?></td>
                  <td><?= $row['email']; ?></td>
                  <td>
                     <a class="btn btn-success" href="/user/edit/<?= $row['id']; ?>"  role="button">Edit</a>
                     <a class="btn btn-danger text-white" onclick="hapusData(<?= $row['id']; ?>)" role="button">Delete</a>
                  </td>
               </tr>
            <?php endforeach; ?>
         </tbody>
      </table>

      <a class="btn btn-primary" href="<?= base_url('login/logout'); ?>" role="button">Logout</a>
   </div>

   <script>
      function hapusData(id) {
         message = confirm('are sure want to delete this data ?')

         if (message) {
            window.location.href = ("<?= base_url('user/delete'); ?>") + "/" + id
         } else return false
      }
   </script>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```
Terdapat fungsi pada kode javascriptnya yang mana untuk memunculkan dialog konfirmasi apabila tombol delete di klik.

Pada button `Add` terdapat `href="/user/tambahdata"` yang mana apabila tombol tersebut di klik maka akan mengarah pada controller `user` kemudian memanggil fungsi tambahdata.

Sedangkan button edit terdapat `href="/user/edit/<?= $row['id']; ?>"` yang mana ketika button di klik maka akan mengarah ke controller `user` dan memanggil fungsi edit.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/14.jpg)

Tambahkan juga peringatan (alert) jika nantinya button delete di klik maka akan muncul dialog konfirmasi. 

## 3. Membuat controller user
Kemudian buat controller untuk menampilkan viewnya, yang berada di */app/controller* lalu beri nama `User.php`, kemudian tambahkan kodenya seperti berikut ini.
```
<?php
namespace App\Controllers;
use App\Models\Mdl_user;

class User extends BaseController
{
   public function index()
   {
      if (session()->get('username') == '') {
         session()->setFlashdata('gagal', 'Please login to access this page');
         return redirect()->to(base_url('login'));
      }

      $model = new Mdl_user();
      $data['user'] = $model->get_user();

      return view('user_view', $data);
   }
}
```
Fungsi kode tersebut yaitu untuk menampilkan data yang telah dibuat di database ke dalam view `user_view` yang akan di buat. 

## 4. Membuat halaman tambah data
Kemudian buat view untuk menampilkan form dari tambah data, yang berada di */app/views* beri nama file `tambah_data.php`. Lalu tambahkan kode seperti berikut.
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>Hello</title>
   <style rel="stylesheet" type="text/css">
   body{
      background-color: #CDF0D0;
    }
   </style>
</head>

<body>
   <div class="container">
   <h1>Tambah Data</h1>
    <div class="row">
     <div class="col-lg-6">
         <form action="/user/save" method="POST">
             <div class="form-group">
                 <label>Id</label>
                 <input type="text" class="form-control" name="id" >
             </div>
             <div class="form-group">
                 <label>Username</label>
                 <input type="text" class="form-control" name="username">
             </div>
             <div class="form-group">
                 <label>Email</label>
                 <input type="text" class="form-control" name="email">
             </div>
             <button class="btn btn-primary" type="submit">Save</button>
         </form>
      </div>
     </div>
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```
Terdapat atribut `action="/user/save" method="POST"` yang mana ketika tombol save di klik maka akan diarahkan ke controller user dan memanggil fungsi save, lalu untuk mengirim data kembali menggunakan method POST.

## 5. Membuat halaman edit data
Setelah itu buat file untuk menampilkan view dari edit data, yang berada di */app/views* lalu beri nama file `edit_data.php` kemudian tambahkan kode seperti berikut.
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>Edit Data</title>
</head>

<body>
   <div class="container">
   <h1>Edit Data</h1>
    <div class="row">
     <div class="col-lg-6">
      <form action="/user/updateData" method="POST">
         <div class="form-group">
         <label>Id</label>
            <input type="text" class="form-control" name="id" value="<?= $user->id; ?>" readonly>
         </div>
         <div class="form-group">
         <label>Username</label>
            <input type="text" class="form-control" name="username" value="<?= $user->username; ?>">
         </div>
         <div class="form-group">
         <label>Email</label>
            <input type="text" class="form-control" name="email" value="<?= $user->email; ?>">
         </div>
         <button class="btn btn-primary" type="submit">Save</button>
      </form>
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```
Terdapat atribut `action="/user/updateData" method="POST"`yang mana akan diarahkan ke controller user dan memanggil fungsi updateData, lalu untuk mengirim data kembali menggunakan method POST.

## 6. Membuat fungsi untuk menambah data
Kemudian buka model `Mdl_user.php` yang sebelumnya telah dibuat untuk membuat fungsi saveUser yang digunakan untuk menyimpan data user. Lalu tambahkan kodenya seperti berikut ini.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/2.jpg)

## 7. Membuat fungsi untuk menghapus data 
Selanjutnya tambahkan fungsi untuk menghapus data juga pada model `Mdl_user.php` lalu tambahkan kodenya seperti ini.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/3.jpg)

## 8. Membuat fungsi untuk update data 
Lalu tambahkan juga untuk melakukan update data pada model `Mdl_user.php` lalu tambahkan kodenya seperti ini.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/4.jpg)

## 9. Membuat fungsi tambah data pada controller
Setelah itu buka controller `User.php` kemudian tambahkan fungsi seperti berikut.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/5.jpg)

Pada fungsi tersebut apabila button save di klik, maka akan mengambil hasil input dari form dan memanggil fungsi saveUser untuk menyimpan datanya ke dalam database, lalu di arahkan ke halaman user untuk menampilkan hasilnya.

## 10. Membuat fungsi delete pada controller
Kemudian buat fungsi delete untuk menghapus data pada controller `User.php`. lalu tambahkan kode seperti ini.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/6.jpg)

## 11. Membuat fungsi edit dan update data pada controller
Selanjutnya buat juga fungsi untuk edit dan hapus data pada controller `User.php`, lalu tambahkan kodenya seperti berikut.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/7.jpg)

Apabila button edit di klik maka akan mengarah ke halaman edit, lalu setelah data di update maka akan diarahkan kembali ke halaman user untuk menampilkan datanya.

Sehingga hasilnya seperti berikut : 

Sebelumnya lakukan login terlebih dahulu untuk masuk ke halaman user.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/15.jpg)

Setelah berhasil login maka hasilnya akan seperti ini : 

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/8.jpg)

Lalu jika tombol Add di klik, maka akan mengarah ke halaman untuk menambah data user seperti ini :

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/9.jpg)

Apabila button save di klik maka akan kembali ke halaman user dan menampilkan data yang telah ditambahkan.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/10.jpg)

Kemudian jika ingin melakukan edit data klik tombol Edit dan akan diarahkan ke halaman edit data.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/11.jpg)

Apabila button save di klik maka akan kembali ke halaman user dan menampilkan data yang sudah berhasil di edit.

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/12.jpg)

Selanjutnya apabila ingin menghapus data klik tombol Delete, maka akan muncul sebuah peringatan seperti ini:

![](https://github.com/NugraheniS/CRUD_CI_1800016132/blob/master/Codeigniter4/Pictures/13.jpg)

Jika pilih ok maka data akan terhapus.


