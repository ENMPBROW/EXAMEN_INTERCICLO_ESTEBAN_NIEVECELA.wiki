## Servicio 02 – Servidor Web (`02-HTTPD`)

### 01. Arquitectura y Requisitos
* **Rol del servicio:** Servidor web HTTP para servir la página institucional por defecto de Apache/CentOS Stream accesible mediante el dominio `http://web.nievecela.lab`.
* **Hostname:** `srv-nievecela.lab`
* **Dirección IP:** `192.168.18.200/24` (interfaz `enp0s3`)
* **Puerto utilizado:** `80/TCP` (`http`)
* **Paquete instalado:** `httpd`
* **Archivos de configuración y respaldo:**
  * **Principal:** `/etc/httpd/conf/httpd.conf`
  * **Contenido web por defecto (sin alterar):** `/usr/share/httpd/noindex/index.html`
  * **Respaldo:** `/root/backups_interciclo/httpd.conf.bak_2026-11-20_...`

---

### 02. Despliegue y Configuración

1. **Instalación de Apache y respaldo previo de su configuración:**
   ```bash
   sudo mkdir -p /root/backups_interciclo
   sudo dnf install -y httpd
   sudo cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak_$(date +%F_%H%M)
   ```

2. **Habilitación y arranque del servicio (manteniendo la página de prueba por defecto intacta):**
   ```bash
   sudo systemctl enable --now httpd
   ```

---

### 03. Aseguramiento y Seguridad (SELinux / Firewall)

* **Reglas en `firewalld`:**
  ```bash
  sudo firewall-cmd --add-service=http --permanent
  sudo firewall-cmd --reload
  ```
* **Gestión en SELinux (`Enforcing`):** El demonio `httpd` opera bajo el dominio `httpd_t` en el puerto estándar `80/TCP` (`http_port_t`), sirviendo los recursos estáticos por defecto etiquetados como `httpd_sys_content_t`.

---

### 04. Pruebas de Aceptación y Troubleshooting

* **Verificación en servidor:** Ejecución de `systemctl status httpd` mostrando el estado `active (running)`.
* **Verificación en cliente:** Acceso desde navegador web a `http://web.nievecela.lab` visualizando la página de prueba por defecto de CentOS Stream / Apache HTTP Server.
* **Incidente y solución:** Al probar el acceso inicial en Chrome pegando el enlace con sintaxis Markdown (`[http://web.nievecela.lab](http://web.nievecela.lab)`), el navegador lo interpretó como una búsqueda web en Google en lugar de resolver la URL local. Se corrigió ingresando la URL limpia (`http://web.nievecela.lab`) tras apuntar el DNS del cliente al servidor `192.168.18.200`.