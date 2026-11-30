🇩🇪 Deutsch | 🇬🇧 [English](SECURITY.md)

# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist ein Kurs für Anfänger, kein Produkt mit Bereitschaftsdienst. Eine
Antwort kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Sehr klein. Der Beispielcode unter [`courses/`](courses/) sind Konsolen-
programme, die auf dem Rechner des Lernenden laufen: kein Dienst, kein Netz,
keine Anmeldung, keine Daten von Dritten.

Was hier zählt, ist etwas anderes: **was der Kurs lehrt.** Er ist dafür
gebaut, unverändert weitergegeben zu werden — man schickt jemandem den Link,
und er fängt an. Anfänger übernehmen, was hier steht, ohne es zu prüfen.

Eine echte Meldung ist deshalb: der Kurs stellt eine unsichere Vorgehensweise
als richtig dar. Etwa Zugangsdaten im Quelltext, eine SQL-Abfrage durch
Zeichenkettenverkettung oder eine verschluckte Ausnahme als empfohlenes
Vorgehen. Ein solcher Fund wiegt schwerer als eine Lücke in einem Werkzeug,
das nur ich benutze.

Dass ein Beispiel bewusst einfach gehalten ist und eine Prüfung weglässt, die
in echter Software stehen müsste, ist **keine** Lücke — sofern der Text das
benennt. Wenn er es nicht benennt, ist genau das die Meldung.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Bauen, Verweise und zweisprachige Dateipaare bei jedem Pull Request | `.github/workflows/ci.yml` |
| Dependabot wöchentlich, Sicherheitswarnungen, private Meldung | `.github/dependabot.yml`, Repository-Einstellungen |
