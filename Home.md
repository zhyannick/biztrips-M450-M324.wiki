# **Projekt: biztrips 'up in the sky' - Testing & Pipelines**

# **Ausgangslage**
Die Business-Trip-App dient als Abschlussprojekt für die Module 450 (Testing) und 324 (DevOps). Ziel ist es, die Applikation zu testen und eine automatisierte CI/CD-Pipeline zu erstellen. Die App basiert auf einem React-Frontend und einem JSON-Server als Backend.

### **Projektanforderungen**
- **Frontend**: ReactJS
- **Backend**: JSON-Server (Port 3001)
- **Funktionalitäten**:
  - Anzeige von Business Trips, Mitarbeitern und Flügen
  - Speicherung und Abruf der Daten über eine REST-API
- **Deployment**: Automatisierung mit GitHub Actions und Veröffentlichung auf Netlify

---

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

# Erklärung des Test-Workflows (`test.yml`)

Dieser Workflow definiert eine Testpipeline, die automatisch Tests ausführt, wenn Änderungen in den `main`-Branch gepusht werden.

## Jobs

1. **Test**

   Der Test-Job überprüft den Quellcode auf Funktionalität, indem er Abhängigkeiten installiert, die Anwendung startet und Tests ausführt.

   - **runs-on**: ubuntu-latest  
     Der Job läuft auf einem Ubuntu-Linux-Betriebssystem.

   **Schritte im Test-Job**

   - **Checkout des Repositorys**  
     ```yaml
     - uses: actions/checkout@v4
     ```
     Dieser Schritt checkt den Quellcode des Repositories in die GitHub Actions-Laufzeitumgebung aus, damit er für die weiteren Schritte verfügbar ist.

   - **Node.js einrichten**  
     ```yaml
     - name: Set up Node.js
       uses: actions/setup-node@v4
       with:
         node-version: "20"
     ```
     In diesem Schritt wird Node.js in der Version 20 installiert und die Umgebung entsprechend konfiguriert.

   - **Abhängigkeiten installieren**  
     ```yaml
     - name: Install dependencies
       run: npm install
     ```
     Der Befehl `npm install` wird ausgeführt, um alle im Projekt definierten Abhängigkeiten zu installieren. Dies wird durch die `package.json`-Datei im Projekt gesteuert.

   - **Anwendung starten**  
     ```yaml
     - name: Start application
       run: npm start &
       env:
         CI: true
     ```
     Dieser Schritt startet die Anwendung im Hintergrund mit dem Befehl `npm start &`. Die Umgebungsvariable `CI` wird auf `true` gesetzt, um sicherzustellen, dass die Anwendung im Continuous-Integration-Modus läuft.

   - **Warten auf die Anwendung**  
     ```yaml
     - name: Wait for application to be ready
       run: npx wait-on http://localhost:3000
     ```
     Mit dem Befehl `npx wait-on http://localhost:3000` wird gewartet, bis die Anwendung unter `http://localhost:3000` verfügbar ist. Dies stellt sicher, dass die Tests erst starten, wenn die Anwendung bereit ist.

   - **Cypress-Tests ausführen**  
     ```yaml
     - name: Run Cypress tests
       run: npx cypress run
     ```
     Dieser Schritt führt die automatisierten Tests mit Cypress im Headless-Modus aus. Cypress überprüft die Funktionalität der Anwendung basierend auf vordefinierten Testfällen.

## Zusammenfassung

Dieser Workflow gewährleistet, dass Änderungen im `main`-Branch vor ihrer Integration durch eine vollständige Testpipeline überprüft werden. Die Schritte umfassen das Einrichten der Umgebung, das Installieren von Abhängigkeiten, das Starten der Anwendung und das Ausführen von Tests, um sicherzustellen, dass der Code stabil und funktional bleibt.



# Testkonzept und Dokumentation

## 1. Testkonzept

### Definition der Testarten

#### Unit Tests
- **Zweck**: Testen einzelner Komponenten oder Funktionen isoliert, ohne externe Abhängigkeiten.
- **Beispiele aus den Tests**:
  - Überprüfen, ob die `Wishlist`-Komponente korrekt gerendert wird und Items anzeigt.
  - Sicherstellen, dass die Nachricht `"Wishlist is empty"` angezeigt wird, wenn keine Items vorhanden sind.
- **Tools**: Cypress Component Testing.

#### Integrationstests
- **Zweck**: Testen der Zusammenarbeit zwischen verschiedenen Komponenten oder Modulen.
- **Beispiele aus den Tests**:
  - Überprüfen, ob das Klicken auf den Button `"empty wishlist"` die gesamte Wunschliste leert.
  - Sicherstellen, dass `addToWishlist` korrekt aufgerufen wird, wenn der Button `"Add to Wishlist"` geklickt wird.
- **Tools**: Cypress Component Testing.

#### End-to-End (E2E)-Tests
- **Zweck**: Testen der gesamten Benutzerinteraktion in einer realistischen Umgebung (Browser).
- **Beispiele aus den Tests**:
  - Simulieren eines Benutzers, der Trips filtert und zur Wunschliste hinzufügt.
  - Sicherstellen, dass die UI korrekt aktualisiert wird, wenn API-Aufrufe abgeschlossen sind.
- **Tools**: Cypress E2E Testing.

---

## 2. Dokumentation der Testfälle

### Wishlist Unit Tests

#### Testfall 1: Rendern der Wishlist-Komponente
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Unit-Test                                                                    |
| **Vorbedingungen** | Die `Wishlist`-Komponente wird mit einer Liste von zwei Items gemountet.    |
| **Eingaben**     | Keine (nur Initialisierung).                                                 |
| **Erwartetes Ergebnis** | Beide Items werden korrekt in der Tabelle angezeigt.                   |
| **Nachbedingungen** | Die Tabelle enthält zwei Zeilen für die Items.                            |

#### Testfall 2: Leere Wunschliste anzeigen
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Unit-Test                                                                    |
| **Vorbedingungen** | Die `Wishlist`-Komponente wird mit einer leeren Liste gemountet.           |
| **Eingaben**     | Keine (nur Initialisierung).                                                 |
| **Erwartetes Ergebnis** | Die Nachricht `"Wishlist is empty"` wird angezeigt.                   |
| **Nachbedingungen** | Kein Eintrag wird in der Tabelle angezeigt.                               |

#### Testfall 3: Entfernen eines Items
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Unit-Test                                                                    |
| **Vorbedingungen** | Die `Wishlist` enthält mindestens ein Item (`Trip to Paris`).              |
| **Eingaben**     | Klicken auf den "delete Item"-Button des ersten Eintrags.                    |
| **Erwartetes Ergebnis** | Das Item wird aus der Tabelle entfernt.                                |
| **Nachbedingungen** | Die Tabelle enthält keine Zeile für das entfernte Item (`Trip to Paris`). |

---

### Wishlist Integration Tests

#### Testfall 4: Leeren der Wunschliste
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Integrationstest                                                             |
| **Vorbedingungen** | Die `Wishlist` enthält mehrere Items (`Trip to Paris`, `Trip to Rome`).    |
| **Eingaben**     | Klicken auf den Button `"empty wishlist"`.                                   |
| **Erwartetes Ergebnis** | Alle Items werden aus der Tabelle entfernt.                           |
| **Nachbedingungen** | Die Tabelle zeigt nur die Nachricht `"Wishlist is empty"`.                |

#### Testfall 5: Deaktivierter Button bei leerer Liste
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Integrationstest                                                             |
| **Vorbedingungen** | Die `Wishlist` ist leer.                                                   |
| **Eingaben**     | Keine (nur Initialisierung).                                                 |
| **Erwartetes Ergebnis** | Der Button `"empty wishlist"` ist deaktiviert.                        |
| **Nachbedingungen** | Der Button kann nicht geklickt werden.                                    |

---

### TripList Unit Tests

#### Testfall 6: Rendern aller Trips
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Unit-Test                                                                    |
| **Vorbedingungen** | Die `TripList` enthält alle Trips aus den Mock-Daten (`testTrips`).         |
| **Eingaben**     | Keine (nur Initialisierung).                                                 |
| **Erwartetes Ergebnis** | Alle Trips werden als Karten (`card.card-product`) angezeigt.         |
| **Nachbedingungen** | Drei Karten sind sichtbar (`BT01`, `BT02`, `BT03`).                       |

#### Testfall 7: Filterlogik
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Unit-Test                                                                    |
| **Vorbedingungen** | Die `TripList` enthält alle Trips aus den Mock-Daten (`testTrips`).         |
| **Eingaben**     | Auswahl eines Monats im Dropdown-Menü (`#month`).                            |
| **Erwartetes Ergebnis** | Nur die Trips des ausgewählten Monats werden angezeigt.               |
| **Nachbedingungen** | Die Tabelle zeigt nur gefilterte Trips an (z. B. Februar → BT01).         |

---

### TripList Integration Tests

#### Testfall 8: Hinzufügen eines Trips zur Wunschliste
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | Integrationstest                                                             |
| **Vorbedingungen** | Ein Trip ist in der `TripList` sichtbar.                                   |
| **Eingaben**     | Klick auf "Add to Wishlist" für einen Trip.                                  |
| **Erwartetes Ergebnis** | Der ausgewählte Trip wird korrekt zur Wunschliste hinzugefügt.         |

---

### TripList E2E Tests

#### Testfall 1: Anzeigen aller Trips
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | End-to-End-Test                                                              |
| **Vorbedingungen** | Die `TripList`-Komponente wird korrekt gerendert.                          |
| **Eingaben**     | Keine (Initialisierung der Seite).                                           |
| **Erwartetes Ergebnis** | Alle Trips aus den Mock-Daten (`testTrips`) werden angezeigt.          |
| **Nachbedingungen** | Drei Karten (`BT01`, `BT02`, `BT03`) sind sichtbar.                       |

#### Testfall 2: Filtern nach Monat
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | End-to-End-Test                                                              |
| **Vorbedingungen** | Die `TripList` enthält alle Trips aus den Mock-Daten (`testTrips`).         |
| **Eingaben**     | Auswahl eines Monats im Dropdown-Menü (`#month`).                            |
| **Erwartetes Ergebnis** | Nur die Trips des ausgewählten Monats werden angezeigt.               |
| **Nachbedingungen** | - Februar → 1 Karte (`BT01`) sichtbar.<br>- Januar → Nachricht `"Productlist is empty"`. |

#### Testfall 3: Hinzufügen eines Trips zur Wunschliste
| Kategorie        | Beschreibung                                                                 |
|------------------|-------------------------------------------------------------------------------|
| **Testart**      | End-to-End-Test                                                              |
| **Vorbedingungen** | Ein Trip ist in der `TripList` sichtbar.                                   |
| **Eingaben**     | Klick auf "Add to Wishlist" für einen Trip.                                  |
| **Erwartetes Ergebnis** | Der ausgewählte Trip wird korrekt zur Wunschliste hinzugefügt.         |
| **Nachbedingungen** | Ein Alert oder eine Benachrichtigung bestätigt das Hinzufügen.            |


## Testergebnisse

### Wishlist Unit Tests

| Testfall                                   | Ergebnis  | Details                                                                                         |
|--------------------------------------------|-----------|-------------------------------------------------------------------------------------------------|
| Rendern der Wishlist-Komponente            | ✅ Bestanden | Zwei Items wurden korrekt angezeigt.                         |
| Anzeige einer leeren Wunschliste           | ✅ Bestanden | Die Nachricht `"Wishlist is empty"` wurde korrekt angezeigt, wenn keine Items vorhanden waren. |
| Entfernen eines Items aus der Wunschliste  | ✅ Bestanden | Nach dem Klicken auf "delete Item" wurde das Item korrekt entfernt.                            |

---

### Wishlist Integration Tests

| Testfall                                   | Ergebnis  | Details                                                                                         |
|--------------------------------------------|-----------|-------------------------------------------------------------------------------------------------|
| Leeren der gesamten Wunschliste            | ✅ Bestanden | Nach dem Klicken auf "empty wishlist" wurden alle Items entfernt und die Nachricht angezeigt.  |
| Deaktivierter Button bei leerer Liste      | ✅ Bestanden | Der Button `"empty wishlist"` war deaktiviert, wenn die Liste leer war.                        |

---

### TripList Unit Tests

| Testfall                                   | Ergebnis  | Details                                                                                         |
|--------------------------------------------|-----------|-------------------------------------------------------------------------------------------------|
| Rendern aller Trips                        | ✅ Bestanden | Alle drei Trips (`BT01`, `BT02`, `BT03`) wurden korrekt angezeigt.                             |
| Filtern nach Monat                         | ✅ Bestanden | Nur Trips des ausgewählten Monats wurden korrekt gefiltert angezeigt (z. B. Februar → BT01).  |
| Anzeige einer leeren Nachricht             | ✅ Bestanden | Die Nachricht `"Productlist is empty"` wurde korrekt angezeigt, wenn keine Trips vorhanden waren. |
| Hinzufügen eines Trips zur Wunschliste     | ✅ Bestanden | Nach dem Klicken auf "Add to Wishlist" wurde der Trip korrekt zur Wunschliste hinzugefügt.     |

---

### TripList Integration Tests

| Testfall                                   | Ergebnis  | Details                                                                                         |
|--------------------------------------------|-----------|-------------------------------------------------------------------------------------------------|
| Rendern aller Trips                        | ✅ Bestanden | Alle drei Trips (`BT01`, `BT02`, `BT03`) wurden korrekt angezeigt.                             |
| Hinzufügen eines Trips zur Wunschliste     | ✅ Bestanden | Die Funktion `addToWishlist` wurde korrekt mit dem ausgewählten Trip aufgerufen.               |

---

### TripList E2E Tests

| Testfall                                   | Ergebnis  | Details                                                                                         |
|--------------------------------------------|-----------|-------------------------------------------------------------------------------------------------|
| Anzeigen aller Trips                       | ✅ Bestanden | Alle Trips aus den Mock-Daten (`BT01`, `BT02`, `BT03`) wurden korrekt angezeigt.               |
| Filtern nach Monat                         | ✅ Bestanden | Nur Trips des ausgewählten Monats wurden korrekt gefiltert angezeigt (z. B. Februar → BT01).  |
| Hinzufügen eines Trips zur Wunschliste     | ✅ Bestanden | Der Trip wurde erfolgreich zur Wunschliste hinzugefügt und ein Alert wurde ausgelöst.          |

---


