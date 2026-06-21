\# SSH Security Baseline



Este procedimiento establece el estándar de seguridad para el acceso remoto en nuestros servidores Linux.



\## Configuración recomendada (/etc/ssh/sshd\_config)

\- `PermitRootLogin no` (Prohibir acceso directo al root).

\- `PasswordAuthentication no` (Obligar el uso de llaves SSH).

\- `PubkeyAuthentication yes`

\- `AllowUsers usuario\_admin` (Limitar usuarios permitidos).



\## Procedimiento de Aplicación

1\. Copiar configuración base: `sudo cp /etc/ssh/sshd\_config /etc/ssh/sshd\_config.bak`

2\. Aplicar cambios.

3\. Verificar sintaxis: `sudo sshd -t`

4\. Reiniciar servicio: `sudo systemctl restart sshd`

