# Problemlösung: Ich sehe keine Images unter `Images`

Es sollte eigentlich so aussehen, nachdem ihr `docker run hello-world` erfolgreich ausgeführt habt.

<media-tag src="https://files.cryptpad.fr/blob/90/904efdbb8cc0a487ff61086fe813f5c4ee21ad0c2393b682" data-crypto-key="cryptpad:p40/SAgB4mixGNBVVX15eOf3ELR+RvIPumyfPRkblXE="></media-tag>

Falls das nicht der Fall ist:

1. neuestes Update aufspielen (betraft 4.100.0)
2. in die Einstellungen gehen<br><media-tag src="https://files.cryptpad.fr/blob/67/673f5eb30ab1d8992fa55c21d3a87e3b8c29a64a5d293995" data-crypto-key="cryptpad:2Rb7xZt/CezBQR/ACRIij0BYS1mU06rYpKnbpEfkWho="></media-tag>
3. Unter *general*/*Allgemein* die Option *Use containered for pulling and storing images* deaktivieren:<br><media-tag src="https://files.cryptpad.fr/blob/9a/9af96792b8c9c95ff7343f657b18474ec1bf041ab29d7543" data-crypto-key="cryptpad:P3NHjf7xG8tOBXDfMMbJTWjc1+J5vOfA9j2rntAbvPc="></media-tag>

# Images sind Bauanleitungen für Container ...

## ... und können Schwachstellen enthalten

... und können Schwachstellen aufweisen, die sich ggf. in Drittsfotware begründen, daher auf die SBOM achten (Software Bill of Materials), https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03183/TR-03183_node.html

1. in der Image-Ansicht auf ein Image klicken.
2. Den Sicherheitsbericht anfordern/Analyse starten<br><media-tag src="https://files.cryptpad.fr/blob/7d/7d0a2dca478ca9cc52e09782146d71721dfa75dcfc6db442" data-crypto-key="cryptpad:3UTPHY6h+DseTUkLt8+7hXnUYr1XR25Ag0/1MSYPFFc="></media-tag>
3. Man bekommt hier viele Informationen zur Sicherheit:<br><media-tag src="https://files.cryptpad.fr/blob/be/be741e1bf834a34f1f8b0003c0fd46c691b30a31ceba2862" data-crypto-key="cryptpad:R1u0WeckO/aKZL1CeaBO4/ZtVo3Bwlm939FH+zaRXR8="></media-tag>

# Container haben Prozesse, die auf Ports lauschen (*listening ports*)

Ports verbinden Anwendungen.

Programm A (im Container) wartet auf Anfragen über Port 80 im lokalen Netzwerk.

Programm B (außerhalb vom Container) sendet eine Anfrage auf Port 8080 nach `localhost` (localhost heißt das eigene Netzwerk/der selbe Recher).

## Kleiner webserver auf localhost vs. in container

```
docker run -p 8080:80 nginx
python -m http.server 8001 -d "$env:USERPROFILE"
```

Im Browser von Windows dann aufrufen: `localhost:8080` und `localhost:8001`

Das Python-Programm könnt ihr mit `Strg+C` beenden.
Quelle: https://realpython.com/python-http-server/

```mermaid
flowchart LR
    B["Browser<br/>(Windows)"]

    subgraph Host["Windows-Host"]
        P8080["Host-Port 8080"]
        PY["Python http.server<br/>Port 8001<br/>Verzeichnis: %USERPROFILE%"]
        subgraph Docker["Docker Desktop"]
            subgraph Net["Docker-Netzwerk bridge"]
                N["nginx-Container<br/>Port 80"]
            end
        end
    end

    B -->|"http://localhost:8080"| P8080
    P8080 -->|"Port-Mapping 8080:80"| N
    B -->|"http://localhost:8001"| PY
    N -.->|"optional: host.docker.internal:8001"| PY
```

Ablauf:

```mermaid
sequenceDiagram
    participant B as Browser (Windows)
    participant H as Host-Port 8080
    participant N as nginx-Container :80
    participant PY as Python-Server :8001

    B->>H: GET http://localhost:8080
    H->>N: Weiterleitung 8080 → 80
    N-->>B: nginx-Startseite

    B->>PY: GET http://localhost:8001
    PY-->>B: Dateiliste von %USERPROFILE%

    Note over N,PY: Optional: Container greift per host.docker.internal:8001 auf den Python-Server zu
```