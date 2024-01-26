## Connecting the RS485/USB adapter

You will also need a RS485 to USB adapter, I use [this one](https://smile.amazon.co.uk/gp/product/B081NBCJRS) which is well built.  

You will need to connect the `A(+)` and `B(-)` connections according to your inverter. 

### Sofar ME3000SP and HYD 3~6k ES

Connect to the 485s port

![image](https://www.setfirelabs.com/wp-content/uploads/2022/04/IMG_9574D.jpg)
Source: [setfirelabs.com](https://www.setfirelabs.com/green-energy/sofar-solar-me3000sp-firmware-upgrade-procedure)

### Sofar HYD 3~6 EP 

On the COM port you need to connect:
- Port 5 `A(+)`
- Port 6 `B(-)`
- Port 7 `GND (optional)`

#### Hardware Version 001

![https://github.com/rjpearce/sofar2mqtt-python/blob/main/img/ep-ports.png](img/ep-ports.png)

#### Hardware Version 003

![https://github.com/rjpearce/sofar2mqtt-python/blob/main/img/ep-ports-hw-v3.png](img/ep-ports-hw-v3.png)
Thanks to Pali.
