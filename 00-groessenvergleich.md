# Exkurs SSH:

SSH steht für Secure Shell, ist ein Protokoll zur Verschlüssellung von dem Datenverkehr zwischen zwei Rechnern und dient der Arbeit auf einer Shell z.B. der Powershell oder der Bash.

Anmeldung über Passwort oder über kryptografische Schlüsselpaare möglich.

Dazu teilt der Admin den Fingerprint seines Host-Schlüssels für den genutzten Anmeldealgorithmus aus indem er ihn mit `ssh-keygen -lf /etc/ssh/ssh_host_<algorithmus>.pub` ausgibt, also z.B. für ED25519: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519.pub`

Seperat davon teilt der Admin auch den Benutzernamen und sein Passwort mit, über den sich jemand mit SSH verbinden soll.

Derjenige, der sich auf den Rechner oder die VM verbinden möchte, gibt dann folgendes ein: `ssh <BENUTZERNAME>@<ERREICHBARE IP-ADRESSE>` ggf. kann auch der Hostname oder eine registrierte Domain genutzt werden. Beispiel: `ssh vm@172.29.142.248`


Beispiel, wenn es geklappt hat und man einige Befehle eingegeben hat:
```bash
PS C:\Windows\system32> ssh vm@172.29.142.248
The authenticity of host '172.29.142.248 (172.29.142.248)' can't be established.
ED25519 key fingerprint is SHA256:WwVSQf4v4Pafecl6vTiY5sBH7CrJcOulnn9SnR1IX5o.
This host key is known by the following other names/addresses:
    C:\Users\Soeren/.ssh/known_hosts:203: 172.25.234.201
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '172.29.142.248' (ED25519) to the list of known hosts.
vm@172.29.142.248's password:
Welcome to Alpine!

The Alpine Wiki contains a large amount of how-to guides and general
information about administrating Alpine systems.
See <https://wiki.alpinelinux.org/>.

You can setup the system with the command: setup-alpine

You may change this message by editing /etc/motd.

localhost:~$ ls
localhost:~$ pwd
/home/vm
localhost:~$ whoami
vm
```

# Größenvergleich Container vs. VM

## VM vorher

```
localhost:~$ df -k /
Filesystem           1K-blocks      Used Available Use% Mounted on
/dev/sda3              1208288     61440   1067232   5% /
localhost:~$ df -h /
Filesystem                Size      Used Available Use% Mounted on
/dev/sda3                 1.2G     60.0M      1.0G   5% /
```

## VM nachher

```
localhost:~# df -k /
Filesystem           1K-blocks      Used Available Use% Mounted on
/dev/sda3              1208288     63528   1065144   6% /
localhost:~# df -h /
Filesystem                Size      Used Available Use% Mounted on
/dev/sda3                 1.2G     62.0M      1.0G   6% /
localhost:~# nginx -v
nginx version: nginx/1.30.9
```


## Container

Erstmal das Image pullen, dann einen Container anlegen, die Speicherplatzbelegungn ausgeben, danach 5 weitere Container anlegen und gucken, wie sich der Speicherbedarf verändert hat:

```
PS C:\Users\Soeren> docker pull nginx:1.30.9-alpine3.24-perl
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine; check if the path is correct and if the daemon is running: open //./pipe/dockerDesktopLinuxEngine: Das System kann die angegebene Datei nicht finden.
PS C:\Users\Soeren> docker pull nginx:1.30.9-alpine3.24-perl
1.30.9-alpine3.24-perl: Pulling from library/nginx
881fc932939e: Pull complete
4f92eff53a2d: Pull complete
ef7bd89cd7e7: Pull complete
bc6d69485e49: Pull complete
5f0600ea5adb: Pull complete
c189d51be3ff: Pull complete
e38ccb9e5447: Pull complete
39a3c6f8fe82: Pull complete
6e98cd3f4ea0: Pull complete
Digest: sha256:3ac9e02daf35b55e42dc1a460eb0c483776f507203d81eba523e1898bed7194d
Status: Downloaded newer image for nginx:1.30.9-alpine3.24-perl
docker.io/library/nginx:1.30.9-alpine3.24-perl
PS C:\Users\Soeren> docker run  -d --name mein_webserver_01 -p 8080:80 nginx:1.30.9-alpine3.24-perl
4920af9614c7abed82ed7bc2c2cd8a7ed17506395e2dd5092c20532d3bf688c5
PS C:\Users\Soeren> docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED         STATUS         PORTS                                     NAMES
4920af9614c7   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   6 seconds ago   Up 5 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   mein_webserver_01
PS C:\Users\Soeren> docker ps --size
CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS          PORTS                                     NAMES               SIZE
4920af9614c7   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   38 seconds ago   Up 38 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   mein_webserver_01   1.09kB (virtual 109MB)
PS C:\Users\Soeren> docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          6         3         1.869GB   1.19GB (63%)
Containers      5         1         5.362kB   4.267kB (79%)
Local Volumes   28        1         3.163GB   3.122GB (98%)
Build Cache     0         0         0B        0B
PS C:\Users\Soeren> docker run  -d --name mein_webserver_02 -p 8081:80 nginx:1.30.9-alpine3.24-perl
557e16c7bf584e81ae75166bf8c736643d56b0b8752e8088c0bc78e7e8652e07
PS C:\Users\Soeren> docker run  -d --name mein_webserver_03 -p 8082:80 nginx:1.30.9-alpine3.24-perl
0a8769547e21644b55aa97903ab4224ff646b4961c55b48ca220f3cb85fb73ce
PS C:\Users\Soeren> docker run  -d --name mein_webserver_04 -p 8083:80 nginx:1.30.9-alpine3.24-perl
cc94a6dc449b20d1c5a1dfea34a8fe92a7680679eb56a34503dde239a9ee26e3
PS C:\Users\Soeren> docker run  -d --name mein_webserver_05 -p 8084:80 nginx:1.30.9-alpine3.24-perl
60eca1c2e93692da157a265203229660317806f2260f2b622e0ce20a552640c1
PS C:\Users\Soeren> docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS          PORTS                                     NAMES
60eca1c2e936   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   4 seconds ago    Up 4 seconds    0.0.0.0:8084->80/tcp, [::]:8084->80/tcp   mein_webserver_05
cc94a6dc449b   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   11 seconds ago   Up 11 seconds   0.0.0.0:8083->80/tcp, [::]:8083->80/tcp   mein_webserver_04
0a8769547e21   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   18 seconds ago   Up 18 seconds   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   mein_webserver_03
557e16c7bf58   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   25 seconds ago   Up 25 seconds   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   mein_webserver_02
4920af9614c7   nginx:1.30.9-alpine3.24-perl   "/docker-entrypoint.…"   4 minutes ago    Up 4 minutes    0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   mein_webserver_01
PS C:\Users\Soeren> docker system df
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          6         3         1.869GB   1.19GB (63%)
Containers      9         5         9.742kB   4.267kB (43%)
Local Volumes   28        1         3.163GB   3.122GB (98%)
Build Cache     0         0         0B        0B
```

