# Homemade librairy to configure ad7768 with arduino SPI

This librairy is adapted from the original ad7768 librairy from [Analog device ad7768](https://github.com/analogdevicesinc/no-OS/blob/master/drivers/adc/ad7768/ad7768.c). It implements the same logic but adapted with he arduino SPI function.

All functions are based on a _ad7768_chip_ object:

`typedef struct {
	ad7768_chip_select_pin chipSelectPin = 10; //teensy 4.0 CS pin   

	ad7768_power_mode	power_mode;   

	ad7768_mclk_div		mclk_div;   

	ad7768_dclk_div		dclk_div;

	ad7768_dec_rate		dec_rate;

	ad7768_filt_type	filt_type;

} ad7768_chip;`