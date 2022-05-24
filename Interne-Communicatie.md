De communicatie tussen front- en backend verloopt via een REST API. De REST API heeft een database met woorden en zinnen, die door de frontend applicatie gebruikt worden om alles weer te geven en om nieuwe woorden naartoe te posten. De REST API functioneert hierin als een repository pattern, en slaat en haalt gegevens op in de backend zonder dat de frontend hier kennis van heeft. Om deze communicatie te faciliteren wordt er gebruik gemaakt van JSON bestanden om dit dataverkeer te begeleiden.

## Sessie communicatie ##

Het verzoek om een sessie te starten of joinen ziet er als volgt uit:

```
{
  "nickname": "<text, not null>",
  "sessieid": "<text, nullable>"
}
``` 

De REST API stuurt een reactie terug met de huidige sessie erin. Deze heeft de volgende vorm:

```
{
  "sessieid": "<text, not null>",
  "player_1": "<text, not null>",
  "player_2": "<text, nullable>",
  "player_3": "<text, nullable>",
  "player_4": "<text, nullable>",
  "player_5": "<text, nullable>",
  "player_6": "<text, nullable>"
}
```

In deze sessie gegevens zitten dus:
* De sessie-ID van het spel,
* De namen van de eerste 6 spelers die het spel gejoined zijn. Wanneer een zevende speler probeert te connecten, zijn er dus teveel spelers. De naam van de speler komt dan niet terug bij de eerste 6. De response veranderd echter niet, het is de taak van de frontend om te herkennen dat de speler niet bij de lijst van spelers zit en hier een bericht op terug te geven (en het spel te annuleren).

## Mad lib communicatie ##

Wanneer er een mad lib gemaakt moet worden voor de sessie, wordt de volgende JSON opgestuurd bij de request:

```
{
  "sessieid": "<text, not null>",
  "request": "mad lib"
}
```

De response bevat alle informatie om een spelronde mee te draaien:

```
{
  "mad lib": "<text in format: $CATEGORY_WORD is in sentence>",
  "category_word": {
    "category_word_1": "<text, not null>",
    "category_word_2": "<text, not null>",
    "category_word_3": "<text, not null>",
    "category_word_4": "<text, not null>"
  }
}
```

De REST API zoekt op of er al een mad lib aan de sessie is gekoppeld. Zo ja, dan wordt deze mad lib in de reactie gezet. Per categorie in de mad lib worden en 4 woorden random gegenerate en aan de JSON toegevoegd.

Een mad lib kan er bijvoorbeeld zo uit zien (in de database):
`A malicious $CREATURE drowns at a $EVENT to clean the $SUBSTANCE from another $OBJECT.`

Een voorbeeld response kan zijn:

```
{
  "mad lib": "A malicious $CREATURE drowns at a $EVENT to clean the $SUBSTANCE from another $OBJECT.",
  "creature": {
    "creature_1": "Gecko",
    "creature_2": "Lynx",
    "creature_3": "Homo sapiens",
    "creature_4": "Tyrannosaurus Rex"
  },
  "event": {
    "event_1": "Birthday party",
    "event_2": "Community Cleanup",
    "event_3": "Car race",
    "event_4": "Paddle game"
  },
  "substance": {
    "substance_1": "Alcohol",
    "substance_2": "Oil",
    "substance_3": "Peanut Butter",
    "substance_4": "Honey"
  },
  "object": {
    "object_1": "Baseball Bat",
    "object_2": "Smartphone",
    "object_3": "Drinking bottle",
    "object_4": "Lighter"
  }
}
```

## Punten communicatie ##

Bij het overgaan naar de volgende ronde, wordt de sessie opnieuw opgevraagd, maar er kunnen nu ook punten opgestuurd worden om toe te voegen aan de spelers.

Een request ziet er dan zo uit:

```
{
  "nickname": "<text, not null>",
  "score_increase": "<text (integer), nullable>",
  "sessieid": "<text, nullable>"
}
``` 

De REST API stuurt een reactie terug met de huidige sessie erin. Deze heeft de volgende vorm:

```
{
  "sessieid": "<text, not null>",
  "player_1_name": "<text, not null>",
  "player_1_score": "<text (integer), nullable>",
  "player_2_name": "<text, nullable>",
  "player_2_score": "<text (integer), nullable>",
  "player_3_name": "<text, nullable>",
  "player_3_score": "<text (integer), nullable>",
  "player_4_name": "<text, nullable>",
  "player_4_score": "<text (integer), nullable>",
  "player_5_name": "<text, nullable>",
  "player_5_score": "<text (integer), nullable>",
  "player_6_name": "<text, nullable>"
  "player_6_score": "<text (integer), nullable>"
}
```
