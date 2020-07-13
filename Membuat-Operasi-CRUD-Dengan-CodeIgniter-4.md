Setelah sebelumnya membuat form login, selanjutnya membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Yang mana akan menggunakan database yang sebelumnya telah dibuat.

## 1. Membuat fungsi untuk menampilkan data
Langkah yang pertama yaitu membuat fungsi untuk menampilkan data yang ada di database. Buka `Mdl_user` yang berada di */app/model* kemudian tambahkan fungsi `get_user` seperti berikut.

/image 1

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

Bila kita perhatikan pada button tambah data terdapat href="/user/tambahdata" yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi tambahdata. Fungsi tambahdata akan kita buat juga nantinya.

Lalu dibagian button edit ada atribut href="/user/edit/<?= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.


