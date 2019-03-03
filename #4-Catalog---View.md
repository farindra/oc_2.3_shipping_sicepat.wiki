### `catalog/view/javascript/sicepat_origin.json`

file ini adalah master data origin yang diperoleh dari sicepat ( via API ), data ini digunakan untuk opsi origin pada menu sipping sicepat pada panel admin

```
[
	{
		"origin_name": "Jakarta",
		"origin_code": "CGK"
	},
	{
		"origin_name": "Tangerang",
		"origin_code": "TGR"
	},
	{
		"origin_name": "Bekasi",
		"origin_code": "BKI"
	},
	...
]
```

karena origin yang kita tentukan yaitu Jakarta maka kode yang digunakan adalah `CGK`, kode tersebut akan digunakan untuk paramater API pada saat request tariff sicepat.

---
Next &nbsp;  [#5 Catalog - Language](%235-Catalog---Language)