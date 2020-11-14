## Arduino 

- 10-bit ADC

## Teensy

3.6:
- 25 Analog Inputs to 2 ADCs with 13 bits resolution
- 2x DAC 12 bit

## I/O expand to 16 GPIO

- https://www.best-microcontroller-projects.com/mcp23017.html

## Attach switch to interrupt

```c
#define PinInt1 23

void setup() {
  Serial.begin(115200);
  pinMode(PinInt1, INPUT_PULLUP); // sets the digital pin as output
  attachInterrupt(PinInt1, isrService, FALLING); // interrrupt 1 is data ready
}

void loop()
{
  delay(1000);
  Serial.println("Running");
}

// watermark generates this interrupt
void isrService()
{
  Serial.println("At ISR0");
}
```