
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

