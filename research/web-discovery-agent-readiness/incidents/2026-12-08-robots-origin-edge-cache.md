# robots.txt: an origin update hidden by a cached edge response

Date: 2026-12-08. Times below use America/Fortaleza (UTC−03:00), with UTC alongside.

## English

### Finding

A reproduced discrepancy between the origin and the public `robots.txt` was resolved by invalidating only the affected URLs. The cached response contained Cloudflare's explanatory Content Signals comments; the updated origin contained a sitemap declaration. This was not evidence of crawler blocking or a demonstrated Cloudflare product defect.

At baseline, the origin returned HTTP 404, while the edge returned HTTP 200 with 1,248 bytes of comments and no effective directives. The configuration was `is_robots_txt_managed=false`, `bot_preference_sync_enabled=false`, and `cf_robots_variant=policy_only`. Cloudflare documents a comments-only fallback for Free zones without an existing robots file [1]. Its presence does not establish that managed crawler restrictions are enabled.

Two earlier attempts produced HTTP 200 at the origin without the expected public content and were rolled back. Their cause was not captured sufficiently; the later cache diagnosis must not be retroactively assigned to them.

### Reproduction and correction

- **14:07:56 / 17:07:56 UTC:** a new attempt inherited restrictive file permissions from `umask 0077`. The origin returned 403, and the server diagnostic identified denied file access. This separate deployment error was rolled back before a public post-deployment check.
- **14:08:51 / 17:08:51 UTC:** publication with explicit mode `0644` produced origin HTTP 200 and a 46-byte UTF-8 file: `Sitemap: https://www.escossio.com/sitemap.xml`, followed by LF. The ordinary public URL still returned `HIT`, 1,248 bytes, `Age: 55`, and `Cache-Control: max-age=14400`. A unique query-string request returned `MISS` and the same 46 bytes as the origin; the expected virtual host recorded HTTP 200.
- **14:09:43–44 / 17:09:43–44 UTC:** after purging only the two HTTPS robots URLs, for the apex and `www` hostnames, ordinary URLs returned the correct file. Samples included `MISS` responses from GRU/GIG and a subsequent `HIT`. The Cloudflare robots reader recognized the sitemap for both hostnames. Bot settings remained unchanged.

The successful file's SHA-256 was:

```text
ad97e4e4c10bb5fc5c4c35abfebe76414de2f83118c930ce7029545c95d00aff
```

### Reusable procedure and limits

Compare status, body hash, effective directives and cache headers at the origin and public URL. Correlate the request with the intended virtual host. A query-string probe can distinguish cache variants, but acceptance must pass at the ordinary URL crawlers request. Validate file readability explicitly rather than relying on the publishing process's default permissions.

Cloudflare normally caches `robots.txt` [2]. The observed four-hour response header is evidence from this incident, not a documented TTL for `policy_only`. Its robots API reads and parses files; it does not configure sitemaps [3]. Google supports a standalone sitemap declaration and may retain its own robots cache [4]. Correct delivery establishes technical availability, not indexing, ranking or AI citation gains. The sampled locations do not prove simultaneous refresh of every edge location.

## Português do Brasil

### Diagnóstico

Uma divergência reproduzida entre a origem e o `robots.txt` público foi resolvida invalidando apenas as URLs afetadas. A resposta em cache continha comentários explicativos de Content Signals; a origem atualizada continha a indicação do sitemap. Isso não demonstrava bloqueio de robôs nem defeito do produto Cloudflare.

Na situação inicial, a origem respondia HTTP 404, enquanto a borda entregava HTTP 200 com 1.248 bytes de comentários, sem diretivas efetivas. A configuração apresentava `is_robots_txt_managed=false`, `bot_preference_sync_enabled=false` e `cf_robots_variant=policy_only`. A Cloudflare documenta esse fallback de comentários para zonas Free sem arquivo existente [1]. Sua presença não comprova restrições gerenciadas ativas.

Duas tentativas anteriores retornaram HTTP 200 na origem, sem refletir o conteúdo esperado publicamente, e foram revertidas. A causa não foi registrada suficientemente: o diagnóstico posterior de cache não deve ser aplicado retroativamente a elas.

### Reprodução e correção

- **14:07:56 / 17:07:56 UTC:** uma nova tentativa herdou permissões restritivas de `umask 0077`. A origem respondeu 403, com diagnóstico de acesso negado ao arquivo. Esse erro separado de publicação foi revertido antes da verificação pública posterior.
- **14:08:51 / 17:08:51 UTC:** o modo explícito `0644` corrigiu a leitura. A origem respondeu 200 com a linha `Sitemap:` acima, totalizando 46 bytes com LF e o hash informado. A URL pública normal ainda respondeu `HIT`, 1.248 bytes, `Age: 55` e `max-age=14400`. Uma consulta com parâmetro único respondeu `MISS`, com os mesmos 46 bytes; o virtual host esperado confirmou 200.
- **14:09:43–44 / 17:09:43–44 UTC:** a invalidação exclusiva das duas URLs HTTPS de robots, no domínio raiz e em `www`, corrigiu as respostas normais. Houve amostras `MISS` em GRU/GIG e `HIT` posterior. O leitor de robots da Cloudflare reconheceu o sitemap nos dois hosts. As configurações de robôs permaneceram intactas.

### Procedimento reutilizável e limites

Compare status, hash, diretivas efetivas e cabeçalhos de cache entre origem e URL pública. Correlacione a requisição com o virtual host correto. Parâmetros de diagnóstico ajudam a distinguir variantes de cache; a aprovação final precisa ocorrer na URL normal. Verifique explicitamente as permissões de leitura.

A Cloudflare normalmente armazena `robots.txt` em cache [2]. O cabeçalho observado de quatro horas não estabelece um TTL documentado para `policy_only`. A API de robots apenas lê e interpreta o arquivo [3]. A linha de sitemap é suportada pelo Google, que mantém seu próprio cache [4]. Disponibilidade técnica não comprova indexação, melhoria de posição ou citações por IA. As amostras não demonstram atualização simultânea de toda a rede.

## Primary references / Referências primárias

1. [Cloudflare: Content Signals Policy and the comments-only fallback](https://blog.cloudflare.com/content-signals-policy/).
2. [Cloudflare: default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/).
3. [Cloudflare API: get robots.txt rules](https://developers.cloudflare.com/api/resources/ai_audit/subresources/robots/methods/get/).
4. [Google: robots.txt specification, sitemap field and caching](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec).
