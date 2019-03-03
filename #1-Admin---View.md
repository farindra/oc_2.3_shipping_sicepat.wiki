
Pada umumnya tahap pertama dalam pembuatan suatu modul adalah membuat User Interface, dalam hal ini kita akan membuat form input metode shipping **sicepat** pada menu admin _Extension --> Extension --> Shipping_ 

### `admin/view/template/extension/shipping/sicepat.tpl`
berikut penjelasan form yang telah dimodifikasi

field `api-key` tipe input dan field `origin` tipe select, merupakan field yang dibutuhkan untuk keperluan integrasi dengan API Sicepat

```html
...
<div class="form-group required"> 
	<label class="col-sm-2 control-label" for="input-sort-order"><?php echo $entry_api_key; ?></label>
	<div class="col-sm-10"> 
		<input type="text" name="sicepat_api_key" value="<?php echo $sicepat_api_key; ?>" placeholder="<?php echo $entry_api_key; ?>" id="input-api-key" class="form-control" /> 
	</div>
</div>

<div class="form-group"> 
	<label class="col-sm-2 control-label" for="input-origin">
	<?php echo $entry_origin; ?></label>
	<div class="col-sm-10"> 
		<select name="sicepat_origin" id="input-origin" class="form-control"><option value="0">	<?php echo $text_none; ?></option>
		<?php foreach ($origins as $origin) { ?>
			<?php if ($origin['origin_code'] == $sicepat_origin) { ?>
			<option value="<?php echo $origin['origin_code']; ?>" selected="selected"><?php echo $origin['origin_name']; ?></option>
			<?php } else { ?>
			<option value="<?php echo $origin['origin_code']; ?>"><?php echo $origin['origin_name']; ?>	</option>
			<?php } ?>
		<?php } ?>
		</select> 
	</div>
</div>
...
```

<a href="https://ibb.co/Z1MSc96"><img src="https://i.ibb.co/G359Cmv/Screenshot-from-2019-03-03-14-40-06.png" alt="Screenshot-from-2019-03-03-14-40-06" border="0"></a>
---
Sebelum membuat form Geo Zone, kita harus membuat `Geo Zone` baru untuk sicepat, karena Geo Zone dibutuhkan untuk cakupan yang diizinkan agar modul shipping sicepat bisa tampil pada metode pengiriman. Gunakan nama `sicepat` untuk Geo Zone tersebut.
Menu pembuatan Geo Zone terletak pada Admin System-->Localisation-->Geo Zones

<a href="https://imgbb.com/"><img src="https://i.ibb.co/R4YWbHn/Screenshot-from-2019-03-03-14-14-53.png" alt="Screenshot-from-2019-03-03-14-14-53" border="0"></a>
---
Selanjutnya membuat form Geo Zone untuk maping antara kode wilayah pada sistem opencart default dengan kode destinasi sicepat ( bisa berupa nama kota atau kode ) tergantung penggunaan pada modul shipping primary yang sudah terpasang sebelumnya. Pada kasus sicepat ini maping menggunakan key/field `city` pada table `customer_address` dimana key merupakan nama kota dan bukan kode. 

```html
...
<?php foreach ($geo_zones as $geo_zone) { ?>
    <div class="tab-pane" id="tab-geo-zone<?php echo $geo_zone['geo_zone_id']; ?>">
        <div class="form-group"> <label class="col-sm-2 control-label" for="input-rate<?php echo $geo_zone['geo_zone_id']; ?>"><span data-toggle="tooltip" title="<?php echo $help_rate; ?>">
                    <?php echo $entry_rate; ?></span></label>
            <div class="col-sm-10"> <textarea name="sicepat_<?php echo $geo_zone['geo_zone_id']; ?>_rate" rows="5" placeholder="<?php echo $entry_rate; ?>" id="input-rate<?php echo $geo_zone['geo_zone_id']; ?>" class="form-control"><?php echo ${'sicepat_' . $geo_zone['geo_zone_id'] . '_rate'}; ?></textarea> </div>
        </div>
        <div class="form-group"> <label class="col-sm-2 control-label" for="input-status<?php echo $geo_zone['geo_zone_id']; ?>">
                <?php echo $entry_status; ?></label>
            <div class="col-sm-10"> <select name="sicepat_<?php echo $geo_zone['geo_zone_id']; ?>_status" id="input-status<?php echo $geo_zone['geo_zone_id']; ?>" class="form-control">
                    <?php if (${'sicepat_' . $geo_zone['geo_zone_id'] . '_status'}) { ?>
                    <option value="1" selected="selected">
                        <?php echo $text_enabled; ?>
                    </option>
                    <option value="0">
                        <?php echo $text_disabled; ?>
                    </option>
                    <?php } else { ?>
                    <option value="1">
                        <?php echo $text_enabled; ?>
                    </option>
                    <option value="0" selected="selected">
                        <?php echo $text_disabled; ?>
                    </option>
                    <?php } ?>
                </select> </div>
        </div>
    </div>
<?php } ?>	
...
```
<a href="https://ibb.co/02Y3gsc"><img src="https://i.ibb.co/54sVNK6/Screenshot-from-2019-03-03-14-43-34.png" alt="Screenshot-from-2019-03-03-14-43-34" border="0"></a>

Contoh format map rate adalah  `Serpong Tangerang Selatan:TGR0001,`

Pada tahap ini kita telah selesai membuat UI untuk panel admin menu shipping method.

---
Next &nbsp;  [#2 Admin - Language](../%232-Admin---Language)