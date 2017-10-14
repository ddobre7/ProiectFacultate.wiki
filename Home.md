Proiect Sincretic – Sem. 1
Temă proiect sincretic : Se va realiza un sistem de tip color-sorter pe bază de
microcontroller, care va efectua sortarea unor obiecte sferice pe minimum 3 culori, folosind:
● Un servomotor pentru deplasarea obiectelor pe rând de la sursă la senzor.
● Un senzor de culoare realizat dintr-un LED de tip RGB și un fotorezistor.
● Un servomotor pentru poziționarea recipientului corespunzător culorii identificate.
Sistemul va dispune de o interfață realizată în C#/Python ce va expune atât starea
sistemului, cât și numărul total de obiecte sortate din fiecare culoare.
Sugestie de construcție:
Repository cod sursă: https://github.com
Mediu de programare: Atmel Studio - http://www.atmel.com/microsite/atmel-studio/
Datasheet: Atmega328p
● Prezentarea 1: Schema Hardware, Bill of materials, Blink LED pinul 13 (PB5) la 1s.
● Prezentarea 2: Control servomotor prin semnal PWM (50Hz). Servomotorul va
parcurge distanța dintre 0 și 180 de grade într-o buclă infinită.
● Prezentarea 3: Citirea valorilor fotorezistorului cu ajutorul CAN(ADC). Transmiterea
valorilor prin comunicație serială la baudrate 115200 către PC.
● Prezentarea 4: Calibrare senzor culoare. Se măsoară valoarea fotorezistorului pentru
fiecare dintre cele 3 culori ale ledului RGB și se determină culoarea obiectului.
● Prezentarea 5: Interfață grafică PC.
● Prezentarea 6: Integrare sisteme.
Prezentări obligatorii săptămână pară: Miercuri (grupa 1) 18:00 - 20:00, Joi 18:00 - 20:00
Prezentări obligatorii săptămână impară: Luni 18:00 - 20:00, Miercuri (grupa 2) 18:00 - 20:00