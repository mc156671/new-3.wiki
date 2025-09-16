Tabelle 1NF

```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```

Tabelle 2NF
```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

2NF_Student (_Nachname_, _Vorname_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse)

2NF_Fehlstunden (_Nachname_, _Vorname_, _Geburtsdatum_, _Schuljahr_, _Halbjahr_, Fehlstd, UnetschFahlstd)

2NF_Noten (_Nachname_, _Vorname_, _Geburtsdatum_, _Schuljahr_, _Halbjahr_, _Fächer_, Noten,

2NF_Zeugnissdatum (_Schuljahr_, _Halbjahr_, Zeugnisdatum)

2NF_Bestanden (_Nachname_, _Vorname_, _Geburtsdatum_, _Schuljahr_, Bestanden)
```