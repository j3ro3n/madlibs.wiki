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

Testcase:
- Voer naam in: een UI test bevestigd dat op het volgende scherm de gekozen naam correct is overgenomen en weergegeven.
- Zet profanity filter aan: stuur een foutief woord op als onderdeel van de naam. De naam wordt opgeschoond en vervangen door iets super schattigs.

## Usecase: Sessie invoeren
Acceptatiecriteria: Een bestaande sessie kan gejoined worden of een nieuwe sessie begonnen worden.

Testcase:
- Voer een sessie-ID in die niet bestaat. De applicatie geeft een foutmelding.
- Voer geen sessie-ID in. De applicatie wijst een sessie-ID toe. Controleer dat deze niet null is.
- Start een nieuwe sessie. Probeer deze sessie te joinen. Beide instanties hebben dezelfde sessie-ID.
- Start een sessie: een UI test bevestigd dat de sessie-ID te lezen is in het scherm.
- Join een sessie: een UI test bevestigd dat beide sessie-IDs op het scherm hetzelfde zijn.

## Usecase: Kies woorden
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.

Testcase:
- Voer een UI test uit waarbij willekeurig standaard keuzen gemaakt worden. Voer de antwoorden in, en controleer dat de gekozen woorden in de resultaat-zin terug te lezen zijn.
- Voer een UI test uit waarbij alleen eigen antwoorden gegeven worden. Voer de antwoorden in, en controleer dat de bedachte woorden in de resultaat-zin terug te lezen zijn.
  (Bij bovenstaande moeten de test woorden niet opgeslagen worden in de database.)

## Usecase: Shuffle woorden
Acceptatiecriteria: De woorden set binnen een categorie is veranderd.

Testcase:
- Genereer vier woorden in een gekozen categorie. Shuffle de woorden. Controleer dat er vier andere woorden zijn gekozen. Controleer dat de vier andere woorden in de juiste categorie zitten.
- Controleer dat dit ook in een UI context werkt.

## Usecase: Rapporteer woord
Acceptatiecriteria: De woorden die gerapporteerd worden zijn niet meer in de sessie te zien en staan op de ban list voor de sessie.

Testcase:
- Voeg een woord toe aan de dataset. Start een sessie. Rapporteer het woord. Vraag de ban list op. Controleer dat het woord op de ban list staat.
- Doe een UI test waarbij een woord verbannen wordt. Dit woord moet vervangen worden.

## Usecase: Maak mad lib
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.

Testcase:
- Voer een UI test uit waarbij een Mad lib gemaakt wordt, controleer dat de keuzes correct weergegeven worden. (Duplicaat van 'Kies woorden')

## Usecase: Stem op leukste mad lib
Voor deze usecase zijn geen verdere acceptatiecriteria van toepassing, aangezien het over een I/O operatie gaat.

Testcase:
- Voer een UI test uit waarbij 3 instanties Mad Libs maken. Laat twee instanties op 1 zin stemmen en één instantie op een andere. Controleer dat de juiste zin wint en dat de juiste instantie punten krijgt.
