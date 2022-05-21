# Acceptatie criteria Madder Libs Applicatie

## Usecase: Tijdslimiet instellen
Acceptatiecriteria: Een timer is zichtbaar, beëindigd de ronde en is kloppend met de ingestelde tijdsperiode.

Testcase:
- Zet timer aan: een UI test bevestigd dat het element zichtbaar is.
- Zet timer uit: een UI test bevestigd dat het element niet zichtbaar is.
- Zet timer aan op 5 seconden. Test ronde zonder input. Na 5 seconden wordt de ronde beëindigd.
- Zet timer aan op 10 seconden. Test ronde zonder input. Na 10 seconden wordt de ronde beëindigd.
- Zet timer uit. Test ronde zonder input. Na 35 seconden is het ronde nog steeds gaande.

## Usecase: (De)activeer profanity filter
Acceptatiecriteria: Een profanity filter kan aan of uit gezet worden en blokkeert ongewenste woorden.

Testcase:
- Zet filter aan: stuur een foutief woord op. Het filter blokkeert het woord.
- Zet filter uit: stuur hetzelfde woord op. Het filter blokkeert het woord niet.

## Usecase: Nickname invoeren
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.

## Usecase: Sessie invoeren
Acceptatiecriteria: Een bestaande sessie kan gejoined worden of een nieuwe sessie begonnen worden.

Testcase:
- Voer een sessie-ID in die niet bestaat. De applicatie geeft een foutmelding.
- Voer geen sessie-ID in. De applicatie wijst een sessie-ID toe. Controleer dat deze niet null is.
- Start een nieuwe sessie. Probeer deze sessie te joinen. Beide instanties hebben dezelfde sessie-ID.

## Usecase: Kies woorden
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.

## Usecase: Shuffle woorden
Acceptatiecriteria: De woorden set binnen een categorie is veranderd.

Testcase:
- Genereer vier woorden in een gekozen categorie. Shuffle de woorden. Controleer dat er vier andere woorden zijn gekozen. Controleer dat de vier andere woorden in de juiste categorie zitten.

## Usecase: Rapporteer woord
Acceptatiecriteria: De woorden die gerapporteerd worden zijn niet meer in de sessie te zien en staan op de ban list voor de sessie.

Testcase:
- Voeg een woord toe aan de dataset. Start een sessie. Rapporteer het woord. Vraag de ban list op. Controleer dat het woord op de ban list staat.

## Usecase: Maak mad lib
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.

## Usecase: Stem op leukste mad lib
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.
