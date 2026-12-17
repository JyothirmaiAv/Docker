# Docker Container im Hintergrund starten

Normaler Start (Tastatur/Shell ist blockiert): `run -p 8080:80 nginx`, stoppbar über `Strg+C`

Im Hintergrund: `run -d -p 8080:80 nginx` (*d* steht für *detatched*)

Mit `docker ps -a` sehe ich auch gestoppte Container.

Logs betrachten von Hintergrundcontainern: `docker logs <CONTAINER_NAME_ODER_ID>`

# Ein kleiner Spielecontainer

Was ihr braucht:

- git
- docker
- terminal
- webbrowser
- einen nginx-Container, der läuft, hier benannt: `magical_shirley`

Ordner anlegen: `mkdir -p ~/docker-demo/a/game`

In Ordner wechseln: `cd ~/docker-demo/a/game`

Git-Repository klonen (Git-Jargon für Herunterladen und "entpacken") `git clone https://github.com/christiandeange/2048i.git quelle`

Nur die Dateien, die für das Spiel relevant sind aus `quelle` herauskopieren: `mkdir rueber ; cp -r quelle/js quelle/meta quelle/style quelle/index.html quelle/favicon.ico quelle/LICENSE.txt rueber/` und `docker cp rueber/. magical_shirley:/usr/share/nginx/html/`

# Containerzustände

- `docker start <CONTAINER>`/`docker stop <CONTAINER>`
- `docker restart <CONTAINER>`
- `docker pause <CONTAINER>`/`docker unpause <CONTAINER>`

https://docs.docker.com/reference/cli/docker/container/diff/

