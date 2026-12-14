# Oficina virtual de VETAS

Oficina en pixel art donde se ve trabajar a los agentes de IA (flujos de n8n) de VETAS.

Es un solo archivo (`index.html`). Se publica con GitHub Pages: Settings > Pages > Deploy from a branch > main / (root).

## Modo en vivo (n8n)

La página consulta `http://localhost:5678/webhook/vetas-eventos` cada 5 segundos. Si responde, muestra los eventos reales; si no, queda en modo demo.

En la carpeta `n8n/` están los flujos para importar:

- `vetas-eventos.json`: recibe eventos (POST /webhook/vetas-evento) y los devuelve a la oficina (GET /webhook/vetas-eventos).
- `vetas-prueba.json`: manda un evento de prueba de Vale.

Usan rutas distintas a las de la oficina de Babka, así las dos pueden convivir en el mismo n8n.

Cada agente avisa con un POST a `/webhook/vetas-evento` con `{"agente":"vale","estado":"listo|trabajando","texto":"..."}`. Agentes: vale, martin, caro, leo, ana, pablo.

## Agente Leo: noticia diaria (`n8n/agente-leo.json`)

Todos los días a las 8 elige un tema (rotan 9), busca con Gemini una noticia real de los últimos 30 días, escribe una nota original de 900 a 1200 palabras en español, inglés y portugués, genera una imagen editorial, la convierte a JPG, la sube por FTP a `/public_html/descarga`, verifica que `https://www.vetas.com/descarga/<archivo>.jpg` responda 200 con `image/jpeg`, valida el JSON (solo los 10 campos) y lo publica en `vetas_bridge.cgi`. Si VETAS responde 500, reintenta una vez con el mismo payload.

Para usarlo:

1. Importar `agente-leo.json` en n8n.
2. En los tres nodos "Gemini: …" elegir la credencial de Gemini (Header Auth `x-goog-api-key`, la misma de Juli).
3. En "Subir por FTP" crear una credencial FTP (host `ftp.vetas.com`, puerto 21). El usuario y la contraseña van solo en la credencial de n8n, nunca en el flujo ni en este repo.
4. Ejecutar con "Probar". Arranca en modo prueba (`PRUEBA = true` en "Configuración"): hace todo menos publicar. Revisar el payload guardado y, si está bien, cambiar a `false` y activar el flujo.

El tema y las fuentes usadas se recuerdan solo en las ejecuciones automáticas (flujo activo), no en las manuales.
