# vt-latido

Llama cada 5 minutos a la entrada protegida del backend que corre las tareas programadas (el hosting no tiene cron).
Es público para que GitHub Actions no cobre minutos. No contiene claves: la URL y la clave van en los secretos
`TICK_URL` y `TICK_TOKEN`.

- Apagar: `gh workflow disable latido -R rigobertomeneses/vt-latido` (encender: `enable`).
- Disparar a mano: `gh workflow run latido -R rigobertomeneses/vt-latido`.
- Rotar la clave: emitir una nueva en el backend (`platform:scheduler-key --issue`) y `gh secret set TICK_TOKEN`.
- `mantener` hace un commit vacío al mes para que GitHub no apague el programado por inactividad.
