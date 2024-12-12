# CI

Dieser Workflow wird ausgelöst, wenn Änderungen in den main-Branch gepusht werden.

## Jobs

1. **Build**

   Der erste Job kümmert sich um den Bau und das Pushen eines Docker-Images.

   - **runs-on**: ubuntu-latest  
     Der Job läuft auf einem Ubuntu-Linux-Betriebssystem.

   **Schritte im Build-Job**

   - **Checkout des Repositorys**
     ```yaml
     - uses: actions/checkout@v3
     ```
     Dieser Schritt checkt den Quellcode des Repositories in die GitHub Actions-Laufzeitumgebung aus, um ihn für die nächsten Schritte verfügbar zu machen.

   - **Docker-Image bauen**
     ```yaml
     - name: Build the Docker image
       run: docker build -t yannickzh/biztrips-m450-m324 .
     ```
     Hier wird ein Docker-Image mit dem Tag `yannickzh/biztrips-m450-m324` aus dem aktuellen Verzeichnis (.) gebaut.

   - **Login bei Docker Hub**
     ```yaml
     - name: Log in to Docker Hub
       run: echo "${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}" | docker login -u yannickzh --password-stdin
     ```
     Der Workflow loggt sich mit den Zugangsdaten (gespeichert als GitHub Secrets) in Docker Hub ein, um das Image hochladen zu können.

   - **Docker-Image pushen**
     ```yaml
     - name: Push the Docker image
       run: docker push yannickzh/biztrips-m450-m324
     ```
     Das zuvor gebaute Docker-Image wird in das Docker Hub Repository `yannickzh/biztrips-m450-m324` hochgeladen.

2. **Deploy**

   Der zweite Job führt die Bereitstellung (Deployment) durch. Er benötigt den erfolgreichen Abschluss des Build-Jobs (`needs: build`).

   - **runs-on**: ubuntu-latest  
     Auch dieser Job läuft auf einem Ubuntu-Linux-Betriebssystem.

   **Schritte im Deploy-Job**

   - **Checkout des Repositorys**
     ```yaml
     - name: Checkout repository
       uses: actions/checkout@v4
     ```
     Ähnlich wie im Build-Job wird hier das Repository ausgecheckt, um es für die weiteren Schritte verfügbar zu machen.

   - **Setup von Docker Buildx**
     ```yaml
     - name: Set up Docker
       uses: docker/setup-buildx-action@v3
     ```
     Dieser Schritt richtet Docker Buildx ein, ein erweitertes Tool für das Bauen von Multi-Plattform-Docker-Images.

   - **Docker-Image ziehen**
     ```yaml
     - name: Pull the Docker image
       run: docker pull yannickzh/biztrips-m450-m324:latest
     ```
     Das zuvor gepushte Docker-Image wird aus Docker Hub heruntergeladen.

   - **Extrahieren der App-Dateien aus dem Container**
     ```yaml
     - name: Extract app files from the container
       run: |
         container_id=$(docker create yannickzh/biztrips-m450-m324:latest)
         mkdir -p ./app/build
         docker cp $container_id:/app/build ./app/
         docker rm $container_id
     ```
     Ein temporärer Container wird aus dem heruntergeladenen Image erstellt. Die App-Dateien (vermutlich der Build der Anwendung) werden aus dem Container-Verzeichnis `/app/build` extrahiert und lokal gespeichert. Der temporäre Container wird anschließend gelöscht.

   - **Netlify CLI installieren**
     ```yaml
     - name: Install Netlify CLI
       run: npm install -g netlify-cli
     ```
     Die Netlify Command Line Interface (CLI) wird global installiert, um die Anwendung auf Netlify bereitzustellen.

   - **Deployment auf Netlify durchführen**
     ```yaml
     - name: Deploy to Netlify
       env:
         NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
         NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
       run: |
         netlify deploy --dir=./app/build --prod
     ```
     Die App-Dateien werden mit der Netlify CLI aus dem Verzeichnis `./app/build` bereitgestellt. Die Bereitstellung erfolgt im Produktionsmodus (`--prod`) mithilfe von Umgebungsvariablen (`NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`), die als Secrets definiert sind.

   - **Deployment überprüfen**
     ```yaml
     - name: Verify Deployment
       run: |
         echo "Deployment to Netlify complete. You can check the site at your Netlify URL."
     ```
     Eine einfache Bestätigungsmeldung gibt an, dass die Bereitstellung abgeschlossen ist und die Website auf der entsprechenden Netlify-URL überprüft werden kann.

# Testkonzepte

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

