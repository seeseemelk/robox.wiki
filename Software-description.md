# Software beschrijving

[Firmware bestanden](https://github.com/seeseemelk/robox/tree/master)

## main
De hoofdlus van de robox bestaat uit een eenmalige initialisatie (instellen van de timers, I/O direction registers configureren, etc.), daarna wordt:
1. De drukkop uitgelezen en indien ingedrukt, bepaald in welke nieuwe modus de MCU moet geconfigureerd worden. (normale modus, alleen muziek, regenboog, nachtlicht, ...)
1. De ADC wordt ingesteld om de spanning te meten van de batterij.
1. In de audio render effects functie worden de LED's ingesteld (kipperen op de muziek, RGB modus, uit, batterij effecten (lage spanning, opladen))
![main diagram](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/main.png)

## knoppen menu
Eerst wordt er gecontroleerd of de kop wel degelijk is ingedrukt. Indien dat zo is wordt de functie opgeroepen die zal moeten bepalen of er kort of lang op de kop wordt gedrukt. Het resultaat hiervan (samen met de huidige modus) wordt gebruikt om de MCU op een nieuwe modus in te stellen.

Als een nachtlamp modus actief is, zal er ook gecontroleerd of de nachtlicht variable (die om de 20ms via timer0 wordt geïncrementeerd) 15 min heeft overschreden. Na 15 min zal de robox in slaapstand gaan.
![knoppen menu](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/button.png)

## audio render
De audio render functie zal eerst de batterijspanning controleren en:
- als ze laag (< 3,5V) of kritisch (< 3,2V) is de respectievelijke LED effecten tonen.
- als ze langer dan 30s continu kritisch is (om spanningsfluctuaties van de bluetooth module of versterker op te vangen) de boombox uit zetten.
- als de batterijspanning groter is dan 3.5V zullen de normale LED effecten worden getoond.
![audio render](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/audio_render.png)

# Software description

## main
![main diagram](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/main.png)

## button menu
![knoppen menu](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/button.png)

## audio render
![audio render](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/audio_render.png)