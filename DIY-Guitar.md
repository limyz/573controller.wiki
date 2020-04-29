# Building your guitar controller
The actual guitar from Gitadora uses a _LIS3LV02DL_ accelerometer via I2C to obtain its position. For another alternative, using the more commonly available [_ADXL345_](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf) is recommended. It should be placed above where the neck buttons are located.

Do note that _GuitarFreaks XG_ uses all 3-axis to determine if the guitar is pointing towards the screen during gameplay. [This functionality is removed after _GuitarFreaks XG3_](https://bemaniwiki.com/index.php?GITADORA#v4090da7), despite the test menu reflecting the Z-axis in its latest iteration of _Gitadora_ (Nextage as of writing).

<img src="https://github.com/limyz/573controller/blob/master/images/573_lis3lv02dl.jpeg" width="500">

For pick sensing, The actual guitar from Gitadora uses 2x EE-SX3239-P2 photosensors, one for up and other for down sensing.

Older GuitarFreaks/Gitadora guitar controllers for use with the Deluxe machines additionally include a knob (6-position rotary switch for Effects Selection) and a 12V motor (Tsukasa TG-87A for vibration).

<img src="https://github.com/limyz/573controller/blob/master/images/573_tg87a.jpeg" width="500">

## Part Numbers

| Type | Brand | Part Number | Quantity |
| ---- | ----- | ----------- | -------- |
| Accelerometer | STMicroelectronics | [LIS3LV02DL](https://www.st.com/resource/en/datasheet/lis3lv02dl.pdf) | 1 |
| Buttons | Sanwa | OBSP-28K-BR-F | 2 |
| Buttons | Sanwa | OBSP-28K-BR-T | 3 |
| Motor | Tsukasa | [TG-87A](https://www.tsukasa-d.co.jp/dcms_media/other/tg-87.pdf) | 1 |
| Photoelectic Sensor | Omron | [EE-SX3239-P2](https://omronfs.omron.com/en_US/ecb/products/pdf/en-ee_sx3239_p2_4239_p2.pdf) | 2 |