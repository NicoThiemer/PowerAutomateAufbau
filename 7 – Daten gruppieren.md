7 – Daten gruppieren
## Szenario
In diesem Lab werden Sie Daten aus einer Liste gruppieren und diese per E-Mail verschicken.
# Aufgabe 1 – Workflow erstellen
1. [ ]  Sie sollten jetzt drei Tabs im Browser offen haben. Ganz links **Microsoft Power Automate | Solution**, dann **Edit your Flow** und rechts davon **Outlook**. Klicken Sie in den ganz linken Tab, **Microsoft Power Automate | Solution**.
2. [ ]  Bestätigen Sie ggf. mit **Done** die Meldung, dass gerade ein Flow editiert wird. 
3. [ ]  Klicken Sie in der oberen Navigation auf **+New** > Automation > Cloud flow > Instant
4. [ ]  Unter Flow name geben Sie Daten gruppieren ein. Als Trigger wählen Sie **Manually trigger as flow**. Klicken Sie auf **Create**.
5. [ ]  Der Workflow wird im alten Designer geöffnet. Damit wir ihn im neuen Designer öffnen können, müssen wir den Workflow zuerst speichern, schließen und noch einmal öffnen. Dafür ist es notwendig, dem Workflow mindestens eine weitere Aktion hinzuzufügen.
6. [ ]  Klicken Sie auf den Button **+New step**. 
7. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach send an email. Klicken Sie auf die Aktion **Send an email (V2)** unter Actions.
8. [ ]  Geben Sie in die Aktion die folgenden Werte ein
	- **To**: Geben Sie Ihren Anmeldenamen ein
   	- **Subject**: Only placeholder
    - **Body**: Only test lab 7
9. [ ]  Klicken Sie anschließendd oben rechts auf **Save**. 
10. [ ]  Warten Sie, bis das Speichern abgeschlossen ist und klicken Sie anschließend auf den kleinen Pfeil am linken Rand links neben dem Namen des Workflows.
11. [ ]  Sie sind zurück in der Solution. Neben dem Namen des Workflows finden Sie drei Punkte. Klicken Sie in dem Flyout Menü auf **Edit**.
# Aufgabe 2 – Daten gruppieren und versenden
1. [ ]  Klicken Sie auf das + Symbol unterhalb des Triggers und oberhalb der Aktion **Send an email (V2)**.
2. [ ]  Im Eingabefeld **Search connectors and actions** suchen Sie nach get items. Klicken Sie auf die Aktion **Get items** im Konnektor **SharePoint**.
3. [ ]  Wählen Sie im Dropdown **Site Address** die Website **Kommunikationswebsite - https://masterclasscourses.sharepoint.com**. 
    3.1 Sollte sich die Website nicht in der Auswahl befinden, klicken Sie im Dropdown auf **Enter custom value** und geben Sie den Wert https://masterclasscourses.sharepoint.com ein.
4. [ ]  Wählen Sie im Dropdown **List Name** die Liste **Problemverfolgung** aus. 
5. [ ]  Klicken Sie auf den Namen der Aktion **Get items**, löschen den Inhalt und schreiben stattdessen Daten aus Liste Problemverfolgung.
6. [ ]  Klicken Sie auf das + Symbol unterhalb der Aktion **Daten aus Liste Problemverfolgung**.
7. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Select. Klicken Sie auf die Aktion **Select** im Konnektor *Data Operations*. Diese Aktion dient dazu, ein Array aus den Daten der Tabelle zu erzeugen, mit dem wir weiterarbeiten können.
8. [ ]  Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
9. [ ]  Klicken Sie auf den Wert **body/value** aus der Aktion **Daten aus Liste Problemverfolgung**.
10. [ ]  In der Gruppe **Map** klicken Sie auf das kleine Symbol mit dem T hinter dem Feld mit der Beschriftung **Enter value**. 
11. [ ]  Klicken Sie in das Textfeld und dort auf den Blitz in der blauen Kartusche rechts.
12. [ ]  Geben Sie in das Suchfeld in dem Panel den Wert Zugewiesen an Email ein. Klicken Sie auf den Wert in der Liste.
13. [ ]  Sollte die Aktion automatisch in eine **For Each** Schleife gesetzt werden, ziehen Sie die Select Aktion aus der For Each Schleife heraus und platzieren die Aktion über der For Each Schleife. Klicken Sie anschließendd auf die For Each Schleife und im Konfigurationspanel auf die drei Punkte oben rechts und wählen dort **Delete**. 
14. [ ]  Klicken Sie anschließend auf die Aktion **Select**, dort auf den Namen der Aktion **Select**, löschen den Inhalt und schreiben stattdessen Array aus Daten der Liste Problemverfolgung.
15. [ ]  Klicken Sie auf das + Symbol unterhalb der Aktion **Array aus Daten der Liste Problemverfolgung**. 
16. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Compose. Klicken Sie auf die Aktion **Compose** im Konnektor *Data Operations*.
17. [ ]  Klicken Sie in das Feld **Input** und dort auf das **Formelsymbol** in der blauen Kartusche rechts.
18. [ ]  Der Cursor wird in einem Eingabefeld platziert. Fügen Sie dort ein union(body('Array_aus_Daten_der_Liste_Problemverfolgung'),body('Array_aus_Daten_der_Liste_Problemverfolgung')) und klicken Sie auf **Add**. 
Damit wird das eben erzeugte Array mit sich selbst verglichen und doppelte Werte darin entfernt.
19. [ ]  Klicken Sie anschließend auf die Aktion **Compose**, dort auf den Namen der Aktion **Compose**, löschen den Inhalt und schreiben stattdessen Array mit sich selbst vergleichen.
21. [ ]  Klicken Sie auf das + Symbol unterhalb der Aktion **Array mit sich selbst vergleichen**.
22. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Compose. Klicken Sie auf die Aktion **Compose** im Konnektor *Data Operations*.
23. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach filter array. Klicken Sie auf die Aktion **filter array** im Konnektor *Data Operations*.
24. [ ]  Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
25. [ ]  Wählen Sie **body/value** aus der Aktion **Daten aus Liste Problemverfolgung**. 
26. [ ]  Im Feld **Filter Query** klicken Sie in das linke Feld, **Choose a value** und dort auf den Blitz in der blauen Kartusche rechts
27. [ ]  Geben Sie in das Suchfeld in dem Panel den Wert Zugewiesen an Email ein. Klicken Sie auf den Wert in der Liste.
28. [ ]  Den Operator lassen Sie unverändert und klicken Sie in das rechte Feld **Choose a value** und dort auf den Blitz in der blauen Kartusche rechts.
29. [ ]  Gehen Sie in der Auswahlliste ganz nach unten und klicken Sie auf **Current item** in der Aktion **For each**. Die Aktion wird in eine For Each Schleife gesetzt, was hier in Ordnung ist.
    29.1 Allerdings müssen Sie noch ändern, welches Array die For Each Schleife durchläuft. Klicken Sie deshalb auf die For Each Schleife, löschen den Inhalt, welcher in **Select an output from previous steps** steht und klicken auf den Blitz in der blauen Kartusche rechts. Wählen Sie dort den Wert **Output** von der Aktion **Array mit sich selbst vergleichen**.  
30. [ ]  Klicken Sie anschließend auf die Aktion **Filter array**, dort auf den Namen der Aktion **Filter array**, löschen den Inhalt und schreiben stattdessen Array filtern.
31. [ ]  Klicken Sie auf das + Symbol unterhalb der Aktion **Array filtern innerhalb der For Each Schleife**.
32. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Select. Klicken Sie auf die Aktion **Select** im Konnektor *Data Operations*. Diese Aktion dient jetzt dazu, eine Tabelle für die Ausgabe zu erzeugen.
33. [ ]   Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
34. [ ]  Klicken Sie auf den Wert **Body** aus der Aktion **Filter array**.
35. [ ]  In der Gruppe **Map** klicken Sie in das Feld **Enter key** und schreiben dort Titel. 
36. [ ]  Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf das Formelsymbol in der blauen Kartusche rechts. 
37. [ ]  Der Cursor wird in einem Eingabefeld platziert. Fügen Sie dort ein item()?['Title'] und klicken Sie auf **Add**.
38. [ ]  Fügen Sie in der zweiten Zeile bei Enter key den Wert Status ein.
39. [ ]  Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf das Formelsymbol in der blauen Kartusche rechts.
40. [ ]  Der Cursor wird in einem Eingabefeld platziert. Fügen Sie dort ein item()?['Status/Value'] und klicken Sie auf **Add**. 
Diese Werte sind die Spalten aus dem Array **Array filtern**. Wenn Sie wissen möchten, wie die Werte richtig angesprochen werden, könnten Sie dem Copiloten den folgenden Prompt übergeben: „Ich möchte aus dem Array von Array filtern die Spalten Title und Status value abrufen“. Copilot generiert dann die richtigen Werte.
41. [ ]  Klicken Sie auf den Namen der Aktion **Select**, löschen den Inhalt und schreiben stattdessen Tabelle erstellen.
42. [ ]  Klicken Sie auf das + Symbol unterhalb der Aktion **Tabelle erstellen innerhalb der For Each Schleife**.
43. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Create HTML table. Klicken Sie auf die Aktion **Create HTML table** im Konnektor *Data Operations*. Dazu müssen Sie nach unten scrollen.
44. [ ]   Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
45. [ ]  Klicken Sie auf **Output** der Aktion **Tabelle erstellen**.
46. [ ]  Unterhalb der For Each Schleife gibt es noch die Aktion **Send an email (V2)**. Zeigen Sie auf die Aktion und ziehen Sie diese an die letzte Stelle innerhalb der For-Each-Schleife. 
47. [ ]  Ändern Sie den Betreff in Gruppierte Daten. 
48. [ ]  Löschen Sie den Inhalt aus dem Body der E-Mail. Klicken Sie auf den Blitz in der blauen Kartusche rechts. Fügen Sie den Output der Aktion **Create HTML table** ein.
49. [ ]  Klicken Sie oben rechts auf Save.
50. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**.  Ignorieren Sie die Warnung.
51. [ ]  Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Continue** und weiter **Run flow** und **Done**.
52. [ ]  Klicken Sie auf den Browser Tab, in dem Outlook offen ist und suchen Sie die E-Mails. In unserem Fall werden so viele E-Mails erzeugt, wie es eindeutige Zuweisungen eines Tickets an eine Person gibt. Für jede Person wird eine E-Mail erzeugt.

