## Visualisai Data menggunakan Codeigniter, Uikit dan Google Charts.

_Tugas Ujian Tengah Semester (UTS)_

***
Nama    : Wendi ari wilianto

NIM     : 1700016090

Kelas   : A

***
Berikut adalah tampilan projek yang akan dikerjakan.

![g1](https://user-images.githubusercontent.com/64460650/80504571-7ab87080-899d-11ea-97c6-886d063b072b.PNG)

### Tahap pertama siapkan beberapa Framework berikut :
* Codeigniter
* Uikit
* Google Charts

### Selanjutny install CI (Codeigniter)
dengan cara berikut :

* Download [CI](https://codeigniter.com/)
* Extrak hasil Download dan rubah nama folder menjadi **visin-gcharts**, dan letakkan di dalam folder **xampp/htdocs**.

![g2](https://user-images.githubusercontent.com/64460650/80557242-76716f00-8a00-11ea-9f85-55249c49be94.PNG)

### Install Uikit
dengan cara berikut :

* Download [Uikit](https://getuikit.com/)
* Tambahkan folder baru dengan nama **vendor** didalam folder **visin-gcharts**
* Pindahkan folder **css** dan **js** dari Uikit ke dalam folder **vendor/uikit**

![g3](https://user-images.githubusercontent.com/64460650/80558649-57291080-8a05-11ea-9f30-62ddeafaec82.PNG)

* selanjutnya mengubah kode **$autoload['helper']=array()** pada file **application/config/autoload.php** menjadi kode berikut **$autoload['helper']=array('url')** 

* untuk memanggil css dan js pada Uikit kita perlu menambahkan code berikut pada file **application/views/visin.php**
  > <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">

