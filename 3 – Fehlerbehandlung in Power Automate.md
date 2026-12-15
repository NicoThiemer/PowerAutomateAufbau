3 – Fehlerbehandlung in Power Automate
::: secondary
## Szenario
In der Aktion Send an Email wird eine falsche E-Mail-Adresse angegeben. Dieser Fehler wird dabei abgefangen.
:::

::: secondary
## Ziele
-	Eine Fehlerbehandlung einbauen.
:::

---

### Aufgabe 1 – Auf Fehler im Flow reagieren
1. [ ]  Sie sollten noch im Edit-Modus des Workflows sein. Öffnen Sie die Aktion **Do until**, indem Sie auf den kleinen Pfeil in der Aktion klicken.
2. [ ]  Zeigen Sie auf die Aktion **Send an email (V2)** und ziehen Sie diese auf das + Symbol **über** der Aktion **Do until**.
3. [ ]  Klicken Sie auf die Aktion **Do until** und in dem Panel der Konfiguration oben rechts auf die drei Punkte. Diese sind rechts in der gleichen Zeile, in der auch der Name steht. Klicken Sie dort auf **Delete** und bestätigen Sie die Meldung.
4. [ ]  Wiederholen Sie das gleiche mit der Aktion **Initialize variable DoCounter**.
5. [ ]  Klicken Sie in die Aktion **Initialize variable**. Löschen Sie den Inhalt aus dem **Value** und schreiben Sie in das Feld no#mail.com. Dies provoziert eine falsch formatierte E-Mail und damit einen Fehler. 
6. [ ]  Klicken Sie oben rechts auf Save.
7. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
8. [ ]  Klicken Sie auf **Automatically** und **With a recently used trigger**. Weiter auf **Test Succeeded** und unten auf den Button **Test**.
9. [ ]  Sie können im Verlauf des Workflows sehen, dass die Aktion **Send an email (V2)** fehlerhaft ist, da die E-Mail-Adresse falsch war.
10. [ ]  Klicken Sie oben rechts auf **Edit**.

11. [ ]  Zeigen Sie auf die Aktion **Send an email (V2)** und klicken Sie mit der rechten Maustaste. Wählen Sie **Copy Action**
12. [ ]  Zeigen Sie auf das letzte + Symbol und klicken Sie mit der rechten Maustaste. Wenn eine Browsermeldung kommt, dass die Zwischenablage ausgetauscht werden soll, erlauben Sie dies. Klicken Sie auf **Paste an action**.
13. [ ]  Klicken Sie in der Konfiguration der neuen Aktion **Send an email (V2) 1** auf deren Namen. Löschen Sie den Inhalt und vergeben Sie den Namen Controllmail.
14. [ ]  Entfernen Sie aus dem **To** Feld die Variable und schreiben Sie stattdessen Ihren Anmeldenamen in das Feld. 
15. [ ]  Ändern Sie das **Subject** auf Check After an Error und den **Body** auf Only test lab 3. 
16. [ ]  Klicken Sie in der Konfiguration der Aktion auf den Tab **Settings**. Scrollen Sie zu dem Abschnitt **Run after**. 
17. [ ]  Erweitern Sie die Aktion **Send an email (V2)**. Setzen Sie einen Haken vor **Has failed**.
18. [ ]  Klicken Sie oben rechts auf Save.
19. [ ]  Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
20. [ ]  Klicken Sie auf **Automatically** und **With a recently used trigger**. Weiter auf **Test Succeeded** und unten auf den Button **Test**.
21. [ ]  Sie können jetzt im Verlauf sehen, dass die fehlerhafte Aktion übersprungen und die Kontrollmail gesendet wird.
22. [ ]  Klicken Sie oben rechts auf **Edit**.
