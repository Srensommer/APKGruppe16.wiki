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
 * == operatoren - se næste exercise
 * bool() operatoren

Hovedsageligt har vi gjort det fordi vi kan 👍 
Vi har implementeret bool() operatoren for at løse 2.2.2. Dette medfører også at en bruger i sidste ende nok ville forvente at kunne gøre noget som:

`SharedPtr<TestClass> sharedPtrTest(a);
if (bool(sharedPtrTest))
{//Gør noget der har som forudsætning at a faktisk pejer på noget}`

Og det kan han med bool() operator overloaden. 

Implementationen af == operatoren findes også i .h filen, og her ses at vi sammenligner pointers og intet andet.
Testen af == operatoren er i .cpp filen.

## Exercise 3 

Et lidt rodet forsøg på at løse dette findes i vores kode.
Vi har implementeret dette ved at lave en abstrakt klasse med en pure virtual operator(), som vi nedarver fra for at lave implentationen af Helper.
Begge er template classes, og tager en funktor som template argument, der bruges til at nedlægge resourcerne ved destruction. 

Dette er ikke blevet gennemtestet, så det er muligt der er mangler.

## Exercise 4

Der går nogle ting i stykker ved at flytte SharedPtr i sit eget namespace, da compileren nu ikke kan finde navnene op funktionerne og klasserne vi kalder. Det kan den hvis vi laver ændrer SharedPtr constructor kaldet til at være qualified. Dette gøres vha. ::. 

`sharedPointerNamespace::SharedPtr<TestClass> sharedPtrTest(a);`

Det er derimod ikke nødvendigt at bruge qualified navne, til at lave f.eks. sharedPtrTest == sharedPtrTest, da compileren ved at disse er af typen sharedPointerNamespace::SharedPtr<>, og derfor ikke har brug for qualifieren igen.
