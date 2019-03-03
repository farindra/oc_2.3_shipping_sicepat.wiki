### ``` admin/controller/extension/shipping/sicepat.php ```

setelah tahapan modifikasi View dan Language selanjutnya kita perlu membuat file controller. File ini berfungsi sebagai penghubung antara frontend dengan backend, dibuat dengan nama class baru 

```php
class  ControllerExtensionShippingsicepat  extends  Controller {
...
}
```

berikut adalah modifikasi variabel `$data[]`, perhatikan key  `entry_api_key` dan `entry_origin` pada variable tersebut, ini dibuat untuk keperluan *properti label* view interface admin *Extentions->extention* **sicepat** . Berikut adalah code tersebut pada method `index()`

```php
public function index() {
	...
	$data['entry_api_key'] = $this->language->get('entry_api_key');
	$data['entry_origin'] = $this->language->get('entry_origin');
	...
}
```

api-key dan origin diperlukan nanti untuk keperluan API sicepat dalam menentukan tarif ongkir.

berikut adalah penambahan field `sicepat_api_key` untuk menampung nilai dari `api-key` sicepat yang dibutuhkan untuk request API sicepat. Pada view, ini merupakan *properti input* dan disimpan dalam format string. API key diperoleh langsung dari expedisi sicepat dan bersifat rahasia.

```php
public function index() {
	...
	if (isset($this->request->post['sicepat_api_key'])) {
		$data['sicepat_api_key'] = $this->request->post['sicepat_api_key'];
	} else {
		$data['sicepat_api_key'] = $this->config->get('sicepat_api_key');
	}
        ...
}
```

berikut adalah penambahan field `sicepat_origin` untuk menampung nilai dari `origin` sicepat. Pada view, ini merupakan *properti select* dan disimpan dalam code dan bukan nama contoh `CGK` untuk origin Jakarta, sedangkan key `origin` pada variable `$data[]` adalah master origin yang didapat dari file `sicepat_origin.json` 

```php
public function index() {
	...
	if (isset($this->request->post['sicepat_origin'])) {
		$data['sicepat_origin'] = $this->request->post['sicepat_origin'];
	} else {
		$data['sicepat_origin'] = $this->config->get('sicepat_origin');
	}
	
	$data['origins'] = json_decode(file_get_contents(HTTP_CATALOG."/catalog/view/javascript/sicepat_origin.json"),true);
	...
}
```

Tahapan ini merupakan tahapan akhri dalam modifkasi back-end pada folder Admin, selanjutnya kita akan melakukan modifikasi pada back-end catalog.

---
Next &nbsp;  [#3 Admin - Controller](%234-Catalog---View)