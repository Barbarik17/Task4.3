// Pin definitions
const int buttonPin = 2;
const int sensor1Pin = 3;
const int led1 = 4;  // Red (button)
const int led2 = 5;  // Blue (PIR)
const int led3 = 6;  // Green (Timer)

bool led1State = false;
volatile bool led2State = false;

// For LED3 blinking
unsigned long previousMillis = 0;
const long interval = 2000;
bool led3State = false;

// For button polling
bool lastButtonState = LOW;

void sensor1ISR() {
  led2State = !led2State;
  digitalWrite(led2, led2State);
  Serial.println("Motion detected - Blue LED toggled");
}

void setup() {
  Serial.begin(9600);

  pinMode(buttonPin, INPUT);
  pinMode(sensor1Pin, INPUT);
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
  pinMode(led3, OUTPUT);

  attachInterrupt(digitalPinToInterrupt(sensor1Pin), sensor1ISR, FALLING);
}

void loop() {
  // ---------- Button Polling ----------
  bool currentButtonState = digitalRead(buttonPin);

  if (currentButtonState == HIGH && lastButtonState == LOW) {
    // Button was just pressed
    led1State = !led1State;
    digitalWrite(led1, led1State);
    Serial.println("Button pressed - Red LED toggled");
    delay(50); // basic debounce
  }

  lastButtonState = currentButtonState;

  // Timer for Green LED 
  unsigned long currentMillis = millis();
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis;
    led3State = !led3State;
    digitalWrite(led3, led3State);

    Serial.print("Timer event - Green LED is now ");
    Serial.println(led3State ? "ON" : "OFF");
  }
}
