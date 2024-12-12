## Testkonzept TripList

### Testarten

- **Unit-Tests**:
  - Testen einzelner Komponenten wie `TripList` und `Trip`.
  - Überprüfung der korrekten Filterlogik.

- **Integrationstests**:
  - Testen der Interaktion zwischen `TripList` und `Trip`.
  - Sicherstellen, dass Props korrekt weitergegeben werden.

- **E2E-Tests**:
  - Simulieren eines vollständigen Benutzerworkflows (z. B. Filtern nach Monat und Hinzufügen zur Wunschliste).

## Testfälle

### Vorbedingungen
- Die Komponente `TripList` erhält eine gültige `addToWishlist`-Funktion als Prop.
- Eine Liste von Testdaten (`testTrips`) ist verfügbar.

### Eingaben
- Auswahl eines Monats im Dropdown-Menü.
- Klick auf den "Add to Wishlist"-Button.

### Erwartete Ergebnisse
- Gefilterte Trips werden korrekt angezeigt.
- Trips können zur Wunschliste hinzugefügt werden.

### Nachbedingungen
- Der Zustand des Monatsfilters wird aktualisiert.
- Die Wunschliste enthält den hinzugefügten Trip.

## Testkonzept Wishlist

### Testarten

- **Unit-/Mockup-Tests**:
  - Testen einzelner Komponenten wie `Wishlist` und `WishlistItem`.
  - Überprüfung der korrekten Darstellung und Funktionalität (z. B. Anzeige der Wunschliste, Löschen eines Items).

- **Integrationstests**:
  - Testen der Interaktion zwischen `Wishlist` und `WishlistItem`.
  - Sicherstellen, dass Props korrekt weitergegeben werden und die Interaktionen zwischen den Komponenten funktionieren.

- **E2E-Tests**:
  - Simulieren eines vollständigen Benutzerworkflows (z. B. Hinzufügen von Items zur Wunschliste, Löschen von Items und Leeren der Wunschliste).

## Testfälle

### Vorbedingungen

- Die Komponente `Wishlist` erhält eine gültige `wishlist`-Prop als Array.
- Funktionen `removeFromWishlist` und `clearWishlist` werden als Props übergeben.

### Eingaben

- Klicken auf den "delete Item"-Button.
- Klicken auf den "empty wishlist"-Button.

### Erwartete Ergebnisse

- Das ausgewählte Item wird aus der Wunschliste entfernt.
- Die gesamte Wunschliste wird geleert.

### Nachbedingungen

- Der Zustand der Wunschliste wird entsprechend aktualisiert.
- Die leere Nachricht wird angezeigt, wenn keine Items mehr vorhanden sind.

