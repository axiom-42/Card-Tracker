# Kartenarchiv

Eine kleine Web-App zur Verwaltung einer Pokémon-Kartensammlung. Ohne OneDrive-Einrichtung läuft sie lokal im Browser. Für Synchronisierung über mehrere Geräte kann die Sammlung nach einer Microsoft-Anmeldung in einem privaten OneDrive-App-Ordner gespeichert werden.

## OneDrive und Webhosting einrichten

OneDrive speichert hier die Kartendaten, hostet aber nicht die Website. Veröffentliche die App daher über GitHub Pages oder einen anderen HTTPS-Webhost. Die App muss über HTTPS geöffnet werden, nicht direkt als `index.html`-Datei.

1. Öffne das [Microsoft Entra Admin Center](https://entra.microsoft.com/) und erstelle unter **App registrations** eine Registrierung.
2. Wähle als unterstützte Kontotypen **Accounts in any organizational directory and personal Microsoft accounts**.
3. Füge unter **Authentication** eine Plattform vom Typ **Single-page application (SPA)** hinzu. Trage als Redirect-URI die genaue URL ein, unter der die App später läuft (einschließlich Repository-Pfad bei GitHub Pages, zum Beispiel `https://BENUTZER.github.io/REPOSITORY/`).
4. Füge unter **API permissions** die delegierte Microsoft-Graph-Berechtigung `Files.ReadWrite.AppFolder` hinzu.
5. Kopiere die **Application (client) ID** und ersetze in `index.html` den Wert `HIER_CLIENT_ID_EINTRAGEN` bei `MICROSOFT_CLIENT_ID`.
6. Veröffentliche `index.html` über GitHub Pages und öffne die veröffentlichte HTTPS-Adresse. Klicke auf **Mit OneDrive verbinden** und melde dich mit deinem persönlichen Microsoft-Konto an.

Die Client-ID ist keine geheime Zugangsinformation. **Keinen Client Secret** in diese Web-App eintragen. Die App verwendet Microsofts MSAL-Bibliothek von einem CDN und benötigt deshalb beim Laden eine Internetverbindung.

## Speicherung und Datenschutz

Nach der Anmeldung lädt die App `kartenarchiv.json` im nur für diese Anwendung vorgesehenen OneDrive-App-Ordner und speichert Änderungen dort automatisch. Die Anmeldung und Berechtigung gelten für das Microsoft-Konto des Benutzers; andere Geräte können mit demselben Konto auf die Sammlung zugreifen. Zusätzlich bleibt eine lokale Browserkopie erhalten. Wenn eine Synchronisierung fehlschlägt, zeigt die App einen Hinweis; nicht synchronisierte Änderungen werden beim nächsten Verbinden abgefragt.

GitHub Pages hostet die App-Dateien, nicht die Sammlung. Ein privates GitHub-Repository macht die veröffentlichte Website nicht automatisch privat; die Sichtbarkeit hängt vom GitHub-Tarif und den Seiteneinstellungen ab. Die OneDrive-Daten sind davon getrennt und werden erst nach Microsoft-Anmeldung abgerufen.

Für zusätzliche Sicherungen lassen sich **JSON** oder **CSV** exportieren. Browserdaten löschen entfernt nur die lokale Kopie, nicht die OneDrive-Datei. Einträge, die sich lokal und in OneDrive unterscheiden, werden beim Verbinden nicht stillschweigend zusammengeführt: Die App fragt, welche Sammlung verwendet werden soll.

## Bedienung

- Das Formular nimmt neue Karten per Klick auf **Hinzufügen** oder Enter entgegen. Der Kartenname ist Pflicht; Menge beginnt bei 1.
- Einkaufspreis wird als Preis pro Stück erfasst. Positionswert und Kennzahlen werden aus Preis und Menge berechnet.
- Spaltenüberschriften sortieren die Sammlung; Suchfeld und Zustandsauswahl filtern sie.
- **JSON** und **CSV** exportieren vollständige Datensätze. JSON-Exporte und CSV-Dateien aus der App lassen sich über **Importieren** einlesen.
- Einzelne Einträge lassen sich über **×** entfernen. Diese Aktion ist endgültig; vor größeren Änderungen empfiehlt sich ein Export.
