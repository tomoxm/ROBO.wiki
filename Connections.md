# Motor's

Front Right (FR) -> Motor Driver #1  TB6612FNG A01 + A02

Front Left (FL) -> Motor Driver #1 TB6612FNG B01 + B02

Rear Right (RR) -> Motor Driver #2  TB6612FNG A01 + A02

Rear Left (RL) -> Motor Driver #2 TB6612FNG B01 + B02

## Motor Driver TB6612FNG #1

AIN1 -> CS (GPIO8)

AIN2 -> SCK (GPIO11)

BIN1 -> MO (GPIO10)

BIN2 ->MI (GPIO9)

PWMA -> PWM7 Robot Hat

PWMB -> PWM6 Robot Hat

STB -> 3V3 (active 1)

Motor Driver TB6612FNG #1 A01 + A02 -> FrontRight (FR)

Motor Driver TB6612FNG #1 B01 + B02 -> Front Left (FL)


## Motor Driver TB6612FNG #2

AIN1 -> Digital 0 Robot Hat

AIN2 -> Digital 1 Robot Hat

BIN1 -> Digital 2 Robot Hat

BIN2 -> Ditigal 3 Robot Hat

PWMA -> PWM4 Robot Hat

PWMB -> PWM5 Robot Hat

STB -> 3V3 (active 1)

Motor Driver TB6612FNG A01 + A02 -> Rear Right (RR)

Motor Driver TB6612FNG B01 + B02 -> Rear Left (RL)


# [5CH flame detector](https://www.drotik-elektro.sk/arduino-platforma/7820-infracerveny-senzor-na-detekciu-plamena-5-kanalov.html)

5 Digital Outputs ->
1 VCC 5V -> 
1 GND ->

# [Laser Distance Sensor](https://www.laskakit.cz/en/laserovy-senzor-vzdalenosti-vl53l1x-i2c/)

1x SCL ->
1x SDA ->
1x VCC 5V ->
1x GND ->

# 3CH grayscale sensor

3x Analog Outputs -> Robot Hat v4
1x VCC ? ->
1x GND ->

#i2c Multiplexer (PCA9548A)