# Stratégie générale
L'idée est de souder des connecteurs sur des cartes à souder Upesy medium (30 lignes), et de faire des cables entre ces connecteurs et les modules.
Il y aurait une deuxième carte pour souder des header femelle pour un rpi pico.
Les deux cartes sont reliées par des fils soudés et des entretoises pour pas que ça bouge
Les connecteurs coté carte seront des jst xh
Les connecteurs coté modules sont des dupont


# Modules
- NFC : 8 fils
- sd : 6 fils
- rtc : 4 fils (32K et SQW sont inutilisés)
- buzzer : 3 fils
- ecran 4 fils
- Alim 2 fils
- Bouton (1fil intégré)
Ca fait 28 fils en tout

# Détail
## NFC
pn523 | pico gpio | pico pin
-- | -- | --
sck | 10 (spi1 sck) | 14
miso | 12 (spi1 rx) | 16
mosi | 11 (spi1 tx) | 15
ss | 13 (spi1 csn) | 17
vcc | 3v3 out | 36
gnd | gnd | 18
irq | 17 | 22
rsto | 16 (gpio16) | 21

## SD

SD SPI Controller | GPIO Pins
-- | --
gnd | gnd | 18
vcc | 3v3 out | 36
SPI0_RX (MISO) | GP4
SPI0_TX (MOSI) | GP3
SPI0_SCK | GP2
SPI0_CSn | GP1

## RTC
rtc | pico gpio | pico pin
-- | -- | --
gnd | gnd | 18
vcc | 3v3 out | 36
sda | i2c1 gp6 | 9
scl | i2c1 gp7 | 10
sqw | - |  
32k | - |  

## Buzzer
buzzer | pico gpio | pico pin
-- | -- | --
gnd | gnd | 18
vcc | 3v3 out | 36
pwm| gpio 15  | 20

## Ecran
ssd1306| pico gpio | pico pin
-- | -- | --
gnd | gnd | 18
vcc | 3v3 out | 36
scl| gpio 21  | 27
sda| gpio 20  | 26

## Bouton
bouton | pico gpio | pico pin
-- | -- | --
i/o | gpio 14 | 19

# Pico

![pico pinout](/figures/pico_pinout.png)  

Usage| pico gpio | pico pin
-- | -- | --
SPI0_CSn  SD | GP1 | 2
SPI0_SCK  SD | GP2 | 4
SPI0_TX (MOSI)  SD | GP3 | 5
SPI0_RX (MISO)  SD| GP4 | 6
sda rtc | i2c1 gp6 | 9
scl rtc | i2c1 gp7 | 10
sck pn523  | 10 (spi1 sck) | 14
mosi pn523 | 11 (spi1 tx) | 15
misopn523 | 12 (spi1 rx) | 16
ss pn523 | 13 (spi1 csn) | 17
button | gpio 14 | 19
buzzer | gpio 15 | 20
rsto pn523 | 16 (gpio16) | 21
irq pn523 | gpio 17 | 22
scl ssd1306| gpio 21  | 27
sda ssd1306| gpio 20  | 26
vcc | 3v3 out | 36
Alim | VSYS | 39

## Schema

![Schema](/schema/schema.png)
