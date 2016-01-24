RPC PBB adah RPC untuk mengekspose method-method yang berhubungan dengan data PBB untuk dapat digunakan oleh aplikasi lain 
## get_info_op_bphtb
Method ini digunakan untuk membaca data objek pajak PBB berdasarkan NOP dan Tahun SPPT
Input
* <code>kode</code>  diisi Nomor Objek Pajak (nop)
* <code>tahun</code> diisi Tahun Pajak SPPT SPPT

Output:
* <code>jalan_op</code>
* <code>blok_kav_no_op</code>
* <code>rt_op</code>
* <code>rw_op</code>
* <code>luas_bumi_sppt</code>
* <code>luas_bng_sppt</code>
* <code>njop_bumi_sppt</code>
* <code>njop_bng_sppt</code>
* <code>nm_wp</code>
* <code>luas_bumi_beban</code>
* <code>luas_bng_beban</code>
* <code>njop_bumi_beban</code>
* <code>njop_bng_beban</code>

## get_info_op
Method ini digunakan untuk membaca data Informasi Objek Pajak Ketetapan dan Pembayaran 
* <code>kode</code>  diisi Nomor Objek Pajak (nop)
* <code>tahun</code> diisi Tahun Pajak SPPT SPPT (Optional)

Output:
SPPT Field(s)

## get_piutang_by_nop
Method ini digunakan untuk membaca data Informasi Piutang Objek Pajak Selama kurun waktu tertentu
Input
* <code>kode</code>  diisi Nomor Objek Pajak (nop)
* <code>tahun</code> diisi Tahun Pajak SPPT SPPT
* <code>count</code> diisi jumlah tahun terutang SPPT

Output:
* <code>pokok</code>
* <code>denda_sppt</code>
* <code>bayar</code>
* <code>sisa</code>
