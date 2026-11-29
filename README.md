## Mark · backend y automatización

Hago la parte que no se ve: APIs, bases de datos, bots y scripts que te ahorran trabajo manual.
Trabajo sobre todo con **Python**, y también con Node.js cuando el proyecto lo pide.

### Qué tipo de trabajos hago

- **APIs REST** para apps y páginas web, con su base de datos y documentación.
- **Integraciones**: conectar tu tienda, formulario o CRM con Google Sheets, Mercado Pago, WhatsApp u otra API.
- **Bots** de Telegram y WhatsApp: avisos, respuestas automáticas, consultas.
- **Automatizar planillas**: leer Excel o CSV, limpiar datos y armar reportes listos para mandar.
- **Arreglos puntuales**: un script que dejó de andar, un error en el backend, una consulta SQL lenta.

### Proyectos

| Proyecto | Qué hace | Tecnología |
|---|---|---|
| [bot-whatsapp-atencion](https://github.com/markbackend/bot-whatsapp-atencion) | Bot de WhatsApp con la API oficial de Meta: responde preguntas frecuentes, muestra botones, respeta el horario y pasa a una persona avisándole al dueño | Python, WhatsApp Cloud API, FastAPI |
| [reporte-ventas-excel](https://github.com/markbackend/reporte-ventas-excel) | Toma una planilla de ventas y arma un reporte en Excel con resumen, gráficos y la lista de filas con errores | Python, pandas, openpyxl |
| [bot-telegram-recordatorios](https://github.com/markbackend/bot-telegram-recordatorios) | Bot que programa recordatorios y responde la cotización del dólar | Python, python-telegram-bot |
| [api-tareas](https://github.com/markbackend/api-tareas) | API de tareas con filtros, búsqueda y paginación | FastAPI, SQLAlchemy, SQLite |
| [CONTROL-CELULAR](https://github.com/markbackend/CONTROL-CELULAR) | Convierte el celular en un control de Xbox para la PC, por WiFi. Servidor propio, app web y app de Android | Python, WebSocket, JavaScript |

### Bases listas para los pedidos más comunes

Proyectos base, funcionando y con pruebas, que adapto a cada cliente. Así el trabajo arranca de algo probado
y no de cero. Cada uno se puede probar en un minuto con su demo, sin cuentas ni claves.

| Base | Para qué sirve | Tecnología |
|---|---|---|
| [plano-chatbot-ia-whatsapp](https://github.com/markbackend/plano-chatbot-ia-whatsapp) | Atención por WhatsApp con IA: responde con la información del negocio, sin inventar precios, y pasa a una persona cuando hace falta | Python, FastAPI, Claude / OpenAI |
| [plano-bandeja-meta-fb-ig-whatsapp](https://github.com/markbackend/plano-bandeja-meta-fb-ig-whatsapp) | Mensajes de Facebook, Instagram y WhatsApp en una sola bandeja, con respuestas automáticas | Python, FastAPI, Graph API de Meta |
| [plano-turnos-whatsapp](https://github.com/markbackend/plano-turnos-whatsapp) | Turnos por WhatsApp para peluquerías, consultorios o talleres: sacar, cambiar y cancelar, con recordatorios y panel de agenda | Python, FastAPI, WhatsApp Cloud API |
| [plano-ventas-catalogo-whatsapp](https://github.com/markbackend/plano-ventas-catalogo-whatsapp) | Venta por WhatsApp con catálogo, carrito y link de pago; el stock se edita en una planilla y se descuenta al confirmarse el pago | Python, FastAPI, WhatsApp Cloud API, Mercado Pago |
| [plano-whatsapp-audios-imagenes](https://github.com/markbackend/plano-whatsapp-audios-imagenes) | Atención por WhatsApp que entiende notas de voz y lee comprobantes o facturas en foto o PDF, con pase a una persona | Node.js, TypeScript, Express, Claude / OpenAI |
| [plano-leads-formulario-ia-crm](https://github.com/markbackend/plano-leads-formulario-ia-crm) | Leads de formularios y Meta Ads: primer mensaje por WhatsApp, calificación con IA, aviso al vendedor y carga en el CRM | Python, FastAPI, WhatsApp Cloud API, HubSpot / Pipedrive |
| [plano-chatbot-documentos-ia](https://github.com/markbackend/plano-chatbot-documentos-ia) | Chatbot que responde con los PDF, Word y la web del negocio, citando la fuente, en la web o por WhatsApp | Python, FastAPI, Claude / OpenAI |
| [plano-agente-ia-sistema-cliente](https://github.com/markbackend/plano-agente-ia-sistema-cliente) | Asistente por WhatsApp y web que consulta el sistema del negocio (stock, pedidos, saldos, turnos) y toma pedidos con confirmación del cliente | Python, FastAPI, Claude / OpenAI |
| [plano-informes-automaticos-ia](https://github.com/markbackend/plano-informes-automaticos-ia) | Informe semanal o mensual desde Excel, Sheets o SQL, en PDF y Word con gráficos y resumen de IA, enviado por email | Python, matplotlib, reportlab, Claude / OpenAI |
| [plano-mercadopago-pagos](https://github.com/markbackend/plano-mercadopago-pagos) | Link de pago y confirmación automática de cobros, con reembolsos | Python, FastAPI, Mercado Pago |
| [plano-mercadolibre-integracion](https://github.com/markbackend/plano-mercadolibre-integracion) | Stock y precios sincronizados con Mercado Libre, preguntas respondidas y aviso de ventas | Python, FastAPI, API de Mercado Libre |
| [plano-facturacion-electronica-arca](https://github.com/markbackend/plano-facturacion-electronica-arca) | Facturación electrónica con ARCA (ex AFIP) desde un sistema propio: CAE para facturas y notas A, B y C, y PDF con QR | Python, FastAPI, web services de ARCA |
| [plano-facturas-pdf-a-excel](https://github.com/markbackend/plano-facturas-pdf-a-excel) | Facturas AFIP en PDF a Excel, con control de CUIT y totales | Python, pdfplumber, Excel |
| [plano-google-calendar-sheets](https://github.com/markbackend/plano-google-calendar-sheets) | Turnos sincronizados con Google Calendar y planillas de Google Sheets que se llenan solas | Python, FastAPI, Google APIs |
| [plano-integraciones-webhooks](https://github.com/markbackend/plano-integraciones-webhooks) | Conecta tienda, pagos, formularios, CRM y planillas por webhooks, con reintentos y sin perder eventos; reemplaza Zapier o Make | Python, FastAPI, SQLite |
| [plano-scraping-a-excel-word-pdf](https://github.com/markbackend/plano-scraping-a-excel-word-pdf) | Datos de una web a Excel, Word o PDF, respetando las reglas del sitio | Python, httpx, BeautifulSoup |
| [plano-api-rest-node](https://github.com/markbackend/plano-api-rest-node) | Backend con usuarios, login y roles para una app o plataforma | Node.js, Express, SQLite |
| [plano-sistema-gestion-ordenes](https://github.com/markbackend/plano-sistema-gestion-ordenes) | Sistema web para talleres y servicio técnico: órdenes de trabajo, presupuesto que el cliente aprueba con un link y aviso por WhatsApp o email | Python, FastAPI, SQLite |
| [plano-monitoreo-iot-mqtt](https://github.com/markbackend/plano-monitoreo-iot-mqtt) | Panel de sensores por MQTT (nivel de tanques, temperatura, presión) con gráficos y alertas por Telegram, WhatsApp o email | Python, FastAPI, MQTT, ESP32 |
| [plano-auditoria-seguridad-web](https://github.com/markbackend/plano-auditoria-seguridad-web) | Revisión de seguridad de un sitio o API con permiso del dueño, con informe de qué arreglar y cómo | Python, httpx, PHP |

### Cómo trabajo

- Antes de empezar te confirmo qué voy a entregar y en cuánto tiempo.
- Todo va con instrucciones para usarlo y pruebas, así no dependés de mí para que funcione.
- Uso herramientas de IA para avanzar más rápido. Lo que entrego lo reviso y lo pruebo yo.

¿Tenés algo para automatizar o una API para armar? Escribime por [Workana](https://www.workana.com).
