**1. Was habe ich über SSH gelernt?**

SSH steht für Secure Shell.

Mit SSH kann ich mich sicher über ein Netzwerk mit einem anderen Computer oder Server verbinden und diesen aus der Ferne steuern.

Was habe ich praktisch gemacht?
Ich habe PuTTY auf meinem Windows-Rechner verwendet.
Ich habe mich mit einer Alpine-Linux-VM verbunden.
Ich habe mich mit Benutzername und Passwort angemeldet.
Ich habe zwei Alpine-Linux-VMs über SSH miteinander verbunden.

**SSH-Verbindung:**

ssh vm@<IP-Adresse>
Wichtige SSH-Befehle
whoami       # Zeigt den aktuellen Benutzer
hostname     # Zeigt den Computernamen
pwd          # Zeigt das aktuelle Verzeichnis
ls           # Zeigt Dateien und Ordner
ip a         # Zeigt Netzwerkschnittstellen und IP-Adressen
exit         # Beendet die SSH-Verbindung
**2. Was habe ich über SSH-Schlüssel gelernt?**

SSH verwendet kryptografische Schlüssel, um die Identität eines Servers zu überprüfen.

Ich habe gelernt, dass es unterschiedliche SSH-Schlüssel gibt:

Host Key: Identifiziert den SSH-Server.
User Key: Kann zur Anmeldung eines Benutzers verwendet werden.
Ed25519 und MLDSA44_Ed25519

Ed25519: Ein klassischer Algorithmus für digitale Signaturen.

MLDSA44_Ed25519: Ein hybrider Signaturalgorithmus, der klassische und quantenresistente Kryptografie kombiniert.

In PuTTY habe ich im Event Log gesehen, dass mein Alpine-Linux-Server einen Ed25519-Hostschlüssel verwendet.

**3. Was habe ich über Linux gelernt?**

Linux ist ein Betriebssystem, dessen Kern der Linux-Kernel ist.

Es gibt verschiedene Linux-Distributionen:

Ubuntu
Debian
Kali Linux
Fedora
Arch Linux
Alpine Linux

Ich habe hauptsächlich mit Alpine Linux gearbeitet.

Alpine Linux ist eine schlanke Linux-Distribution, die häufig für Container verwendet wird.

Paketverwaltung

Alpine Linux verwendet den Paketmanager apk.

Beispiel:

apk add nginx

Damit kann man Nginx installieren, wenn man die notwendigen Berechtigungen besitzt.

**4. Was habe ich über Docker gelernt?**

Docker ist eine Plattform, mit der Anwendungen in Containern ausgeführt werden können.

Image und Container

Image: Eine Vorlage, aus der Container erstellt werden.

Container: Eine Instanz eines Images, in der eine Anwendung ausgeführt werden kann.

Beispiel:

docker run nginx

Dieser Befehl erstellt und startet einen Container aus dem Nginx-Image.

Docker-Befehle
docker ps          # Laufende Container anzeigen
docker ps -a       # Alle Container anzeigen
docker images      # Images anzeigen
docker pull nginx  # Nginx-Image herunterladen
docker stop NAME   # Container stoppen
docker start NAME  # Container starten
5. Docker Tags und Digests
Tag

Ein Tag ist eine Bezeichnung für eine bestimmte Version oder Variante eines Images.

Beispiele:

nginx:latest
nginx:alpine
nginx:1.28

Ein Tag kann später auf ein anderes Image zeigen.

Digest

Ein Digest ist ein kryptografischer Hashwert, der einen bestimmten Image-Inhalt identifiziert.

Wenn sich der referenzierte Inhalt nicht verändert, bleibt auch der Digest gleich.

**6. Docker auf Alpine Linux starten**

Ich habe gelernt, dass Docker aus einem Client und einem Hintergrunddienst besteht.

Den Status kann ich überprüfen mit:

rc-service docker status

Wenn Docker gestoppt ist, kann ein berechtigter Benutzer den Dienst starten:

rc-service docker start

Anschließend kann ich prüfen, ob Docker funktioniert:

docker ps
**7. Was habe ich praktisch erreicht?**

✅ Verbindung von Windows zu Alpine Linux mit PuTTY hergestellt.

✅ Zwei Linux-VMs über SSH miteinander verbunden.

✅ SSH-Hostschlüssel und Ed25519 kennengelernt.

✅ Linux-Befehle ausgeführt.

✅ Linux-Distributionen kennengelernt.

✅ Docker-Images und Container verstanden.

✅ Docker-Tags und Digests unterschieden.

✅ Docker-Dienst überprüft und gelernt, wie man ihn startet.
