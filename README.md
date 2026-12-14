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
