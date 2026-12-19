# Arduino Ultrasonic Distance Measurement System

## Project Overview

This project implements a distance measurement system using an Arduino microcontroller, an ultrasonic sensor, and a 16×2 I2C LCD display.

The system measures the distance between the ultrasonic sensor and a nearby object by calculating the time required for an ultrasonic pulse to travel to the object and return.

The calculated distance is displayed on an LCD screen and transmitted to the Serial Monitor for observation.

This project explores the integration of embedded programming, sensor technology, and real-time data visualization.

## Features

- Measures distance using an ultrasonic sensor.
- Calculates distance based on ultrasonic pulse travel time.
- Displays measurements in centimeters.
- Integrates a 16×2 LCD using I2C communication.
- Outputs measurements to the Arduino Serial Monitor.
- Continuously updates distance readings.
- Uses a small numerical offset in the distance calculation.

## How It Works

### 1. Ultrasonic Pulse Generation

The Arduino sends a 10-microsecond HIGH pulse through digital pin 7 to trigger the ultrasonic sensor.

### 2. Echo Detection

The sensor receives the reflected ultrasonic signal, and the Arduino measures the duration of the echo pulse through digital pin 6.

### 3. Distance Calculation

Distance is calculated using:

Distance = (Time × Speed of Sound) / 2

The program uses an approximate speed of sound of 0.0343 cm/µs.

The division by two accounts for the sound traveling to the object and returning to the sensor.

### 4. LCD Display

The calculated distance is displayed on the second row of a 16×2 LCD screen.

The first row displays a custom introductory message.

### 5. Continuous Measurement

The Arduino repeatedly collects measurements and updates the LCD and Serial Monitor.

## Technical Concepts Demonstrated

- **Embedded C++ Programming:** Developed using Arduino C++.
- **Sensor Integration:** Interfaced an ultrasonic sensor with an Arduino microcontroller.
- **Digital Input/Output:** Used digital pins to generate trigger signals and detect echo pulses.
- **Time-Based Measurement:** Applied `pulseIn()` to measure pulse duration.
- **Mathematical Modeling:** Converted time measurements into physical distances.
- **I2C Communication:** Used the `Wire` and `LiquidCrystal_I2C` libraries to communicate with an LCD.
- **Data Visualization:** Displayed measurements through an LCD and Serial Monitor.

## Technologies Used

- Arduino
- C++
- HC-SR04 Ultrasonic Distance Sensor
- 16×2 I2C LCD Display
- Arduino IDE
- Wire Library
- LiquidCrystal_I2C Library

## Pin Configuration

| Component | Arduino Pin |
|-----------|-------------|
| Ultrasonic Trigger | 7 |
| Ultrasonic Echo | 6 |
| LCD | I2C Connection |

## Distance Calculation

```cpp
float distance = (duration * 0.0343) / 2;
distance = distance + 0.2;
```

The calculation converts the measured echo duration into centimeters.

An additional 0.2 cm margin is applied to the calculated distance.

## Project Images

![Arduino Distance Measuring Device](Distance%20Device.png)
