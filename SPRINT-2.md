# Circuit Diagram
![WhatsApp Image 2023-02-28 at 23 11 22](https://user-images.githubusercontent.com/120017603/222104637-60c96965-0026-4b8a-931d-91155718316d.jpg)
# Code used:
void setup( ) 
{ 
pinMode(9, INPUT); //Initialize the digital pin as output 
 pinMode(10, OUTPUT);
 pinMode(11, OUTPUT);
 pinMode(12, OUTPUT);
 pinMode(13, OUTPUT);
 } 
void loop( ) 
{
 int a=digitalRead(9);
 if(a==0)
 {
   
 digitalWrite(10,LOW);
   digitalWrite(11,HIGH);
      delay(2000);
  digitalWrite(10,LOW);
   digitalWrite(11,LOW);
      delay(1000);
 digitalWrite(10,HIGH);
   digitalWrite(11,LOW);
   delay(2000);
  digitalWrite(10,LOW);
   digitalWrite(11,LOW);
      delay(1000);
      //
  digitalWrite(10,LOW);
   digitalWrite(11,HIGH);
      delay(2000);
  digitalWrite(10,LOW);
   digitalWrite(11,LOW);
      delay(1000);
 digitalWrite(10,HIGH);
   digitalWrite(11,LOW);
   delay(2000);
  digitalWrite(10,LOW);
   digitalWrite(11,LOW);
      delay(1000);
 
  digitalWrite(12,LOW);
   digitalWrite(13,HIGH);
      delay(1000);
  digitalWrite(12,LOW);
   digitalWrite(13,LOW);
      delay(1000);
 digitalWrite(12,HIGH);
   digitalWrite(13,LOW);
   delay(1300);
  digitalWrite(12,LOW);
   digitalWrite(13,LOW);
      delay(1000);
 }
 
}
# Working Images
![IMG20230220091826](https://user-images.githubusercontent.com/120017603/222105724-66970d82-5f08-43b7-910c-5da5ad4aba08.jpg)
