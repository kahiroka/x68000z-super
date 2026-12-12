# X68000Z SUPER

# JIG board
Mini PCIe full-pin breakout board, 1mm thick, ENIG finish

# Pin assign
The information below is provided without any guarantee.

## Upper mini PCIe connector
|#|name|desc|
|-|----|----|
|01||0V->3.3V|
|02|VBUS|from load switch|
|03||0V->3.3V|
|04|VBUS|from load switch|
|05||1.8V->3.3V|
|06|VBUS|from load switch|
|07|GND||
|08|VBUS|from load switch|
|09|GND||
|10|VBUS|from load switch|
|11|GND||
|12|VBUS|from load switch|
|13|GND||
|14|VBUS|from load switch|
|15|GND||
|16|VBUS|from load switch|
|17|GND||
|18|GND||
|19||1.8V->3.3V|
|20||1.8V->3.3V|
|21|GND||
|22|GND||
|23||1.8V->3.3V|
|24||1.8V->3.3V|
|25|GND||
|26|GND||
|27||1.8V->3.3V|
|28||0V|
|29|GND||
|30|GND||
|31||0V|
|32||1.8V->3.3V|
|33|GND||
|34|GND||
|35||1.8V->3.3V|
|36||1.8V->3.3V|
|37|GND||
|38|GND||
|39||1.8V->3.3V|
|40||1.8V->3.3V|
|41|GND||
|42|GND||
|43||1.8V->3.3V|
|44||1.8V->3.3V|
|45|GND||
|46|GND||
|47||1.8V->3.3V|
|48||1.8V->3.3V|
|49|GND||
|50|GND||
|51||1.8V->3.3V|
|52||1.8V->3.3V|

## Lower mini PCIe connector
|#|name|desc|
|-|----|----|
|01||0V->1.8V|
|02|5V0|from power source|
|03||0V->1.8V|
|04|5V0|from power source|
|05|GND||
|06|5V0|from power source|
|07||0V->1.8V|
|08|5V0|from power source|
|09|GND||
|10|5V0|from power source|
|11||0V->1.8V|
|12|5V0|from power source|
|13|GND||
|14|5V0|from power source|
|15||0V|
|16|5V0|from power source|
|17||0V->3.3V|
|18||0V|
|19|GND||
|20||0V|
|21||0V|
|22|GND||
|23||1.8V->3.3V|
|24||0.8V->2.5V|
|25||0V->3.3V|
|26||0.8V->2.5V|
|27||0V->3.3V|
|28|GND||
|29|i2c_clk|9bitsx4@200kbps, 20ms cycle| 
|30||1V->3.3V|
|31|i2c_dat|9bitsx4@200kbps, 20ms cycle|
|32|GND||
|33||0V|
|34|GND||
|35|~power_sw|pull-up|
|36|GND||
|37|GND||
|38|GND||
|39||0V|
|40||0V|
|41|GND||
|42||0V|
|43||0V->3.3V|
|44|GND||
|45||0V|
|46||0V->3.3V|
|47||1.8V|
|48||0V->3.3V|
|49||1.8V->3.3|
|50||1.8V->3.3V|
|51||1.8V->3.3V|
|52||1.8V->3.3V|

# Power on sequence
Set the enable source for the load switch to one of the 3.3V rails.

