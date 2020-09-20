# Exercise 1 Implementing class MyArray Template

## Exercise 1.1

Koden til opgaven findes i Template mappen. MyArray implementationen findes i Template.h filen, og tests dertil er at finde i Template.cpp filen.

## Exercise 1.2

myfind er implementeret i .cpp som en fri funktion, og tests af den er i samme fil i main.

## Exercise 1.3

Grunden til det går galt er at doubles ikke er det samme som ints, og vi eksplicit fortæller den det skal være doubles, men derefter giver den ints.
Vi kan fikse dette ved at ændre 3 til 3.0, da compileren opfatter 3.0 som en double, og derfor ikke skal lave nogen implicit conversion.
Vi fikser problemet ved at lave en copy constructor, der implicit konverterer fra en til den anden. 

## Exercise 1.4

Disse udvidelser findes i .h filen.

Vi håndterer ikke arrays af forskellige længde. Vi havde en implementation tidligere der håndterede dem, men vi valgte at gå fra det igen, da den måde vi gjorde det på, uden tvivl ville forvirre brugeren.
Hvis arrayet var for småt blev de første elementer sat ind som almindeligt, men alt over det "lille" array kom ikke med.
Hvis arrayet var for stort blev alle elementerne sat ind, og vi begyndte derefter at sætte alle elementerne ind igen. Lidt som om det looper det array vi ønsker at kopiere.

# Exercise 2 Partial specialization

## Exercise 2.1

Vi laver en partial specialization til tilfældet med pointers. Signaturen for denne template klasse ser således ud

`template<typename T, size_t s>
class MyArray<T*, s>`

Og kan findes i .h filen.

Vi er ikke helt nået til en konklusion omkring fill, men vi nåede umiddelbart frem til, at den skal slettes eller fylde nullptr's, da det umiddelbart ellers ikke bliver ret intuitivt for den endelige bruger.

## Exercise 2.2

Overloaden af vores myfind findes som en løs funktion i .cpp.
Den ligger tæt op af den originale, men håndterer blot T** istedet for T*.

## Exercise 2.3

Det er en løsning at bruge partial specialization, da det håndterer et specielt tilfælde.
Vi kender en anden måde at løse sådanne "specielle tilfælde" på. Overloading.
Så en anden løsning kunne have været at overloade istedet.
Overloading kan være meget simplere, men er selvfølgelig ikke altid ligeså generisk en løsning som templates.
Overloading kommer også med den fordel, at overload resolution er noget simplere end template function overload resolution kan ende ud i at blive.

# Exercise 3

Quiz tid!

1. U::value_type er af samme type som templaten bliver instantieret med. (Typename U)

2. ?

3. auto bliver her brugt til at skrive et range based for-loop, uden at skulle skrive en lang og træls type.

4.  ?

Exercise 3 blev vi ikke helt færdige med  :)