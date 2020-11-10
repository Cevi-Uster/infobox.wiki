Das Chäschtlizettel Plugin verfügt über ein REST API, über welches die Chäschtlizettel Informationen leicht in andere Webseiten oder Mobile Apps eingebunden werden können. Das API ist nahtlos in das [REST API von Wordpress](https://developer.wordpress.org/rest-api/) integriert. Folgende Operationen stehen für nicht eingeloggte Benutzer zur Verfügung

## Lesen der Stufenliste
### URL
`https://www.example.com/wp-json/chaeschtlizettel/v1/stufen`

example.com muss durch die URL deiner WordPress Installation ersetzt werden.

### Beispielantwort
`
[
  {
    "stufen_id": "13",
    "name": "Fröschli",
    "abteilung": "f",
    "jahrgang": "2014",
    "email": "froeschli.uster@example.com"
  },
  {
    "stufen_id": "18",
    "name": "Mahony",
    "abteilung": "f",
    "jahrgang": "2013",
    "email": "mahony.uster@example.com"
  }
]
`

## Lesen eines Chäschtlizettels

### URL
`https://www.example.com/wp-json/chaeschtlizettel/v1/chaeschtlizettel/18`

example.com muss durch die URL deiner WordPress Installation ersetzt werden.

18 muss durch die ID der Stufe ersetzt werden, von welcher der Chäschtlizettel geladen werden soll.

### Beispielantwort
`{"stufen_id":"18","geaendert":"2020-11-03T07:36:04+01:00","wo":"Harass","von":"2020-11-07T14:00:00+01:00","bis":"2020-11-07T16:30:00+01:00","mitnehmen":"-Getr\u00e4nk\r\n-wetterangepasste Kleidung","infos":"Bitte per Abmeldeknopf abmelden.\r\nWir freuen uns auf euch!","email":"mahony.uster@cevi.ch"}
`