**Tahap Pertama** adalah persiapan untuk pembuatan interface admin

### ``` admin/controller/extension/shipping/sicepat.php ```
File ini berfungsi sebagai controller antara view dengan model, dibuat dengan nama class baru :
```php
class  ControllerExtensionShippingsicepat  extends  Controller {
...
}
```
perhatikan key  `entry_api_key` dan `entry_origin` pada variable `$data[]` ini dibuat untuk keperluan *properti label* view interface admin *Extentions->extention* **sicepat** . Berikut adalah code tersebut pada method `index()`
```php
public function index() {
	...
	$data['entry_api_key'] = $this->language->get('entry_api_key');
	$data['entry_origin'] = $this->language->get('entry_origin');
	...
}
```
api-key dan origin diperlukan nanti untuk keperluan API sicepat dalam menentukan tarif ongkir.

perhatikan penambahan field `sicepat_origin` untuk menampung nilai dari origin sicepat. Pada view, ini merupakan *properti select* dan disimpan dalam code dan bukan nama contoh `CGK` untuk origin Jakarta, sedangkan key `origin` pada variable `$data[]` adalah master origin yang didapat dari file `sicepat_origin.json` 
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