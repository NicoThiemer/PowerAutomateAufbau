2 – Arbeiten mit Schleifen in einem Workflow
::: secondary
## Szenario
In diesem Lab werden wir in dem Workflow eine Schleife einbauen, sodass 15 Sekunden lang E-Mails versendet werden.
:::
### Aufgabe 1 – Dem Workflow eine Schleife hinzufügen
1. [ ]  Sie sollten sich noch im Edit-Modus des vorher erstellten Workflows befinden. Klicken Sie auf das + Symbol zwischen den Aktionen **Initialize variable** und **Send an email (V2)**
2. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach variable.
3. [ ]  Klicken Sie auf **Initialize variable** in dem Konnektor Variable.
4. [ ]  In der erscheinenden Konfiguration klicken Sie auf den Namen oben links und ersetzen die Zeichenkette **Initialize variable 1** mit Initialize variable DoCounter.
5. [ ]  Geben Sie folgende Daten für die Variable ein:
	- **Name**: DoCounter
	- **Type**: String
6. [ ]  Im Feld **Value** klicken Sie in der blauen Kartusche auf das untere, das Formelsymbol. 
7. [ ]  In dem erscheinenden Fenster gibt es oben ein Eingabefeld. Geben Sie dort  addSeconds(utcNow(),15) ein und klicken Sie unten auf **Add**. Damit werden zur aktuellen Zeit 15 Sekunden addiert. Dies ist dann der Wert, wie lange die Schleife warten wird. Da die Ausführung auch Zeit braucht, werden es nicht ganz exakt 15 Sekunden sein.
8. [ ]  Klicken Sie unter der eben angelegten Aktion auf das + Symbol.
9. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach do until. Klicken Sie auf die Aktion **Do until** in dem Konnektor **Control**.
10. [ ]  In der Konfiguration der Aktion klicken Sie in das Feld **Loop until**. In der blauen Kartusche klicken Sie auf das untere, das Formelsymbol.
11. [ ]  In dem erscheinenden Fenster gibt es oben ein Eingabefeld. Geben Sie dort utcNow() ein und klicken Sie unten auf **Add**.
12. [ ]  In dem mittleren Feld in der Leiste, dem Operator, wählen Sie **is greater than**.
13. [ ]  Klicken Sie ins letzte Feld und in der blauen Kartusche auf das Blitzsymbol. 
14. [ ]  Wählen Sie unter **Variables** den Wert DoCounter. Damit wird die Schleife so lange ausgeführt, wie die aktuelle Uhrzeit kleiner ist als der Wert, den wir in der vorherigen Aktion berechnet haben.
15. [ ]  Zeigen Sie auf die Aktion **Send an email (V2)** und ziehen Sie diese auf das + Symbol in der Do-until-Aktion.
16. [ ]  Klicken Sie oben rechts auf Save.
17. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
18. [ ]  Klicken Sie auf **Automatically** und **With a recently used trigger**. Weiter auf **Test Succeeded** und unten auf den Button **Test**.
18. [ ]  Sie können im Verlauf des Workflows sehen, dass die Aktion Do until wartet. Dies sind die 15 Sekunden. Sie erhalten in der Zeit mehrere E-Mails. 
19. [ ]  Klicken Sie auf den Browser Tab, in dem Outlook offen ist und suchen Sie die E-Mails. Diese haben noch den Betreff aus dem ersten Lab.
20. [ ]  Gehen Sie zurück in den Browser Tab von Power Automate und klicken Sie oben rechts auf **Edit**.
