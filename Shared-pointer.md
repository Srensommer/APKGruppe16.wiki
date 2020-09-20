# Shared pointer exercise

## Exercise 1 Making a basic shared pointer

Koden til dette findes i repo'et under SharedPointer. 
Vi har ikke brugt delegating constructors. Uheldigt.

## Exercise 2 Conversions

Vi har gjort vores constructor der tager T* explicit.
Dette betyder at vi ikke tillader implicit conversion.
Hvis vi tillod implicit conversion, kunne vi komme ud i situationer, hvor compileren konverterer og bruger en anden constructor end vi egentligt ønskede.

Vi har implementeret følgende overloads:
 * = operatoren
 * \* operatoren
 * -> operatoren
 * == operatoren
 * bool() operatoren

Hovedsageligt har vi gjort det fordi vi kan 👍 
Vi synes bool() operator overloaden er ret sej og nødvendig, da en bruger i sidste ende nok ville forvente at kunne gøre noget som:

`SharedPtr<TestClass> sharedPtrTest(a);
if (bool(a))
{//Gør noget der har som forudsætning at a faktisk pejer på noget}`

På samme måde synes vi equals operatoren var nødvendig, da brugeren forventer at kunne sammenligne to shared pointers.




