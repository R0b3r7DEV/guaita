# PostGIS oficial con dos cambios de seguridad (mismo patrón que la base de fireteanu.dev):
# - `apt-get upgrade`: la imagen oficial tarda en recoger los parches de Debian; así cada build sale con los últimos.
# - Sin gosu: solo sirve para bajar de root a postgres al arrancar, y aquí el contenedor ya arranca como postgres
#   (el entrypoint oficial lo detecta y no lo usa). Está compilado con un Go antiguo (1.24.6) con ~30 CVE HIGH/CRITICAL
#   que Trivy señala con razón, aunque gosu no toque la red.
# La imagen oficial solo se publica para amd64: en un Mac con Apple Silicon se emula (como antes con `image:`).
FROM --platform=linux/amd64 postgis/postgis:16-3.7
RUN apt-get update \
  && apt-get upgrade -y --no-install-recommends \
  && rm -rf /var/lib/apt/lists/* /usr/local/bin/gosu
USER postgres
