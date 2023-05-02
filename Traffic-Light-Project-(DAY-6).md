![235464992-ad852498-7dd5-478d-aa79-1da506ade476](https://user-images.githubusercontent.com/131679822/235691030-70e8a20b-2b38-43a1-9050-893e1762873f.jpg)

**Not much has changed. I was just playing around with the wiring today trying to figure out how to make the wiring more organized.**

````

int red1 = 13;
int red2 = 10;

int yellow1 = 9;
int yellow2 = 8;

int green1 = 7;
int green2 = 6;

int button = A0;

int buzzer = 0;

#include <LiquidCrystal.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup()
{
  
  pinMode(red1, OUTPUT);
  pinMode(red2, OUTPUT);
  
  pinMode(yellow1, OUTPUT);
  pinMode(yellow2, OUTPUT);
  
  pinMode(green1, OUTPUT);
  pinMode(green2, OUTPUT);

  pinMode(button, INPUT);

  pinMode(buzzer, OUTPUT);
  
  lcd.begin(16, 2);

}

void loop()
{

    if(digitalRead(button) == HIGH) {

      changeLights2();

    } else {

    changeLights();

  }
}

void changeLights(){

digitalWrite(green1, LOW);
digitalWrite(green2, LOW);

digitalWrite(yellow1, HIGH);
digitalWrite(yellow2, HIGH);
delay(3000);

digitalWrite(yellow1, LOW);
digitalWrite(yellow2, LOW);
  
digitalWrite(red1, HIGH);
digitalWrite(red2, HIGH);
delay(7000);

digitalWrite(red1, LOW);
digitalWrite(red2, LOW);
  
digitalWrite(green1, HIGH);
digitalWrite(green2, HIGH);
  
  
  for (int i = 10; i != 0; i--) {
  
  lcd.setCursor(0, 0);
  lcd.print("WALK");
  lcd.setCursor(0, 1);
    if (i == 10) {
    
      lcd.print(i);
      digitalWrite(1, HIGH);      
      
    }else {
      
    lcd.print(i);
    lcd.setCursor(1, 1);
    lcd.print(" ");
    digitalWrite(1, HIGH);
      
    }
  digitalWrite(1, LOW);
  delay(1000);
  
    if (i == 1) {
      
      lcd.setCursor(0, 0);
      lcd.print("STOP");
      lcd.setCursor(0,1);
      lcd.print(" ");
      lcd.setCursor(1,1);
      lcd.print(" ");
      
    }
    
  }
  
}

void changeLights2() {

digitalWrite(yellow1, HIGH);

delay(3000);

digitalWrite(yellow1, LOW);

delay (3000);

digitalWrite(yellow1, HIGH);

delay(3000);

digitalWrite(yellow1, LOW);

delay (3000);

digitalWrite(yellow1, HIGH);

delay(3000);

digitalWrite(yellow1, LOW);

delay (3000);

digitalWrite(yellow1, HIGH);

delay(3000);

digitalWrite(yellow1, LOW);

delay (3000);

}