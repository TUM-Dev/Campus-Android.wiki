die Rückgabe der API für ein inaktives/gelöschtes Token ist:

```
<?xml version="1.0" encoding="utf-8"?>
<error>
<message>Token ist nicht bestätigt oder ungültig!</message>
</error>
```

Die Rückgabe der API für ein aktives Token beim Aufruf einer Funktion ohne
Berechtigung ist z.B.:
```
<?xml version="1.0" encoding="utf-8"?>
<error>
<message>Keine Rechte für Funktion "studienbeitragsstatus"</message>
</error>
```

Ausnahme ist die Funktion isTokenConfirmed, sie liefert nie einen Fehler
sondern:
```
<?xml version="1.0" encoding="utf-8"?>
<confirmed>false</confirmed>
```

Wenn der Token nicht aktiviert wurde oder garnicht existiert

Bzw:
```
<?xml version="1.0" encoding="utf-8"?>
<confirmed>true</confirmed>
```

Wenn der Token aktiviert wurde.