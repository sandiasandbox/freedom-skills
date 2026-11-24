---
name: scrapling-web-scraping
description: "Adaptive web scraping with anti-bot handling."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: []
---

# Scrapling Web Scraping — v0.4.9



Framework de alta performance para scraping con bypass anti-bot (Cloudflare Turnstile), Spiders Scrapy-like, CLI, MCP server, y parseo adaptativo.

**Repo**: https://github.com/D4Vinci/Scrapling

## Configuración del Entorno

- **Venv**: `$HOME/automatizaciones/scrapling_env`
- **Python**: `$HOME/automatizaciones/scrapling_env/bin/python3`
- **Versión**: 0.4.9 (actualizada Jun 2026)

## CLI (nuevo en v0.4)

Sin código — extracción directa desde terminal:

```bash
# HTTP básico
scrapling extract get "https://ejemplo.com" "resultado.txt"

# Stealthy (Cloudflare bypass)
scrapling extract stealthy-fetch "https://sitio-protegido.com" "data.md"

# Fetch dinámico (JS/React)
scrapling extract fetch "https://spa-ejemplo.com" "output.html"
```

Formatos output: `.txt`, `.md`, `.html`.

## Fetchers

### 1. StealthyFetcher — Cloudflare bypass (nuevo en v0.4)
Bypass Turnstile e interstitial de Cloudflare out of the box.

```python
from scrapling.fetchers import StealthyFetcher, StealthySession

# One-off
page = StealthyFetcher.fetch('https://nopecha.com/demo/cloudflare')
data = page.css('#padded_content a').getall()

# Con sesión persistente (mantiene browser abierto)
with StealthySession(headless=True, solve_cloudflare=True) as session:
    page = session.fetch('https://sitio-protegido.com')
    data = page.css('.clase-elemento').getall()
```

### 2. DynamicFetcher — Sitios JS/React/Vue
Renderiza con Playwright, espera network idle.

```python
from scrapling.fetchers import DynamicFetcher, DynamicSession

# One-off
page = DynamicFetcher.fetch('https://quotes.toscrape.com/')
data = page.xpath('//span[@class="text"]/text()').getall()

# Con sesión
with DynamicSession(headless=True, network_idle=True) as session:
    page = session.fetch('https://spa-site.com', load_dom=False)
    data = page.css('.resultado').getall()
```

### 3. Fetcher HTTP básico
Requests con TLS fingerprint impersonation + HTTP/3.

```python
from scrapling.fetchers import Fetcher, FetcherSession

page = Fetcher.get('https://quotes.toscrape.com/')
quotes = page.css('.quote .text::text').getall()

# Con sesión
with FetcherSession(impersonate='chrome') as session:
    page = session.get('https://quotes.toscrape.com/', stealthy_headers=True)
```

## Spiders — Crawling completo (nuevo en v0.4)

Scrapy-like con pause/resume, concurrencia configurable, export a JSON.

```python
from scrapling.spiders import Spider, Response

class QuotesSpider(Spider):
    name = 'quotes'
    start_urls = ['https://quotes.toscrape.com/']
    crawler_concurrency = 10

    async def parse(self, response: Response):
        for quote in response.css('.quote'):
            yield {
                'text': quote.css('.text::text').get(),
                'author': quote.css('.author::text').get(),
            }

# Ejecutar
result = QuotesSpider.run()

# Exportar
result.items.to_json('quotes.json')
result.items.to_jsonl('quotes.jsonl')

# Streaming (nuevo)
async for item in result.stream():
    print(item)

# Pause/Resume: Ctrl+C guarda estado, re-ejecutar con mismo crawldir retoma
```

## Scraping Adaptativo

Cuando el sitio cambia el HTML, Scrapling relocaliza elementos por similitud:

```python
# Guarda estructura de referencia
elements = page.css('.precio', auto_save=True)

# Tras cambio en la web — lo encuentra igual
elements = page.css('.precio', adaptive=True)

# Buscar elementos similares (nuevo)
similar = page.find_similar(elemento_referencia)
```

## MCP Server (nuevo en v0.4)

Servidor MCP integrado para AI-assisted scraping (Claude, Cursor, etc.)

```bash
scrapling mcp
```

Extrae contenido específico antes de pasarlo al LLM, reduciendo tokens.

## Proxy Rotation

```python
from scrapling.fetchers import StealthySession
from scrapling.utilities import ProxyRotator

rotator = ProxyRotator(
    proxies=['http://proxy1:port', 'http://proxy2:port'],
    strategy='cyclic'  # o 'custom'
)

with StealthySession(proxy=rotator) as session:
    page = session.fetch('https://sitio.com')
```

## Interactive Shell (nuevo)

```bash
scrapling shell
# IPython-based, shortcuts, curl-to-scrapling conversion
```

## Flujo: códigos promocionales en checkouts JS

1. Abre la URL exacta del checkout y conserva sus parámetros de producto, correo y vehículo; no pruebes el cupón en otro slug o pack porque las campañas suelen restringirse por `productId`.
2. Extrae los chunks JavaScript cargados por la página y busca `discountCode`, `validateCode`, `findCode`, `billingDiscountApiUrl` y `/validation`; el bundle suele revelar el endpoint interno y la lista de productos permitidos aunque el HTML no la muestre.
3. Consulta primero el registro público del código (`/api/discount/codes/<código>` cuando el frontend lo exponga) para obtener estado de campaña, porcentaje/monto, fechas, límite de usos y `allowed_products`. Luego valida explícitamente el código contra el `productId` seleccionado usando la ruta de validación que indique el bundle (normalmente `/codes/<código>/validation?products=<ids>`).
4. Descubre candidatos en este orden: URLs indexadas con `descuento=` o `codigo=`, páginas oficiales y campañas visibles; después prueba variantes plausibles en lotes pequeños. Deduplica candidatos y registra cada resultado como válido, vencido, inactivo, no encontrado o incompatible.
5. Verifica el descuento en el resumen renderizado del checkout antes de afirmar que sirve. Si solo responde el endpoint de consulta pero no se confirma el total final, dilo como “registrado” y no como “aplicable”.
6. Entrega el código, descuento, producto compatible, vigencia y precio final; si hay pack preseleccionado, calcula y muestra también la alternativa “solo producto” para evitar que el usuario pague por un adicional no solicitado.

Valida una campaña pública con la ruta que ya usa el frontend y dentro del alcance que autorice el operador; documenta las consultas realizadas.

## Pitfalls & Tips

- **Sistema**: Playwright requiere `python3 -m playwright install --with-deps chromium` con sudo si falta
- **Adaptive**: usar `auto_save=True` en la primera corrida para que aprenda la estructura
- **Spiders**: usar `crawler_concurrency` entre 5-10 para evitar bans
- **StealthySession**: si no resuelve Cloudflare, probar `google_search=True` (simula búsqueda desde Google)
- **MCP**: correr `scrapling mcp` en background para usar desde Cursor/Claude
- **Cupones**: no confundas que `/codes/<código>` devuelva una campaña con que el checkout la acepte; estado, fecha y `allowed_products` deben coincidir con el producto seleccionado y el total final debe reflejar el descuento.
