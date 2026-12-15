5 – Arbeiten mit der SharePoint REST API

## Szenario
Der SharePoint-Konnektor bietet viele Aktionen, aber keine Aktion zum Lesen der Anzahl der Einträge in einer Liste. Dies ist aber per HTTP-REST-Abfrage möglich.

## Ziele
-	Die Aktion SharePoint HTTP REST Abfrage konfigurieren.


### Aufgabe 1 – Die Aktion SharePoint HTTP REST Abfrage konfigurieren.
1. [ ]  Sie sollten sich im Flow im Edit-Modus befinden, der in der vorherigen Übung der Parent Flow war. Sollte dies nicht der Fall sein, wechseln Sie in den entsprechenden Tab. Der Name des Flows ist **Flow Training Power Automate Aufbau**.
2. Klicken Sie auf die Aktion **Run a Child Flow** und in dem Panel der Konfiguration oben rechts auf die drei Punkte. Diese sind rechts in der gleichen Zeile, in der auch der Name steht. Klicken Sie dort auf **Delete** und bestätigen Sie die Meldung.
3. [ ]  Klicken Sie auf das + Symbol unterhalb des Triggers. 
4. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Send an HTTP request to SharePoint. Klicken Sie auf die Aktion **Send an HTTP request to SharePoint** im Konnektor SharePoint.
5. [ ]  Klicken Sie in Site Address auf das Dropdown und wählen Sie **Enter custom value**. Geben Sie in das Feld die URL https://masterclasscourses.sharepoint.com ein.
6. [ ]  Um herauszufinden, welche URI und welche Methode Sie verwenden müssen, geben Sie im **Copilot Panel** ein:Wie muss ich die Aktion Send an HTTP request to SharePoint konfigurieren, wenn ich per REST abfragen möchte, wie viele Zeilen eine Liste hat.
Sollte sich das Copilot Panel nicht am rechten Rand befinden, klicken Sie oben rechts neben **Test** auf **Copilot**.
7. [ ]  Die Methode ist also GET und die URI /_api/web/lists/GetByTitle('**DeinListenname**')/ItemCount. Die Liste, die wir abfragen möchten, hat den Namen **Problemverfolgung**. Tragen Sie also in die URI in der Aktion den folgenden Wert ein:/_api/web/lists/GetByTitle('Problemverfolgung')/ItemCount.
8. [ ]  Klicken Sie auf das + Symbol unter der Aktion Send an HTTP request to SharePoint.
9. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach send an email. Klicken Sie auf die Aktion **Send an email (V2)** im Konnektor **Office 365 Outlook**.
10. [ ]  Unter **To** tippen Sie Ihren Anmeldenamen ein und wählen Sie diesen aus. 
11. [ ]  Geben Sie in die Aktion bei **Subject**:Test Lab 5 ein.
12. In Body klicken Sie auf den Blitz in der blauen Kartusche und wählen unter der Aktion **Send an HTTP request to SharePoint** den Wert **Body**.
13. [ ]  Klicken Sie oben rechts auf **Save**.
14. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
15. [ ]  Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Continue** und weiter **Run flow** und **Done**.
16. [ ]  Im Verlauf können Sie sehen, dass die E-Mail geschickt wurde. Klicken Sie auf Edit.
17. [ ]  Klicken Sie in den rechten Browser Tab, in dem Outlook geöffnet ist. 
18. [ ]  Öffnen Sie die E-Mail mit dem Betreff **Test Lab 5**. 
19. [ ]  Das Ergebnis steht als JSON in der E-Mail. Da dies nicht einfach zu lesen/verstehen ist, muss dieser Wert noch ordentlich formatiert werden.
20. [ ]  Wechseln Sie wieder in den Browser Tab links daneben. In diesem Browser Tab bearbeiten wir unseren Flow.
