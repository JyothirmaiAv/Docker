# Montag

## Physische Server, Virtuelle Maschinen und Container

- Was ist ein ...
  - **physischer Server:** zentrales Gerät in Netzwerk, das Dienste, Resourcen usw. bereitstellt; normale Endgeräte können Server sein, idR sind es aber spezielle Geräte mit hoher Rechenleistung.
  - **Virtuelle Maschine:** von Software (dem Hypervisor) simulierter Rechner, setzte wirkliche Hardware voraus
- **Warum reicht nicht ein Server**
  - Single-Point-of-Failure/Skalierbarkeit auf einem Gerät (Wassertankbeispiel)
##  Docker: Installation auf Windows

## Alpine Linux VM als Vergleichsgegenstand

Sha-Checksummen dienen der Überprüfen, ob eine Datei vollständig/byte-gleich zu einem Vergleichswert ist. Beispiel:

```ps1
PS C:\Windows\system32> get-content "C:\Users\Soeren\Downloads\alpine-virt-3.25.0-x86_64.iso.sha256"
185c413aa9120a3a44caa6a63f8591fd4780f20a551fd3f9a7c96851f3c83360  alpine-virt-3.25.0-x86_64.iso
PS C:\Windows\system32> get-filehash "C:\Users\Soeren\Downloads\alpine-virt-3.25.0-x86_64.iso"

Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          185C413AA9120A3A44CAA6A63F8591FD4780F20A551FD3F9A7C96851F3C83360       C:\Users\Soeren\Downloads\alpine-virt-3.25....

```

Speicherbedarf der VM-Festplatte laut Hyper-V: 580 MB


##  Unterschied zwischen Docker Container und Docker Images

# verbleibende Tage 

## Port Mapping in Docker
## Container im Hintergrund ausführen
## Container live bearbeiten
## Tagging von Docker-Images
## Dockerfile: Runtimes
## Slim- und Alpine-Images
## Datenpersistenz in Docker
## Optional: OCI-Standard, Podman und Sicherheit
## Eigene Docker-Images erstellen I
## Docker Hub und Hosting
## Aufbau von Docker Images: Docker Layers
## Eigene Docker-Images erstellen II
## Docker Compose
## Dev-Container