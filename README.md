# Relay, Servo and Stepper Motor Control

## Aim
To interface and control a relay, servo motor and stepper motor using Arduino and understand their operation in automation applications.

## Learning Objectives
- Understand digital output control using a relay.
- Control servo motor position using PWM signals.
- Control stepper motor rotation and direction.
- Understand motor interfacing in automation systems.

## Required Components
- Arduino Uno
- 1-Channel Relay Module
- Servo Motor (SG90)
- Stepper Motor (28BYJ-48)
- ULN2003 Stepper Motor Driver
- Jumper Wires
- Breadboard

## Theory

A relay is an electrically operated switch used to control high-power devices using a low-power signal from a microcontroller.

A servo motor is used for precise angular position control. It receives PWM signals to rotate to a required angle, generally between 0° and 180°.

A stepper motor rotates in fixed angular steps. It is used in applications requiring accurate position and rotational control.

These three devices are commonly used in industrial automation and robotics.

## Connection / Tag Table

| Point | Connection | Purpose |
|---|---|---|
| Relay VCC | 5V | Power supply |
| Relay GND | GND | Common ground |
| Relay IN | D7 | Relay control |
| Servo VCC | 5V | Power supply |
| Servo GND | GND | Common ground |
| Servo Signal | D9 | Position control |
| ULN2003 IN1 | D2 | Stepper control |
| ULN2003 IN2 | D3 | Stepper control |
| ULN2003 IN3 | D4 | Stepper control |
| ULN2003 IN4 | D5 | Stepper control |
| ULN2003 VCC | 5V | Power supply |
| ULN2003 GND | GND | Common ground |

## Algorithm

1. Start the program.
2. Initialize the relay, servo motor and stepper motor pins.
3. Set the relay output to ON.
4. Wait for a specified time.
5. Turn OFF the relay.
6. Move the servo motor to 0°.
7. Rotate the servo motor to 90° and then 180°.
8. Return the servo motor to 0°.
9. Rotate the stepper motor clockwise for one complete revolution.
10. Rotate the stepper motor anticlockwise for one complete revolution.
11. Repeat the process continuously.

## Procedure

1. Open Wokwi and create a new Arduino Uno project.
2. Add a relay module, servo motor and 28BYJ-48 stepper motor with ULN2003 driver.
3. Connect the components according to the connection table.
4. Write and upload the Arduino program.
5. Start the simulation.
6. Observe the relay switching operation.
7. Verify the servo motor angular movement.
8. Observe the clockwise and anticlockwise rotation of the stepper motor.

## Program / Logic

```cpp
#include <Servo.h>
#include <Stepper.h>

#define RELAY_PIN 7
#define SERVO_PIN 9

const int stepsPerRevolution = 2048;

Servo myServo;

Stepper myStepper(
  stepsPerRevolution, 2, 4, 3, 5
);

void setup() {
  Serial.begin(9600);

  pinMode(RELAY_PIN, OUTPUT);
  myServo.attach(SERVO_PIN);

  myStepper.setSpeed(10);

  Serial.println("Motor Control Started");
}

void loop() {

  // Relay Control
  digitalWrite(RELAY_PIN, HIGH);
  Serial.println("Relay ON");
  delay(2000);

  digitalWrite(RELAY_PIN, LOW);
  Serial.println("Relay OFF");
  delay(1000);

  // Servo Motor Control
  myServo.write(0);
  delay(1000);

  myServo.write(90);
  delay(1000);

  myServo.write(180);
  delay(1000);

  myServo.write(0);
  delay(1000);

  // Stepper Motor Clockwise
  Serial.println("Stepper Clockwise");
  myStepper.step(stepsPerRevolution);
  delay(1000);

  // Stepper Motor Anticlockwise
  Serial.println("Stepper Anticlockwise");
  myStepper.step(-stepsPerRevolution);
  delay(1000);
}
```

## Expected Output

- Relay switches ON and OFF at the specified intervals.
- Servo motor moves through 0°, 90° and 180° positions.
- Stepper motor rotates one complete revolution clockwise.
- Stepper motor rotates one complete revolution anticlockwise.
- All operations repeat continuously.

## Output
<img width="1190" height="861" alt="Screenshot 2026-12-18 162729" src="https://github.com/user-attachments/assets/cae998cd-6634-4aea-a909-93fdf2cdc6f8" />
<img width="1826" height="835" alt="Screenshot 2026-12-18 162907" src="https://github.com/user-attachments/assets/82f9c79f-5682-4784-8ac6-d2adeda3059a" />
<img width="1021" height="931" alt="Screenshot 2026-12-18 162716" src="https://github.com/user-attachments/assets/80fe6f66-afef-433f-8e1e-4c5b6422cbda" />


## Result

The relay, servo motor and stepper motor were successfully interfaced with Arduino. Their switching, angular positioning and rotational operations were verified through simulation.
