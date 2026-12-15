6 – Arbeiten mit JSON
## Szenario
In diesem Lab wird aus einem JSON-Dokument der Inhalt extrahiert. 

## Ziele
-	Sie lernen, wie Sie mit JSON-Dokumenten arbeiten können.

### Aufgabe 1 – Aus einem JSON-Dokument Inhalte extrahieren
1. [ ]  Sie sollten in dem Tab stehen, in dem der Flow **Flow Training Power Automate Aufbau** editiert wird. Klicken Sie unter der Aktion **Send an HTTP request to SharePoint** auf das + Symbol.
2. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Parse JSON. Klicken Sie auf die Aktion **Parse JSON** im Konnektor **Data Operation**. 
3. [ ]  Die Aktion verlangt zwei Einstellungen: ein JSON-Dokument und ein Schema. Klicken Sie in das Feld Content und in der blauen Kartusche auf den Blitz. Fügen Sie die Eigenschaft **Body** aus der Aktion **Send an HTTP request to SharePoint** ein. 
4. [ ]  Das Schema können wir aus der E-Mail extrahieren, welche wir im vorherigen Lab gesendet haben. Klicken Sie dazu auf den ganz rechten Browser Tab, in dem Outlook geöffnet ist.
5. [ ]  Klicken Sie auf die E-Mail mit dem Betreff **Test Lab 5**. 
6. [ ]  Kopieren Sie den Inhalt der E-Mail. Dieser sollte ähnlich sein wie **{"d":{"ItemCount":1}}**. Die Zahl kann abweichen.
7. [ ]  Klicken Sie wieder auf den Browser Tab links neben dem aktuellen Outlook-Tab. Sie kommen zum Flow zurück.
8. [ ]  Klicken Sie im Panel der Aktion **Parse JSON** auf den Link **Use sample payload to generate schema**.
9. [ ]  Fügen Sie in Zeile 1 den kopierten Inhalt ein und klicken Sie unten links **Done**. Das Schema wird automatisch erzeugt.
10. [ ]  Klicken Sie auf die Aktion **Send an email (V2)**. 
11. [ ]  Ändern Sie das Subject auf **Test Lab 6**.
12. [ ]  Löschen Sie den Inhalt im Body. Schreiben Sie zuerst Die Liste hat.
13. [ ]  Klicken Sie in der blauen Kartusche auf den Blitz und fügen Sie aus der Aktion **Parse JSON** das Element **Body ItemCount** ein.
14. [ ]  Schreiben Sie dahinter Zeilen..
15. [ ]  Fügen Sie vor und hinter dem Token **Body ItemCount** je ein Leerzeichen ein.
16. [ ]  Klicken Sie oben rechts auf Save.
17. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
18. [ ]  Klicken Sie auf **Automatically** und **With a recently used trigger**. Weiter auf **Test Succeeded** und unten auf den Button **Test**.
19. [ ]  Klicken Sie auf den ganz rechten Browser Tab, in dem Outlook geöffnet ist.
20. [ ]  Öffnen Sie die E-Mail mit dem Betreff **Test Lab 6**. Im Body sollte jetzt die Anzahl der Zeilen aus der Liste in natürlicher Sprache stehen.

