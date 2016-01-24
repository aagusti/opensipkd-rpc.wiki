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

## get_sppt_dop
Method ini digunakan untuk membaca data Informasi sppt dan dop dluar nm dan alamat wp
Input
* <code>kode</code>  diisi Nomor Objek Pajak (nop)
* <code>tahun</code> diisi Tahun Pajak SPPT SPPT

Output:
* `nop`
* `nm_kecamatan`
* `rw_op
* `jalan_op`
* `njop_bng_sppt` 
* `status_pembayaran_sppt` 
* `luas_bumi_sppt` 
* `tgl_bayar`
* `luas_bng_beban`
* `luas_bumi_beban` 
* `njop_bumi_sppt` 
* `blok_kav_no_op` 
* `thn_pajak_sppt` 
* `nm_kelurahan`
* `rt_op` 
* `njop_bumi_beban` 
* `nm_dati2`
* `pbb_yg_harus_dibayar_sppt` 
* `luas_bng_sppt`
* `njop_bng_beban`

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
