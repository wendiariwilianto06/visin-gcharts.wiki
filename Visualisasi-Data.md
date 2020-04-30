## Visualisasi Data menggunakan Codeigniter, Uikit dan Google Charts.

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

Code untuk css

![g4](https://user-images.githubusercontent.com/64460650/80667184-a2582780-8ac8-11ea-9fd7-b45ec43006a8.PNG)

Code untuk js

![g5](https://user-images.githubusercontent.com/64460650/80667207-aedc8000-8ac8-11ea-8bcd-6b88ab756269.PNG)

### Install Google Charts 
dengan cara berikut :

* Tambahkan code **<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>** pada file **application/views/visin.php**

### Persiapkan data JSON
* Buatlah folder baru pada **visin-gcharts** dengan nama **assets**, dan simpan file JSON didalamnya.


***


## Tahapan pengerjaan
Dari data JSON yang sudah ada.

### 1. Memvisualisasikan Data penjualan berdasarkan Region

![g7](https://user-images.githubusercontent.com/64460650/80669235-13e6a480-8ace-11ea-822d-3a5e54728f08.PNG)

berikut tahapanya :

**Membuat controller Visin.php**

![g12](https://user-images.githubusercontent.com/64460650/80670238-92dcdc80-8ad0-11ea-917d-d90e92db234e.PNG)

* **$dataUrl=base_url('assets/data_row.json');**   berfungsi untuk menghubungkan data.json
* Variabel **$dataStringJson** dan **$dataJson** :   berfungsi untuk pembacaan data
* **$data=$dataJson[2]->data;**   berfungsi untuk mengambil data row [2]
* **$output['region']=$this->region($data);**   digunakan untuk memanggil fungsi region()
* **$this->load->view('visin',$output);**   berfungsi untuk mengrim variabel output ke view

**Menambahkan Function Region**

![g13](https://user-images.githubusercontent.com/64460650/80670547-5a89ce00-8ad1-11ea-9baa-a1f0e7195732.PNG)

_fungsi dari kode-kode diatas :_

* **$result=array();** berfungsi untuk membuat variabel hasil (result) dengan data array
* **if(isset($result[$row->Region]) == false)** berfungsi sebagai pengecekan variabel hasil dari data row region.
* **$keys=array_keys($result);** berfungsi untuk membuat variabel hasil
* **$tabs=[ ['Region','Units'] ];** berfungsi untuk konversi dalam format tabulasi

**Membuat View visin.php**

![g14](https://user-images.githubusercontent.com/64460650/80671263-8ad26c00-8ad3-11ea-8bdb-3da07a79d9aa.PNG)

**Menentukan Letak**

![g15](https://user-images.githubusercontent.com/64460650/80671468-1f3cce80-8ad4-11ea-969e-78bfb4383281.PNG)

**Berikut adalah Output dari Visualisasi Data Penjualan Berdasarkan Region**

![g16](https://user-images.githubusercontent.com/64460650/80671703-e5b89300-8ad4-11ea-99b3-affcff0d1b87.PNG)

***

### 2. Memvisualisasikan Data Penjualan Berdasarkan Sales.

![g8](https://user-images.githubusercontent.com/64460650/80669279-311b7300-8ace-11ea-810e-01c570aab834.PNG)

_Berikut tahapanya :_

**Membuat Controller Visin.php**

![g17](https://user-images.githubusercontent.com/64460650/80684349-bd8a5d80-8aef-11ea-8e2d-1554401bf516.PNG)

**Menambahkan function Sales**

![g18](https://user-images.githubusercontent.com/64460650/80685294-2aeabe00-8af1-11ea-9799-3f0e54f30832.PNG)

**Membuat View visin.php **

![g19](https://user-images.githubusercontent.com/64460650/80685337-448c0580-8af1-11ea-965a-127276b404d2.PNG)

Kode diatas sama fungsinya seperti pada tahapan region diatas, hanya saja beda dalam output yang dihasilkan.

**Menentukan Letak**

![g20](https://user-images.githubusercontent.com/64460650/80686161-7fdb0400-8af2-11ea-8c66-30492986a59b.PNG)

**Berikut adalah hasil Output-Nya**

![g21](https://user-images.githubusercontent.com/64460650/80686177-87021200-8af2-11ea-9daa-79467029e3e6.PNG)

***
### 3. Memvisualisasikan Produk Terlaris

![g9](https://user-images.githubusercontent.com/64460650/80669297-3d073500-8ace-11ea-8012-68d61cfeb55d.PNG)

_Pada pemvisualisasian pada Produk Terlaris, tidak jauh berbeda dalam penggunaan koding pada tahap diatas_

**Berikut adalah Output dari produk terlaris**

![g22](https://user-images.githubusercontent.com/64460650/80687249-38557780-8af4-11ea-83df-48e878918aac.PNG)

***
### 4. Memvisualisasikan Penjualan Bulanan

![g10](https://user-images.githubusercontent.com/64460650/80669313-47293380-8ace-11ea-9beb-4ea127c3b0cf.PNG)

_berikut adalah tahapan-Nya_

**Menambuat Controller visin.php**

![g23](https://user-images.githubusercontent.com/64460650/80689269-43f66d80-8af7-11ea-8c8a-b52ee8249ea3.PNG)

**Menambahkan Funtion Bulanan**

![g25](https://user-images.githubusercontent.com/64460650/80689543-b7987a80-8af7-11ea-85fe-653fad16d1a4.PNG)

berikut adalah beberapa keterangan dari fungsi koding diatas :

* **var $time, $bulan, $tahun** : Berfungsi untuk mengambil data tanggal
* **if(isset($result[$tahun]) == false){$result[$tahun][$bulan]=$row->Units;}** berfungsi untuk menentukan data yang akan ditampilkan
* **$tabs=[ ['Bulan'] ]; **berfungsi untuk membuat data inisial
* **foreach($keys as $row){array_push($tabs[0],(string)$row);}** berfungsi untuk menambahkan header data sesuai dengan tahun yang ditemukan.
* **$bulan=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nop','Des'];** berfungsi untuk membuat data bulan dalam satu tahun
* **for($i=1; $i<=12; $i++) { $dt=[$bulan[$i-1]]; foreach($keys as $row) { array_push($dt,(int)$result[$row][$i]); } array_push($tabs,$dt); }** berfungsi untuk memasukkan data penjualan bulanan kedalam tabulasi

**Membuat Views visin.php**

![g26](https://user-images.githubusercontent.com/64460650/80690413-fa0e8700-8af8-11ea-88aa-0be98f58a8a5.PNG)

**Berikut adalah Output pada Penjualan Bulanan**

![g27](https://user-images.githubusercontent.com/64460650/80690463-085ca300-8af9-11ea-93dd-138f7be60b14.PNG)
