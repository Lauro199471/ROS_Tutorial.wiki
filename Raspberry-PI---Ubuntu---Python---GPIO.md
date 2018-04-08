![raspberry-pi-logo](https://user-images.githubusercontent.com/13907836/38463383-a4fa7888-3aae-11e8-9bfc-370161938b8d.png)![ubuntu](https://user-images.githubusercontent.com/13907836/38463391-c200ac4a-3aae-11e8-9154-c11453e0c392.jpg)![opengraph-icon-200x200](https://user-images.githubusercontent.com/13907836/38463396-d25fad16-3aae-11e8-8ccd-c909599da311.png)

We are going to use the I/O pins of the PI using Ubuntu and Python.

# GPIO Pin Library for raspberry pi
```BASH
sudo apt-get update
sudo apt-get install python-rpi.gpio python3-rpi.gpio
```

# Pinout of the PI
![raspberry_pi_circuit_note_fig2](https://user-images.githubusercontent.com/13907836/38463421-709d37d2-3aaf-11e8-92d2-334dd62b3eec.jpg)

# Blink LED
```Python
import time
import RPi.GPIO as GPIO
GPIO.setmode(GPIO.BOARD)
red = 11
GPIO.setup(red,GPIO.OUT)
GPIO.output(red,True)
time.sleep(1)
GPIO.output(red,False)
time.sleep(1)

GPIO.output(red,True)
time.sleep(1)
GPIO.output(red,False)
time.sleep(1)

GPIO.output(red,True)
time.sleep(1)
GPIO.output(red,False)
time.sleep(1)
```
# Run Program
(1) Program must run in SUDO

(2) sudo python <program>.py
