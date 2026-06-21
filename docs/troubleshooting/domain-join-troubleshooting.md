\# Domain Join Troubleshooting Guide



\## Problema Común: Fallo en 'realm join'

Al intentar unir un servidor Ubuntu al dominio AD, el proceso falla debido a problemas de DNS o sincronización horaria.



\## Pasos de Validación

1\. \*\*Validar resolución DNS:\*\*

&#x20;  - `nslookup midominio.local`

&#x20;  - Asegurarse de que el servidor resuelva el controlador de dominio.



2\. \*\*Sincronización horaria (Crítico para Kerberos):\*\*

&#x20;  - `timedatectl`

&#x20;  - Si no está sincronizado: `sudo systemctl restart systemd-timesyncd`



3\. \*\*Verificación de servicios SSSD:\*\*

&#x20;  - `sudo systemctl status sssd`



\## Lecciones aprendidas

\- Nunca subestimar la sincronización horaria; Kerberos fallará si hay más de 5 minutos de diferencia.

\- Validar siempre que el puerto 389 (LDAP) y 88 (Kerberos) estén permitidos en el firewall.

