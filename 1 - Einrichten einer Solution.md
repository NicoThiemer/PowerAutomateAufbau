1 – Einrichten einer Lösung (Solution)
## Szenario
In diesem Lab wird eine Lösung (Solution) erstellt, in welcher die Workflows verwaltet werden. Im Workflow wird eine Variable erstellt und eine E-Mail verschickt.
## Ziele
-	Eine Lösung (Solution) erstellen 
- In der Lösung (Solution) einen Workflow erstellen.

### Aufgabe 1 –  Einrichten und einer Solution einen Workflow hinzufügen
1. [ ]  In der linken Navigation im Tab **Home** aktivieren Sie **Enhanced Mode**. Sie finden diesen Eintrag **über Notes**, wenn Sie im Tab **Home** ganz nach unten scrollen. Wenn Sie oben links eine Abfrage erhalten, ob Sie zulassen möchten, dass die Zwischenablage geteilt wird, bestätigen Sie dies.
2. [ ]  Melden Sie sich auf dem virtuellen Rechner an. Klicken Sie dazu auf das Kopier-Symbol neben dem Passwort (Pa55w.rd), direkt unter Username.
3. [ ]  Klicken Sie auf den **Guide**-Tab und wählen Sie das Kästchen **Screenshots anzeigen** aus. Sie finden dieses Kästchen unter dem weißen Dropdown oben rechts. Das zugehörige Symbol zeigt mehrere Bilder.
4. [ ]  Öffnen Sie in der virtuellen Maschine den Edge Browser auf dem Desktop und navigieren Sie zu https://make.powerautomate.com.
5. [ ]  Es erscheint sofort ein Anmeldefenster.
6. [ ]  Die Login-Daten haben Sie von Ihrem Trainer erhalten. Benutzen Sie entsprechend den Benutzernamen und das Passwort. Sie können beides von Ihrem Rechner per Copy & Paste in die virtuelle Maschine einfügen.
7. [ ]  Oben rechts in der Ecke, links neben der Glocke finden Sie Environment bzw. Umgebung und darunter Masterclass Courses (Default). Klicken Sie darauf und wählen Sie die andere Umgebung aus. Es sollte nur zwei geben. Sollte es mehr geben, hat Ihnen der Trainer den richtigen Namen mitgeteilt.
8. [ ]  Am unteren Rand ist ein Balken, welcher die Cookies verwaltet. Klicken Sie auf **Reject**.
9. [ ]  In der linken Navigation klicken Sie auf **Solution**.
10. [ ]  Klicken Sie auf **+ New Solution** in der oberen Menüleiste
11. [ ]  Tragen Sie in dem erscheinenden Dialog Power Automate Aufbau bei Display Name ein.
12. [ ]  Bei **Select a Publisher** wählen Sie über das Dropdown **CDS Default Publisher** aus und klicken Sie auf **Create**.
13. [ ]  Klicken Sie in der oberen Navigation auf **+New** > Automation > Cloud flow > Instant
14. [ ]  Unter Flow name geben Sie Flow Training Power Automate Aufbau ein. Als Trigger wählen Sie **Manually trigger as flow**. Klicken Sie auf **Create**.
15. [ ]  Der Workflow wird im alten Designer geöffnet. Damit wir ihn im neuen Designer öffnen können, müssen wir den Workflow zuerst speichern, schließen und noch einmal öffnen. Dafür ist es notwendig, dem Workflow mindestens eine weitere Aktion hinzuzufügen.
### Aufgabe 2 – Dem Workflow eine Variable zuordnen und eine E-Mail versenden
1. [ ]  Klicken Sie auf den Button **+New step**. 
2. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach variable.
3. [ ]  Klicken Sie auf das lila Symbol mit dem {X} und der Bezeichnung **Variable**.
4. [ ]  Klicken Sie auf **Initialize variable**.
5. [ ]  Geben Sie die folgenden Daten ein:
	- **Name**: Email address
	- **Type**: String
    - **Value**: Ihr Anmeldename, den Sie vom Trainer erhalten haben
6. [ ]  Klicken Sie anschließend oben rechts auf **Save**. 
7. [ ]  Warten Sie, bis das Speichern abgeschlossen ist und klicken Sie anschließend auf den kleinen Pfeil am linken Rand links neben dem Namen des Workflows.
8. [ ]  Sie sind zurück in der Solution. Neben dem Namen des Workflows finden Sie drei Punkte. Klicken Sie in dem Flyout Menü auf **Edit**.
9. [ ]  Klicken Sie unterhalb der Aktion **Initialize variable** auf das + Symbol.
10. [ ]  Im Eingabefeld *Search connectors and actions* suchen Sie nach send an email. Klicken Sie auf die Aktion **Send an email (V2)** im Konnektor **Office 365 Outlook**.
11. [ ]  Sie müssen zuerst eine Verbindung zu Outlook herstellen. Klicken Sie auf **Sign in**. Sollte der Browser das Login blockieren, weil ein Pop-up-Fenster gesperrt ist, klicken Sie rechts oben neben der Adressleiste des Browsers auf das kleine, durchgestrichene Rechteck. Es befindet sich in der Adressleiste neben dem Stern. Klicken Sie auf **Always allow…** und dann **Done**. Klicken Sie noch einmal auf **Sign in** und folgen Sie dem Dialog.
12. [ ]  Unter **To** klicken Sie auf das Zahnrad und wählen **Use dynamic content**. 
13. [ ]  Klicken Sie in das Eingabefeld in **To** und dann in der blauen Kartusche auf das Blitzsymbol. 
14. [ ]  Klicken Sie im erscheinenden Panel unter **Variables** auf **Email address**.
15. [ ]  Geben Sie in die Aktion die folgenden Werte ein
	- **Subject**: Test Lab 1
	- **Body**: Only test lab 1
16. [ ]  Klicken Sie oben rechts auf **Save**.
17. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
18. [ ]  Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Continue** und weiter **Run flow** und **Done**.
19. [ ]  Klicken Sie ganz oben links auf den **App launcher**. Es ist dies das weiße Quadrat aus kleinen Quadraten. Klicken Sie auf **Outlook**.
20. [ ]  Wechseln Sie zu dem sich öffnenden Browser Tab. Dort sollte sich Outlook finden und darin die E-Mail aus dem Flow.
21. [ ]  Wechseln Sie wieder in den Browser-Tab des Flows zurück und klicken Sie oben rechts auf **Edit**.
