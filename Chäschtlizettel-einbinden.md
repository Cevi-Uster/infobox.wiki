Sobald mindestens eine Stufe erfasst ist (siehe Kapitel [Stufen verwalten](../Stufen-verwalten)). Kann der Chäschtlizettel der Stufe auf einer beliebigen WordPress Seite eingebunden werden.

## Shortcode Block einfügen
Der Chäschtlizettel einer bestimmten Stufe wird über einen Shortcode eingefügt. Füge dazu im Gutenberg Editor einen neuen Block vom Typ Shortcode ein.

![Shortcode Block erstellen](https://github.com/Cevi-Uster/infobox/blob/master/screenshots/newshortcode.png)

## Shortcode eingeben
Gib im neu eingefügten Shortcode Block folgenden Text ein `[chae stufenid=<ID der stufe>]`. Ersetze <ID der Stufe> durch die ID der Stufe von welcher du den Chäschtlizettel anzeigen möchtest. Im folgenden Beispiel haben wir die Stufe mit der ID 18 verwendet.

![Shortcode Block konfigurieren](https://github.com/Cevi-Uster/infobox/blob/master/screenshots/shortcodeblock.png)

## Abschluss
Speicher zum Schluss die Seite ab überprüfe das Ergebniss in der Preeview ansicht. Wenn du mit dem Ergebnis zufrieden bist, kannst du die Seite Publizieren. Von nun an, wird auf dieser Seite immer der aktuelle Chäschtlizettel der gewählten Stufe angezeigt, falls einer vorhaden ist. Ansonsten wird nur der Text "Keine Informationen vorhanden" angezeigt.
