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

Als een nachtlamp modus actief is, zal er ook gecontroleerd of de nachtlicht variable (die via timer1 wordt geïncrementeerd) 15 min heeft overschreden. Na 15 min zal de robox in slaapstand gaan.
![knoppen menu](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/button.png)

## audio render
De audio render functie zal eerst de batterijspanning controleren en:
- als ze laag (< 3,5V) of kritisch (< 3,2V) is de respectievelijke LED effecten tonen.
- als ze langer dan 30s continu kritisch is (om spanningsfluctuaties van de bluetooth module of versterker op te vangen) de boombox uit zetten.
- als de batterijspanning groter is dan 3.5V zullen de normale LED effecten worden getoond.
![audio render](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/audio_render.png)

## Interrupt service routines
De hardware van de MCU kan zo worden ingesteld dat wanneer er zich een plotse gebeurtenis voordoet, het hoofdprogramma kan onderbroken worden en er een in een kleine functie op gereageerd kan worden. Deze functies worden ook wel ISR of Interrupt Service Routines genoemd. In de software worden deze gebruikt voor (nota: timer1 wordt hergebruikt voor verschillende functies. Iedere functie heeft zijn eigen ISR):
- ADC_vect: wanneer de ADC klaar is en een nieuwe spanningswaarde heeft gemeten. Het resultaat wordt in het programma dan weggeschreven in een globale variabele.
- INT0_vect: wanneer de MCU in slaap modus wordt geplaatst (om zo spaarzaam mogelijk te zijn met de batterij) kan hij terug wakker worden gemaakt door op de aan-uit knop te drukken.
- TIMER0_COMPA_vect: timer 0 wordt gebruikt om de PWM (50Hz) voor de LED's te genereren, zodat deze kunnen ingesteld op 6 bit RGB waarden.
- TIMER1_COMPA_vect: voor de "beat detection" om de LED's te laten knipperen op het ritme van de muziek.
- TIMER1_OVF_vect: om in het button menu korte en lange druktoetsen te kunnen detecteren.
- TIMER1_COMPB_vect: incrementeren van de nachtlicht modus.


# Software description

## main
![main diagram](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/main.png)

## button menu
![knoppen menu](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/button.png)

## audio render
![audio render](https://github.com/seeseemelk/robox/blob/master/documentation/Instruction%20manuals/audio_render.png)