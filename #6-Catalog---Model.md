### `catalog/model/extension/shipping/sicepat.php`

Ini merupakan file inti dalam modul shipping, karena semua reaquest dan respon berada pada file ini,  nama class yang digunakan adalah `ModelExtensionShippingsicepat`. 

Pada class ini terdapat method default opencart yaitu `getQuote($address)` yang menerima request `$address` yaitu data alamat dari customer yang dipilih pada saat checkout, method ini memberikan return berupa data tarif dari shipping terkait.

Satu method lagi yaitu `getTarif(...)` yang merupakan method custom untuk memanggil API yang digunakan untuk menentukan nilai tarif sicepat. Berikut tampilan keseluruhan file: 

```php
class ModelExtensionShippingsicepat extends Model {
	public function getQuote($address) {
		$this->load->language('extension/shipping/sicepat');
		$quote_data = array();
		$query = $this->db->query("SELECT * FROM " . DB_PREFIX . "geo_zone ORDER BY name");				
		
		foreach ($query->rows as $result) {									
			if ($this->config->get('sicepat_' . $result['geo_zone_id'] . '_status')) {
				$query = $this->db->query("SELECT * FROM " . DB_PREFIX . "zone_to_geo_zone WHERE geo_zone_id = '" . (int)$result['geo_zone_id'] . "' AND country_id = '" . (int)$address['country_id'] . "' AND (zone_id = '" . (int)$address['zone_id'] . "' OR zone_id = '0')");								
				if ($query->num_rows) {
					$status = true;
				} else {
					$status = false;
				}
			} else {
				$status = false;
			}						
			if ($status) {
				$cost = '';
				$weight = $this->cart->getweight();							
				$rates = explode(',', $this->config->get('sicepat_' . $result['geo_zone_id'] . '_rate'));
				
				foreach ($rates as $rate) {
					$data = explode(':', $rate);
					if( trim($address['city']) == trim($data[0]) ){	
					     $origin = $this->config->get('sicepat_origin');	
					     try {
					    	$response = json_decode( $this->getTarif("?origin=$origin&destination=$data[1]&weight=$weight") ,false) ;
					     	
					     	if($response->sicepat->status->code==200){
					     		foreach ($response->sicepat->results as  $value) {
					     			
					     			switch ($value->service) {
					     				case 'REG':
					     					$type = $value->service ;
					     					$description = $value->description ;
					     					$cost =$value->tariff;
					     					break;
					     				case 'BEST':
					     					$type = $value->service ;
					     					$description = $value->description ;
					     					$cost =$value->tariff;
					     					break;
					     				
					     				default:
					     					$type = $value->service ;
					     					$description = $value->description ;
					     					$cost ='';
					     					break;
					     			}
					     			if ((string)$cost != '') {
									$quote_data['sicepat_' . $result['geo_zone_id']. "_$type"] = array(
										'code'         => 'sicepat.sicepat_' . $result['geo_zone_id']. "_$type",
										'title'        => $result['name']." $type ( $description) " . '  (' . $this->language->get('text_weight') . ' ' . $this->weight->format($weight, $this->config->get('config_weight_class_id')) . ')',
										'cost'         => $cost,
										'tax_class_id' => $this->config->get('sicepat_tax_class_id'),
										'text'         => $this->currency->format($this->tax->calculate($cost, $this->config->get('sicepat_tax_class_id'), $this->config->get('config_tax')), $this->session->data['currency'])
									);
								}
					     		}
					     		
					     		
					     	}
					     		
					    	
					     }
					      catch (Exception $e) {
					     	
					     }
					     
					 }
					
				}								
			}
		}
		$method_data = array();
		if ($quote_data) {
			$method_data = array(
				'code'       => 'sicepat',
				'title'      => $this->language->get('text_title'),
				'quote'      => $quote_data,
				'sort_order' => $this->config->get('sicepat_sort_order'),
				'error'      => false
			);
		}
		return $method_data;
	}
	private function getTarif($params=null, $data=null, $extraHeaders=array()){
	        if(isset($_SERVER['SERVER_NAME']) && !empty($_SERVER['SERVER_NAME']) ){
	          $uaApp = str_replace( '.', '_', $_SERVER['SERVER_NAME']);
	        }
	        $apiKey = $this->config->get('sicepat_api_key')  ;
	        $headers =  array(
	            'Accept: application/json',
	            'Content-type: application/json',
	            'api-key: '. $apiKey,
	        );
	        // if(!empty($extraHeaders)) $headers = array_merge($headers, $extraHeaders);
	        $url = "http://api.sicepat.com/customer/tariff" . $params ;
	        print_r($headers,$params);
	        $curlOpts = array(
	            CURLOPT_URL => $url,
	            CURLOPT_HEADER => 1,
	            CURLOPT_RETURNTRANSFER => TRUE,
	            CURLOPT_TIMEOUT => 0,
	            CURLOPT_SSL_VERIFYPEER => 0,
	            CURLOPT_ENCODING => 'gzip,deflate',
	            CURLOPT_HTTPHEADER => $headers
	        );
	        $ch = curl_init();
	        curl_setopt_array($ch, $curlOpts);
	        if(!empty($data)){
	            curl_setopt($ch, CURLOPT_POST, true);
	            curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data));
	        }
	        $response = curl_exec($ch);
	        $header_size = curl_getinfo($ch, CURLINFO_HEADER_SIZE);
	        $header = substr($response, 0, $header_size);
	        $body = substr($response, $header_size);
	        $status_code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
	        if(curl_errno($ch) || (int)$status_code !== 200){
	            $this->log->write('=======================================================================');
	            $this->log->write(sprintf("Failed to get tariff data, status code: %s", $status_code));
	            $this->log->write($header);
	            $this->log->write($body);
	            $this->log->write('=======================================================================');
	            curl_close($ch);
	            return false;
	        }
	        curl_close($ch);
	        return (!empty($body) ? $body : false);
	     }
}
```

Kita akan membahas perblock inti dari code di atas.

```php
$query = $this->db->query("SELECT * FROM " . DB_PREFIX . "geo_zone ORDER BY name");
```
ini merupakan line code default pada opencart untuk memperoleh data `geo_zone` pada database sesuai dengan settingan pada panel admin sebelumnya, pasa kasus ini, kita telah membuat `geo_zone` dengan nama **sicepat** dan memilih negara Indonesia yang mencakup seluruh provinsi.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/R4YWbHn/Screenshot-from-2019-03-03-14-14-53.png" alt="Screenshot-from-2019-03-03-14-14-53" border="0"></a>

---

```php
...
   foreach ($query->rows as $result) {									
	if ($this->config->get('sicepat_' . $result['geo_zone_id'] . '_status')) {
		$query = $this->db->query("SELECT * FROM " . DB_PREFIX . "zone_to_geo_zone WHERE geo_zone_id = '" . (int)$result['geo_zone_id'] . "' AND country_id = '" . (int)$address['country_id'] . "' AND (zone_id = '" . (int)$address['zone_id'] . "' OR zone_id = '0')");

		if ($query->num_rows) {
				$status = true;
			} else {
				$status = false;
			}
		else {
			$status = false;
		}
		...
	}
   }
...
```

setelah itu melakukan looping tehadap data `geo_zone` tersebut, jika Geo Zone aktif maka lanjut mencari data yang sesuai dengan `geo_zone_id` dari data `$query`, `country_id`,`zone_id` dari data variable `$address` customer, jika ditemukan maka berikan nilai untuk variable `$status` = `true`, jika tidak maka `false`

---

```php
...
   if ($status) {
	$cost = '';
	$weight = $this->cart->getweight();							
	$rates = explode(',', $this->config->get('sicepat_' . $result['geo_zone_id'] . '_rate'));
	...
   }
...	
```
jika `$status` = `true` maka tentukan nilai variable `$cost`='' dan request info total berat produk melalui method `getwight()` pada class `cart` system library opencart. Data total berat disimpan pada session yang sedang aktif, begitu juga seluruh data yang berhubungan dengan cart/checkout
variable `$rates` merupakan list data maping yang disetting sebelumnnya pada panel Admin shipping sicepat yang diperoleh dari table `setting` pada database.
> method `$this->config->get($key)` merupakan method default untuk memperoleh nilai dari field `value` pada table `setting` berdasakan `key`

---

```php
  ...
  foreach ($rates as $rate) {
	$data = explode(':', $rate);
	if( trim($address['city']) == trim($data[0]) ){	
	     $origin = $this->config->get('sicepat_origin');	
	     try {
	    	$response = json_decode( $this->getTarif("?origin=$origin&destination=$data[1]&weight=$weight") ,false) ;
	    	...
	    }
	}
  }
  ...
```
kemudian melakukan looping atas variable `$rates`, mencari apakah nilai dari `$address['city']` sama dengan `$data[0]` yaitu index kota pada maping sicepat, jika ada maka mulai memberikan nilai kode origin pada variable `$origin` dan menyertakan kode destinasi pada variable `$data[o]`. 

Setelah itu lanjut mencoba mengirimkan paramater kepada API sicepat melalui method `getTarif()`. Parameter yang dibutuhkan antara lain `origin`,`destination` dan `weight`, untuk lebih jelas silahkan baca dokumentasi API Sicepat yang telah disediakan secara terpisah oleh Ekspedisi Sicepat. Berikut penjelasan singkat mengenai isi dari method tersebut:
```php
private function getTarif($params=null, $data=null, $extraHeaders=array()){
    ...
	$apiKey = $this->config->get('sicepat_api_key')  ;
	$headers =  array(
	    'Accept: application/json',
	    'Content-type: application/json',
	    'api-key: '. $apiKey,
	);
        
        $url = "http://api.sicepat.com/customer/tariff" . $params ;
    ...
}

```
variabel `$apiKey` merupakan nilai dari `api_key` yang telah ditentukan pada panel Admin shipping sicepat yang akan ditempatkan pada variable `$header` untuk digunakan pada header request API sicepat sebagai syarat authentication. 
variabel `$url` merupakan Endpoint API sicepat yang telah ditentukan untuk memperoleh list tarif yang tercover sesuai parameter yang diberikan melalui variabel `$params`

---

Jika respon dari API telah didapat ( detail respon terdapat pada dokumentasi API ) maka lanjut dengan memfilter tipe shipping yang tercover kemudian menyimpan semua properti data pada variable `$quote_data[]` jika ada, jika tidak maka secara default type metode shipping sicepat tidak akan tampil. Berikut penggalan dari code tersebut.
```php
...
	if($response->sicepat->status->code==200){
 		foreach ($response->sicepat->results as  $value) {
 			
 			switch ($value->service) {
 				case 'REG':
 					$type = $value->service ;
 					$description = $value->description ;
 					$cost =$value->tariff;
 					break;
 				case 'BEST':
 					$type = $value->service ;
 					$description = $value->description ;
 					$cost =$value->tariff;
 					break;
 				
 				default:
 					$type = $value->service ;
 					$description = $value->description ;
 					$cost ='';
 					break;
 			}

 			if ((string)$cost != '') {
				$quote_data['sicepat_' . $result['geo_zone_id']. "_$type"] = array(
					'code'         => 'sicepat.sicepat_' . $result['geo_zone_id']. "_$type",
					'title'        => $result['name']." $type ( $description) " . '  (' . $this->language->get('text_weight') . ' ' . $this->weight->format($weight, $this->config->get('config_weight_class_id')) . ')',
					'cost'         => $cost,
					'tax_class_id' => $this->config->get('sicepat_tax_class_id'),
					'text'         => $this->currency->format($this->tax->calculate($cost, $this->config->get('sicepat_tax_class_id'), $this->config->get('config_tax')), $this->session->data['currency'])
				);
			}

 		}
 	}
...
```
Pada kode diatas perhatikan `switch ($value->service) {..}`, secara default kita hanya menentukan service `REG` dan `BEST`, kita akan mengabaikan type service lain yang dikembalikan oleh API Tarif sicepat sekalipun masih ada type service lain yang disediakan, hal ini dilakukan untuk menjaga konsistensi nilai penggunaan data, karena akan lebih mudah dimaintenace kedepannya. Contoh kita ingin menonaktifkan jenis type service tertentu, contoh lain yaitu nama dari type akan konsisten tidak tergantung dari perubahan API yang apabila terjadi logic dependensi dari code akan mengalami anomali.

Terakhir, jika variable `$quote_data` tersedia maka lanjut menyimpan data utama shipping sicepat pada variable `$method_data` untuk dikembalikan kepada view catalog bagian checkout. Jika tidak maka akan memberikan return `false`
```php
...
	if ($quote_data) {
		$method_data = array(
			'code'       => 'sicepat',
			'title'      => $this->language->get('text_title'),
			'quote'      => $quote_data,
			'sort_order' => $this->config->get('sicepat_sort_order'),
			'error'      => false
		);
	}
...
```
> `$this->log` merupakan class yang disediakan opencart untuk merekam log pada file untuk keperluan debug

Pada metode ini mendapatkan nilai tarif shipping menggunakan REST API yang disediakan oleh sicepat, hal yang harus diperhatikan adalah selalu menyertakan log untuk setiap action yang dianggap penting untuk kegiatan maintenance dan debug.

Selamat Mencoba :)