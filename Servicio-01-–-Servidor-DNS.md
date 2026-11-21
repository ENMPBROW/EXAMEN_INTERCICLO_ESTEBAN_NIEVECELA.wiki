Centralizar el respaldo de SSH y preparar la carpeta de respaldos:


- sudo mkdir -p /root/backups_interciclo
- sudo cp -p /etc/ssh/sshd_config.backup /root/backups_interciclo/sshd_config.bak_2026-11-20_1935
- Verificación: Ejecuta sudo ls -la /root/backups_interciclo/ y confirma que aparece sshd_config.bak_2026-11-20_1935.

# Instalar DNS (bind) y Web (httpd) y respaldar sus configuraciones originales antes de tocarlas:


- sudo dnf install -y bind bind-utils httpd
- sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak_$(date +%F_%H%M)
- sudo cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak_$(date +%F_%H%M)
- Verificación: Ejecuta sudo ls -la /root/backups_interciclo/ y toma captura mostrando los tres archivos (sshd_config, named.conf y httpd.conf) juntos; esa captura te servirá tanto para el punto 2.2 de la Wiki como para la verificación final del video.

- Configurar la zona DNS (nievecela.lab) en /etc/named.conf:
Edita sudo nano /etc/named.conf y ajusta dentro de options { ... }:

Plaintext
listen-on port 53 { 127.0.0.1; 192.168.18.200; };
allow-query     { localhost; 192.168.18.0/24; };
Y agrega al final del archivo:

Plaintext
zone "nievecela.lab" IN {
    type master;
    file "nievecela.lab.zone";
    allow-update { none; };
};
Crear el archivo de zona /var/named/nievecela.lab.zone:

Bash
sudo cp -p /var/named/named.localhost /var/named/nievecela.lab.zone
sudo nano /var/named/nievecela.lab.zone
Pega exactamente esta configuración:

Plaintext
$TTL 86400
@   IN  SOA ns1.nievecela.lab. admin.nievecela.lab. (
            2026112001  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400 )     ; Minimum TTL

@       IN  NS  ns1.nievecela.lab.

ns1     IN  A   192.168.18.200
srv     IN  A   192.168.18.200
web     IN  A   192.168.18.200
ssh     IN  A   192.168.18.200
admin   IN  A   192.168.18.200
Validar sintaxis, abrir firewall y arrancar named y httpd:


sudo chown root:named /var/named/nievecela.lab.zone
sudo named-checkconf
sudo named-checkzone nievecela.lab /var/named/nievecela.lab.zone
sudo firewall-cmd --add-service=dns --permanent
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
sudo systemctl enable --now named httpd






# Configuración de Servidor DNS (BIND9) - Zona Directa `nievecela.lab`

## 1. Instalación del servicio y respaldo previo

```bash
sudo mkdir -p /root/backups_interciclo
sudo dnf install -y bind bind-utils
sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak_$(date +%F_%H%M)
```

## 2. Configuración de `/etc/named.conf`

### Bloques configurados dentro de `options`
```text
listen-on port 53 { 127.0.0.1; 192.168.18.200; };
allow-query     { localhost; 192.168.18.0/24; };
```

### Declaración de zona directa al final de `/etc/named.conf`
```text
zone "nievecela.lab" IN {
    type master;
    file "nievecela.lab.zone";
    allow-update { none; };
};
```

## 3. Creación y configuración de la zona directa

### Creación del archivo `/var/named/nievecela.lab.zone`
```bash
sudo cp -p /var/named/named.localhost /var/named/nievecela.lab.zone
```

### Contenido de `/var/named/nievecela.lab.zone`
```dns
\$TTL 86400
@   IN  SOA ns1.nievecela.lab. admin.nievecela.lab. (
            2026112001  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400 )     ; Minimum TTL

@       IN  NS  ns1.nievecela.lab.

ns1     IN  A   192.168.18.200
srv     IN  A   192.168.18.200
web     IN  A   192.168.18.200
ssh     IN  A   192.168.18.200
admin   IN  A   192.168.18.200
```

## 4. Permisos, validación de sintaxis y arranque del servicio

```bash
sudo chown root:named /var/named/nievecela.lab.zone
sudo named-checkconf
sudo named-checkzone nievecela.lab /var/named/nievecela.lab.zone
sudo systemctl enable --now named








<img width="779" height="688" alt="Captura de pantalla 2026-11-20 222226" src="https://github.com/user-attachments/assets/46358828-1c12-4bd4-b857-771a7b935814" />



