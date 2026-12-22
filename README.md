# X68000Z SUPER

# Pin assign
The information below is provided without any guarantee.

![MiniPCIe pin assign](images/x68000z-super-mpcie.jpg)

## Upper mini PCIe connector
|#|name|desc|
|-|----|----|
|01||0V->3.3V|
|02|VBUS|from load switch vout|
|03||0V->3.3V|
|04|VBUS|from load switch vout|
|05||1.8V->3.3V|
|06|VBUS|from load switch vout|
|07|GND||
|08|VBUS|from load switch vout|
|09|GND||
|10|VBUS|from load switch vout|
|11|GND||
|12|VBUS*|from load switch vout|
|13|GND||
|14|VBUS|from load switch vout|
|15|GND||
|16|VBUS|from load switch vout|
||||
|17|GND||
|18|GND||
|19|sd1_d2?|1.8V->3.3V|
|20|sd0_d1*|1.8V->3.3V|
|21|GND||
|22|GND||
|23|sd1_d3?|1.8V->3.3V|
|24|sd0_d0*|1.8V->3.3V|
|25|GND||
|26|GND||
|27|sd1_cmd?|1.8V->3.3V|
|28|sd0_clk*|0V|
|29|GND*||
|30|GND||
|31|sd1_clk?|0V|
|32|sd0_cmd*|1.8V->3.3V|
|33|GND*||
|34|GND||
|35|sd1_d0?|1.8V->3.3V|
|36|sd0_d3*|1.8V->3.3V|
|37|GND||
|38|GND||
|39|sd1_d1?|1.8V->3.3V|
|40|sd0_d2*|1.8V->3.3V|
|41|GND||
|42|GND||
|43|sd1_cd|1.8V->3.3V|
|44|sd0_cd*|1.8V->3.3V|
|45|GND||
|46|GND||
|47|sd1_wp|1.8V->3.3V|
|48|sd0_wp|1.8V->3.3V|
|49|GND||
|50|GND||
|51|3V3|1.8V->3.3V|
|52|3V3*|1.8V->3.3V|

## Lower mini PCIe connector
|#|name|desc|
|-|----|----|
|01||0V->1.8V,H|
|02|5V0|from power source|
|03||0V->1.8V,H|
|04|5V0*|from power source to load switch vin|
|05|GND*||
|06|5V0|from power source|
|07||0V->1.8V,H->L@boot|
|08|5V0|from power source|
|09||0V->0V|
|10|5V0|from power source|
|11||0V->1.8V,H->L@boot|
|12|5V0*|from power source|
|13|GND*||
|14|5V0|from power source|
|15||0V->0V|
|16|5V0|from power source|
||||
|17|*|0V->3.3V, enable for load switch|
|18||0V->0V|
|19|GND||
|20||0V|
|21||0V,sound on|
|22|GND||
|23||1.8V->3.3V|
|24|usbc_d+|0.8V->2.5V->L|
|25||0V->3.3V|
|26|usbc_d-|0.8V->2.5V->L|
|27||0V->3.3V,L->H@boot,for load switch?|
|28|GND||
|29|i2c_clk|led/joystick?| 
|30||1V->3.3V,power on reset?|
|31|i2c_dat|led/joystick?<br>0x29:? on board<br>0x57: gpio expander?, 0x80:[0xff,0xf7,0x5f(0>0<bVa^),0xff(1>1<bVa^),0xbf,0x1f]|
|32|GND||
|33|itx_power_sw|0V->0V|
|34|GND*||
|35|~power_sw*|pull-up|
|36|GND||
|37|GND||
|38|GND||
|39||0V,L->H->L@boot|
|40||0V->0V|
|41|GND||
|42||0V->0V|
|43||0V->3.3V|
|44|GND||
|45||0V->0V|
|46||0V->3.3V|
|47||1.8V->0V|
|48||0V->3.3V|
|49|~interrupt_sw|pull-up|
|50||1.8V->3.3V|
|51|clock_speed_sw|L:16MHz, H:10MHz|
|52||1.8V->3.3V|

\* Pins actually used during the test run

# Power on sequence
Set the enable source for the load switch to one of the 3.3V rails.

# JIG board for analysis
[Mini PCIe full-pin breakout board](jig-board/MiniPCIe-300x515.zip), 1mm thick, ENIG finish

![](images/mini-pcie-jig-board.jpg)

# Minimum harness
![](images/minimum-harness.jpg)

|#|name|to|
|-|----|--|
|U12|VBUS|SiP32431 VOUT|
|U20|sd0_d1|SD DAT1|
|U24|sd0_d0|SD DAT0|
|U28|sd0_clk|SD CLK|
|U29|GND|SD VSS2|
|U32|sd0_cmd|SD CMD|
|U33|GND|SD VSS1|
|U36|sd0_d3|SD DAT3|
|U40|sd0_d2|SD DAT2|
|U44|sd0_cd|SD CD|
|U52|3V3|SD VDD|
|L04|5V0|SiP32431 VIN|
|L05|GND|SiP32431 GND|
|L12|5V0|USB-C sync controller 5V0|
|L13|GND|USB-C sync controller GND|
|L17|3V3(VEN)|SiP32431 EN|
|L34|GND|Toggle switch|
|L35|~power_sw|Toggle switch|
