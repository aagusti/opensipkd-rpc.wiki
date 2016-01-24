Aplikasi opensipkd-rpc berfungsi untuk mengekspose methode yang dapat digunakan oleh aplikasi client untuk mengirim aatau meminta data ke aplikasi server. Penggunaan webservice sangat bermanfaat terutama dari segi interopabilitas system sehingga antar system yang berbeda bahasa pemrograman maupun database dapat saling berkomunikasi.

# Spesifikasi system

* Format yang digunakan adalah [JSON-RPC 2.0 ](http://www.jsonrpc.org/specification)
* Access methode dengan request.post
* Alamat Web Service http://ALAMAT_SERVER:PORT/ws_[APP]
* Method adalah method yang akan di akses

# Autentikasi

Untuk menjaga keamananan dari setiap request data, setiap HTTP-POST yang dikirim harus mengandung HTTP-Header seperti berikut ini.
Nama header	Keterangan	 Contoh Data
* userid	User ID yang akan mengakses	user-ws
* signature	Signature dengan pola HMAC-256	wtl7nDjOGWqVFS/oESUbEoOyQWyJItLIFWMZvASYpmQ=
* key	        Time Stamp dengan format Unix-Based	1424087283

# Module
* [RPC-PBB](https://github.com/aagusti/opensipkd-rpc/wiki/RPC-PBB)
* RPC-USER