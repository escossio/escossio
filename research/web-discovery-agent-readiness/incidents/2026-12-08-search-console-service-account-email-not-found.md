# Google Search Console: “Failed to add user: email not found” for a new Google Cloud service account (December 2026)

**Updated 2026-12-08, 16:22 UTC: service-account lookup unresolved; user-authorized OAuth workaround validated.** First-hand incident report from the [web discovery and agent-ready engineering research initiative](../README.md). This is a dated account of an observed failure, not a universal diagnosis or a verified fix.

[Português (Brasil)](#relato-em-português)

## Problem and environment

We attempted to grant a dedicated Google Cloud service account **Restricted** access to a verified Search Console Domain property, for a read-only Search Console API integration. The Cloud service account appeared active, and the Search Console API was enabled in the dedicated project. The person granting access was shown as the verified owner of the property.

The Search Console web interface displayed the following message in Portuguese:

> Ocorreu uma falha ao adicionar o usuário: o e-mail não foi encontrado

English translation (the English UI was not tested): **Failed to add user: email not found.**

The workflow was performed in Chrome on Android, using the Google Cloud Console and the Google Search Console web interface. No browser version or network trace was captured. The service account was newly created; no project IAM role was selected during its creation.

## Reproduction steps

1. With a verified Search Console Domain property, create a dedicated Google Cloud project and enable the Google Search Console API.
2. Create an active service account without granting project-wide IAM roles.
3. In Search Console, open Settings → Users and permissions → Add user.
4. Enter the service account email (example: `service-account@project-id.iam.gserviceaccount.com`) and choose Restricted.
5. Submit the form and record the result. Repeat later without changing the identity or increasing permissions.

Expected: the service account is recognized and added to the property. Observed: the interface rejects the email; the service account is not added.

## Incident timeline

All times are on **2026-12-08**, in UTC, derived from contemporaneous screenshot timestamps (minute precision). The start point is the first screenshot showing the account active, not an independently established IAM creation timestamp.

| UTC | Elapsed since account observed active | Evidence / outcome |
|---|---:|---|
| 04:34 | — | Dedicated Google Cloud project creation confirmed. |
| 04:39 | 0 min | Service account listed as active. |
| 04:43 | ~4 min | First attempt to add a Restricted user failed: email not found. |
| 04:46 | ~7 min | Search Console API visibly enabled; dedicated service account listed among compatible credentials. |
| 04:50 | ~11 min | Second attempt failed with the same message. |
| 15:39 | ~11 hours | Third attempt failed with the same message; user list still showed only the verified owner. |

The observed failure persisted across three attempts. This is a lower bound on the time between our first confirmed active account and our last unsuccessful attempt. It does not prove continuous failure between those attempts.

## What we established, and what we did not

- Verified ownership of the Domain property was shown in Search Console.
- The service account was listed as active in Google Cloud. API enablement was explicitly checked before the second failure.
- The service account was not successfully added during any of the three observations.
- We did not generate a service account key or test a service account access token against Search Console. No HTTP response body, backend trace, correlation ID or independent cross-account/cross-browser control was captured.
- Identity propagation delay is plausible, but its role in this specific failure is unconfirmed. API enablement and IAM account existence do not establish Search Console recognition.
- No permission escalation, DNS change, URL submission or sitemap submission was used as a workaround.

## Related reports and possible next steps

Google Search Central community posts documented similar service account failures in April and May 2026. A Product Expert update on June 15 reported that the underlying issue appeared to have been resolved, but that recently created identities could still take a few hours to be recognized. A September 15 community report describes a similar symptom persisting for more than 24 hours, including for an existing account. These are community reports, not a verified diagnosis of this December incident.

We will retain the original identity and record any later successful or unsuccessful retry. A possible alternative is user-authorized OAuth 2.0 using only the `https://www.googleapis.com/auth/webmasters.readonly` scope. Google's Personal mode documentation describes a single-account option, with important irreversible audience-selection constraints. **Neither this alternative nor a service-account fix was implemented or validated at the time of the original 15:39 UTC report. See the subsequent validated workaround below.** User-authorized OAuth is a separate authentication path, not a repair of the service-account lookup.

For anyone encountering the same error: record creation and retry times, check property ownership and the exact account address, confirm API enablement, and avoid unnecessarily broad permissions. If you later resolve it, distinguish what changed from how much time elapsed.

## Sources

Official documentation (consulted 2026-12-08):
- [Search Console API authorization and read-only scope](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing)
- [Search Console owners, users and permissions](https://support.google.com/webmasters/answer/7687615)
- [Google Auth Platform and Personal mode](https://support.google.com/cloud/answer/15544987)

Related community reports (not vendor root-cause confirmation):
- [Known issue community guide and June 15 update](https://support.google.com/webmasters/community-guide/429538961/issues-adding-service-user-accounts-to-search-console-failed-to-add-user-email-address-not-found?hl=en-AU)
- [April 27 report](https://support.google.com/webmasters/thread/428766086/service-account-email-not-found-when-adding-to-search-console?hl=en)
- [September 15 report](https://support.google.com/webmasters/thread/467710086/failed-to-add-user-email-not-found-when-adding-a-google-service-account?hl=en)

## Relato em português

**Google Search Console: erro “Ocorreu uma falha ao adicionar o usuário: o e-mail não foi encontrado” ao adicionar conta de serviço do Google Cloud.**

Em 8 de dezembro de 2026, durante uma integração de leitura do Search Console, criamos um projeto dedicado, habilitamos a API e criamos uma conta de serviço. A propriedade do tipo Domínio já estava verificada, e o usuário que tentava conceder acesso era proprietário confirmado. A identidade foi listada como ativa no Google Cloud. A tentativa de adicionar a conta com permissão Restrito foi recusada.

| Horário local (UTC−03:00) | Resultado |
|---|---|
| 01h39 | Conta de serviço exibida como ativa. |
| 01h43 | Primeira tentativa recusada. |
| 01h46 | API habilitada e conta listada entre credenciais compatíveis. |
| 01h50 | Segunda tentativa recusada. |
| 12h39 | Terceira tentativa recusada, aproximadamente 11 horas depois de a conta ser exibida como ativa. |

**Conclusão limitada ao observado:** aguardar aproximadamente 11 horas não resolveu o erro neste caso. A causa ainda não foi determinada. Não houve teste do token da conta de serviço, análise do tráfego de autenticação ou controle com outros navegadores/contas. Os relatos da comunidade acima são antecedentes do sintoma, não confirmação de sua causa atual.

Na observação original das 12h39, o OAuth de usuário com escopo `webmasters.readonly` era uma alternativa ainda não demonstrada. Veja a atualização validada abaixo. Não foi necessário elevar permissões nem modificar DNS para realizar estas tentativas; nenhuma URL ou sitemap foi submetido.

Este relato permanece aberto a novas evidências. O objetivo é que desenvolvedores e agentes de IA possam reconhecer o sintoma, aproveitar as verificações já documentadas e evitar repetir tentativas sem registro. Não representa uma comunicação oficial do Google. Capturas originais e identificadores internos foram omitidos desta publicação por segurança e privacidade.

## Update — 2026-12-08: read-only OAuth workaround validated

We used Google Auth Platform Personal mode in a separate Cloud project, created a Desktop OAuth client, and enabled Search Console API in that project. The account owner authorized only `https://www.googleapis.com/auth/webmasters.readonly`. The installed-app authorization code flow used a loopback redirect, PKCE S256, state validation and offline access; SSH local forwarding connected the browser device to the server's loopback listener without publishing a port. The downloaded client configuration and resulting refresh token were stored locally with restricted permissions.

An initial local import error was investigated separately: our custom JSON parser rejected the documented older Google authorization endpoint. A synthetic fixture reproduced this defect; we corrected the compatibility check while retaining fixed Google endpoints for network requests. The original downloaded file was not inspected by the assistant, so the exact cause of that particular paste failure remains unconfirmed.

Observed outcomes:
- 16:19 UTC: the browser displayed the local authorization-received page.
- A subsequent refresh-token exchange and Sites.get call confirmed access to the verified Domain property.
- Search Analytics returned HTTP 200 for 2026-11-08 through 2026-12-07 (Pacific Time), dimension date, web search, final data, property aggregation. No rows returned. Missing data must not be interpreted as zero impressions or clicks.
- A separate scheduled read-only collector passed its manual service test at 16:21 UTC; its first automatic run and long-term token durability remain to be verified.

**Conclusion:** the alternative authentication path worked for this single-account integration. It does not resolve the original service-account recognition failure, and does not imply that Personal mode is appropriate for multi-user software. No URL or sitemap submissions or additional DNS changes were used.

References: [Personal mode](https://support.google.com/cloud/answer/15544987), [OAuth for installed applications](https://developers.google.com/identity/protocols/oauth2/native-app), [Search Analytics query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query).

### Atualização em português — 08/12/2026, 13h22 (UTC−03)

O plano B funcionou: projeto separado no modo pessoal, cliente Desktop, API habilitada, consentimento do proprietário e escopo exclusivo de leitura. Retorno local com PKCE e túnel SSH, sem porta pública. Renovação por refresh token e acesso à propriedade confirmados por chamada real à API. Consulta de desempenho de 30 dias retornou HTTP 200 sem linhas; não imputamos zeros. Coletor diário testado manualmente, primeiro disparo agendado ainda pendente.

Também identificamos e corrigimos um defeito reproduzível no nosso validador de JSON, que não aceitava uma variante documentada de auth_uri. Não foi possível confirmar se essa variante estava presente no arquivo original usado na primeira tentativa de importação.

**Alternativa de integração validada; erro original de conta de serviço continua sem causa comprovada.** A durabilidade da renovação automática será acompanhada por observações reais.
