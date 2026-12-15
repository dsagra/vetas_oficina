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

Todos los días a las 8 elige un tema (rotan 9) y:

1. Busca noticias reales de los últimos 30 días en Bing News (RSS gratis, en español, inglés y portugués). Gemini elige las mejores y Leo abre la primera que se puede leer.
2. Escribe una nota original de 900 a 1200 palabras en español a partir del artículo y después la adapta al inglés y al portugués, en pedidos separados para que ninguna respuesta quede cortada (si algún idioma queda corto, amplía solo ese).
3. Busca una foto en Wikimedia Commons (gratis, sin clave), solo JPG apaisados con licencia que permite uso comercial (dominio público, CC0, CC BY o CC BY-SA). Gemini revisa hasta 4 y descarta las que tienen logos, marcas, textos, marcas de agua o caras reconocibles. La primera apta se sube por FTP a `/public_html/descarga` y se agrega el crédito "Foto: <autor> (<licencia>) vía Wikimedia Commons" al final de la nota. Si ninguna sirve, usa la imagen de respaldo del tema (`imagenes-respaldo/`).
4. Verifica que la imagen responda 200 e `image/jpeg`, valida el JSON (solo los 10 campos) y lo publica en `vetas_bridge.cgi`. Si VETAS responde 500, reintenta una vez con el mismo payload.

Usa solo servicios gratuitos: `gemini-3.5-flash` (clave de un proyecto de Google sin facturación), Bing News y Wikimedia Commons.

Para usarlo:

1. Subir una vez las 9 imágenes de `imagenes-respaldo/` a `/public_html/descarga` (son las de respaldo, una por tema).
2. Importar `agente-leo.json` en n8n.
3. Credenciales (Header Auth):
   - Gemini (`x-goog-api-key`) en "Gemini: elegir noticia", "Gemini: redactar", "Gemini: traducir", "Gemini: ampliar" y "Gemini: revisar foto".
4. Credencial FTP en "Subir por FTP" (host `ftp.vetas.com`). El usuario y la contraseña van solo en n8n, nunca en el flujo ni en este repo.
5. Ejecutar con "Probar". `PRUEBA = true` en "Configuración" hace todo menos publicar (igual sube la foto); con `false` publica. Entre cada pedido a Gemini hay una pausa de 60 segundos (límite del plan gratis), así que una nota tarda unos 8-10 minutos.

El tema, las fuentes y las fotos usadas se recuerdan solo en las ejecuciones automáticas (flujo activo), no en las manuales.
