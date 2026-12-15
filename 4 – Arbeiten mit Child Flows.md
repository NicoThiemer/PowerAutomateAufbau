4 – Arbeiten mit Child Flows
## Szenario
In diesem Lab versenden wir eine E-Mail über einen Child Flow.
## Ziele
-	Einen Child Flow anlegen und einbinden

### Aufgabe 1 – Einen Child Flow anlegen
1. [ ]  Sie sollten jetzt drei Tabs im Browser offen haben. Ganz links **Microsoft Power Automate | Solution**, dann **Edit your Flow** und rechts davon **Outlook**. Klicken Sie in den ganz linken Tab, **Microsoft Power Automate | Solution**.
2. [ ]  Bestätigen Sie ggf. mit **Done** die Meldung, dass gerade ein Flow editiert wird. 
3. [ ]  Klicken Sie in der oberen Navigation auf **+New** > Automation > Cloud flow > Instant
4. [ ]  Unter Flow name geben Sie Child Flow ein. Als Trigger wählen Sie **Manually trigger as flow**. Klicken Sie auf **Create**.
5. [ ]  Der Workflow wird im alten Designer geöffnet. Damit wir ihn im neuen Designer öffnen können, müssen wir den Workflow zuerst speichern, schließen und noch einmal öffnen. Dafür ist es notwendig, dem Workflow mindestens eine weitere Aktion hinzuzufügen.
6. [ ]  Klicken Sie auf den Button **+New step**. 
7. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach send an email. Klicken Sie auf die Aktion **Send an email (V2)** unter Actions.
8. Geben Sie in die Aktion die folgenden Werte ein
	- **To**: Geben Sie Ihren Anmeldenamen ein
    - **Subject**: Mail from Child flow
    - **Body**: Only test lab 4
9. [ ]  Klicken Sie anschließend oben rechts auf **Save**. 
10. [ ]  Warten Sie, bis das Speichern abgeschlossen ist und klicken Sie anschließend auf den kleinen Pfeil am linken Rand links neben dem Namen des Workflows.
11. [ ]  Sie sind zurück in der Solution. Neben dem Namen des Workflows finden Sie drei Punkte. Klicken Sie in dem Flyout Menü auf **Edit**.

12. [ ]  Klicken Sie auf das + Symbol unterhalb der Aktion **Send an email (V2)**.
13. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Respond to a Power App or flow. Klicken Sie auf die Aktion **Respond to a Power App or flow** im Konnektor Power Apps. Dazu müssen Sie im Panel wahrscheinlich nach unten scrollen. 
Jeder Child Flow braucht diese Aktion, um zum aufrufenden Flow zurückzukehren.
14. [ ]  Klicken Sie oben rechts auf **Save**.
15. [ ]  Der Child Flow ist damit vollständig. Als nächstes müssen wir den Parent Flow konfigurieren.
# Aufgabe 2 – Einen Child Flow aufrufen
1. [ ]  Rechts neben dem aktuellen Tab ist noch ein Browser Tab **Edit your Flow | Power Automate** offen. Klicken Sie in diesen Browser Tab.
2. [ ]  Klicken Sie auf die Aktion **Controllmail** und in dem Panel der Konfiguration oben rechts auf die drei Punkte. Diese sind rechts in der gleichen Zeile, in der auch der Name steht. Klicken Sie dort auf **Delete** und bestätigen Sie die Meldung.
3. [ ]  Wiederholen Sie das gleiche mit den Aktionen **Send an email (V2)** und **Initialize variable**. 
4. [ ]  Sie haben jetzt nur noch eine Aktion, den Trigger. Klicken Sie auf das + Symbol unterhalb des Triggers. 
5. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach Run a child flow. Klicken Sie auf die Aktion **Run a child flow** im Konnektor Flows. Dazu müssen Sie im Panel wahrscheinlich nach unten scrollen. 
6. [ ]  Klicken Sie im Panel auf das Dropdown und wählen Sie den Flow **Child Flow**.
7. [ ]  Klicken Sie oben rechts auf Save.
8. Sie erhalten jetzt eine Fehlermeldung, dass im Child Flow eine **'run-only user'-Verbindung** besteht. Das bedeutet, dass die Verbindung zu Outlook im Child Flow immer noch pro User eingestellt ist und nicht auf den Autor des Flows.
9. [ ]  Klicken Sie in den Browser Tab links neben dem aktuellen Tab, um den Child Flow noch einmal zu bearbeiten.
10. [ ]  Klicken Sie auf den **kleinen Pfeil** links neben dem Namen des Flows. Sie kommen zur Verwaltungsseite des Flows.
11. [ ]  Suchen Sie rechts unten die vorletzte Kachel **Run-only user** und klicken Sie dort ganz rechts auf **Edit**.
12. [ ]  In der Verbindung **Office 365 Outlook** wählen Sie aus dem Dropdown den Wert **Use this connection** und bestätigen Sie die folgende Abfrage mit **OK**. 
13. [ ]  Scrollen Sie in dem Panel ggf. nach unten und klicken Sie **Save**.
14. [ ]  Wechseln Sie nach dem Speichern wieder links in den nächsten Tab. Speichern Sie den Parent Flow erneut. Dies sollte jetzt keine Fehler mehr bringen.
15. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
16. [ ]  Klicken Sie auf **Automatically** und **With a recently used trigger**. Weiter auf **Test Succeeded** und unten auf den Button **Test**.
16. [ ]  Im Verlauf können Sie sehen, dass der Workflow erfolgreich abgeschlossen wurde. Hätte der Child Flow einen Fehler gehabt, wäre dieser an den Parent Flow weitergereicht worden.
17. [ ]  Klicken Sie oben rechts auf **Edit**.
