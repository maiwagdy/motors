# DC Motor Control

## Overview
A DC drive controls a DC motor by changing the amount of electrical power supplied to it.  
The power can come from an AC source or a DC source, and the drive provides the motor with a controlled DC voltage to manage its operation.

---

# Methods of Controlling a DC Motor

## 1. Voltage Control
The speed of the motor can be changed by increasing or decreasing the supplied voltage.

- Higher voltage → Faster speed
- Lower voltage → Slower speed

---

## 2. Pulse-Width Modulation (PWM)
PWM controls the motor by turning the power on and off very quickly.  
The average power delivered to the motor determines its speed.

### Advantages
- Efficient power usage
- Accurate speed control

---

## 3. Direction Control
The direction of rotation can be changed by reversing the polarity of the voltage connected to the motor.

This is commonly done using an H-bridge motor driver circuit.

- Normal polarity → Forward rotation
- Reversed polarity → Reverse rotation

---

## 4. Current Control
Controlling the amount of current supplied to the motor helps control its torque (turning force).

- Higher current → More torque
- Lower current → Less torque

This method is useful in applications that require precise motor performance.
