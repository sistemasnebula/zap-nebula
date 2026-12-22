# Rotas da API NS-Zap / GOWA v10.8.0

Guia das rotas REST disponíveis neste servidor e de como chamá-las. A fonte da verdade do contrato é o código em `src/ui/rest/` e a especificação em [`docs/openapi.yaml`](openapi.yaml).

Versão do app: **v10.8.0**.

## Como chamar a API

### URL base

| Ambiente | Exemplo |
| --- | --- |
| Local (`docker-compose.local.yml`) | `http://localhost:3600` |
| Compose padrão | `http://localhost:3500` |
| Processo direto | `http://localhost:3000` |

Se `APP_BASE_PATH=/gowa`, prefixe as rotas da API: `http://localhost:3000/gowa/devices`. A rota `/health` **não** usa esse prefixo.

### Autenticação

Quando `APP_BASIC_AUTH` está definido, quase todas as rotas exigem Basic Auth:

```http
Authorization: Basic base64(usuario:senha)
```

```sh
curl -u "$USUARIO:$SENHA" http://localhost:3600/app/info
```

Rotas públicas:

- `GET /health`
- `GET /statics/...` (a menos que `APP_STATICS_REQUIRE_AUTH=true`)
- `POST /chatwoot/webhook` e `POST /chatwoot/webhook/:device_id` (quando o Chatwoot está ligado; exigem o segredo do webhook)

`HTTP 401` significa falha de autenticação da API.

### Dispositivo (`X-Device-Id`)

Rotas de envio, chat, mensagem, grupo, usuário, chamada e newsletter são **por dispositivo**. Envie o slot no header:

```http
X-Device-Id: minha-loja
```

Também aceita `?device_id=minha-loja`. Se existir só um dispositivo, o servidor pode usá-lo como padrão. Com vários slots, o header é obrigatório.

As rotas `/devices...`, `/app/info`, `/app/metrics` e `/metrics` **não** exigem `X-Device-Id`.

Erros comuns:

| HTTP | Código | Significado |
| --- | --- | --- |
| 400 | `DEVICE_ID_REQUIRED` | Faltou o dispositivo e há mais de um slot |
| 404 | `DEVICE_NOT_FOUND` | O `device_id` não existe |
| 409 | `DEVICE_NOT_READY` | O slot precisa parear ou reconectar |

### Envelope de resposta

Sucesso:

```json
{
  "status": 200,
  "code": "SUCCESS",
  "message": "Success send text",
  "results": {}
}
```

Listas paginadas devolvem `results.data` e `results.pagination` (`limit`, `offset`, `total`). O padrão das listas de chat/mensagem é 25 itens.

### Telefone e JID

O campo `phone` aceita:

- número internacional sem `+`: `5511999999999`
- JID de usuário: `5511999999999@s.whatsapp.net`
- grupo: `1203630...@g.us`
- canal: `1203630...@newsletter`
- status: `status@broadcast`

### Agendamento

Quase todo `POST /send/*` aceita envio imediato ou agendado. Inclua:

| Campo | Uso |
| --- | --- |
| `scheduled_at` | RFC3339 futuro. Omitido = envio imediato |
| `timezone` | Fuso IANA, por exemplo `America/Sao_Paulo` |
| `recurrence` | `daily`, `weekly`, `monthly` quando houver recorrência |
| `weekdays` | Dias da semana na recorrência semanal |
| `day_of_month` | Dia do mês na recorrência mensal |
| `end_at` | Fim da recorrência |
| `occurrence_limit` | Máximo de disparos |

`POST /send/interactive` é só imediato.

### Idempotência

Envie `Idempotency-Key` em POSTs de envio e Blast para evitar duplicar a mesma operação. Em Blast, a chave não pode ser vazia nem repetida no mesmo request.

---

## Fluxo mínimo para usar a API

1. Confirme que o processo está no ar: `GET /health`
2. Crie um slot: `POST /devices`
3. Pareie: `GET /devices/{device_id}/login` (QR) ou `POST /devices/{device_id}/login/code`
4. Espere `logged_in`: `GET /devices/{device_id}/status`
5. Envie mensagens com `X-Device-Id`

```sh
BASE=http://localhost:3600
AUTH=nsadmin:102030
DEVICE=loja-1

# 1. Saúde
curl "$BASE/health"

# 2. Criar slot
curl -u "$AUTH" -H "Content-Type: application/json" \
  -d "{\"device_id\":\"$DEVICE\"}" \
  "$BASE/devices"

# 3. QR Code
curl -u "$AUTH" "$BASE/devices/$DEVICE/login"

# 4. Status
curl -u "$AUTH" "$BASE/devices/$DEVICE/status"

# 5. Texto
curl -u "$AUTH" -H "Content-Type: application/json" -H "X-Device-Id: $DEVICE" \
  -d '{"phone":"5511999999999","message":"Olá"}' \
  "$BASE/send/message"
```

No login por QR, abra `results.qr_link` e leia o código no WhatsApp em **Aparelhos conectados**.

---

## 1. Saúde, app e arquivos

| Método | Rota | Auth | Dispositivo | Uso |
| --- | --- | --- | --- | --- |
| GET | `/health` | Não | Não | Probe. `OK` ou `Service Unavailable` |
| GET | `/` | Sim | Não | Dashboard gowa-ui, ou JSON se a UI estiver desligada |
| GET | `/app/info` | Sim | Não | Versão, limites, flags (`blast_sends`, `voice_calls`, `labels`, etc.) |
| GET | `/app/metrics` | Sim | Não | Memória, CPU, tamanho de mídia e storages |
| GET | `/metrics` | Sim | Não | Métricas Prometheus |
| GET | `/statics/...` | Condicional | Não | QR, uploads e mídia baixada |

Leia `/app/info` antes de ligar recursos opcionais no cliente. Flags ausentes significam recurso indisponível.

---

## 2. Dispositivos

Não usam `X-Device-Id`. O slot vai no path.

| Método | Rota | Uso |
| --- | --- | --- |
| GET | `/devices` | Lista slots. Query: `limit`, `offset`, `include_sender_ref=true` |
| POST | `/devices` | Cria slot. Body: `device_id`, `proxy_url`, webhook |
| GET | `/devices/{device_id}` | Detalhe do slot |
| DELETE | `/devices/{device_id}` | Remove o slot |
| GET | `/devices/{device_id}/login` | Inicia pareamento por QR. Devolve `qr_link` e `qr_duration` |
| POST | `/devices/{device_id}/login/code` | Pareamento por código. Body JSON: `{"phone":"5511999999999"}` |
| POST | `/devices/{device_id}/logout` | Desconecta a sessão WhatsApp |
| POST | `/devices/{device_id}/reconnect` | Reconecta um slot já pareado |
| GET | `/devices/{device_id}/status` | `disconnected`, `connecting`, `connected`, `logged_in` |
| GET | `/devices/{device_id}/passkey` | Desafio WebAuthn do pareamento por passkey |
| POST | `/devices/{device_id}/passkey/response` | Envia a assertion WebAuthn |
| POST | `/devices/{device_id}/passkey/confirm` | Confirma o código mostrado no celular |
| GET | `/devices/{device_id}/webhook` | Lê webhook do dispositivo |
| PATCH | `/devices/{device_id}/webhook` | Atualiza URL, eventos e segredo. Campos omitidos permanecem |
| GET | `/devices/{device_id}/proxy` | Lê proxy de saída (credenciais mascaradas) |
| PUT | `/devices/{device_id}/proxy` | Define `proxy_url`. Vazio volta ao `WHATSAPP_PROXY` |
| POST | `/devices/{device_id}/proxy/check` | Testa o proxy |

Login por código:

```sh
curl -u "$AUTH" -H "Content-Type: application/json" \
  -d '{"phone":"5511999999999"}' \
  "$BASE/devices/$DEVICE/login/code"
```

Digite `results.pair_code` no celular.

Estados úteis de `GET /devices/{id}/status`: só envie mensagem quando o estado for `logged_in`.

---

## 3. Envio de mensagens

Todas exigem `X-Device-Id`. JSON ou `multipart/form-data`, conforme o tipo.

Campos comuns de `BaseRequest`: `phone`, `duration` (mensagens temporárias, em segundos), `is_forwarded`, e os campos de agendamento.

| Método | Rota | Campos principais |
| --- | --- | --- |
| POST | `/send/message` | `phone`, `message`. Opcional: `reply_message_id`, `mentions`, `background_color`, `text_color`, `font` |
| POST | `/send/image` | `phone` + `image` (arquivo) ou `image_url`. Opcional: `caption`, `view_once`, `hd`, `compress` |
| POST | `/send/video` | `phone` + `video` ou `video_url`. Opcional: `caption`, `view_once`, `hd`, `gif_playback` |
| POST | `/send/audio` | `phone` + `audio` ou `audio_url`. `ptt=true` envia como áudio de voz |
| POST | `/send/file` | `phone` + `file` ou `file_url`. Opcional: `caption` |
| POST | `/send/sticker` | `phone` + `sticker` ou `sticker_url` |
| POST | `/send/contact` | `phone`, `contact_name`, `contact_phone` |
| POST | `/send/link` | `phone`, `link`, `caption`. Opcional: preview (`preview_title`, `preview_description`, `preview_thumbnail_url`) |
| POST | `/send/location` | `phone`, `latitude`, `longitude`. Opcional: `name`, `address` |
| POST | `/send/poll` | `phone`, `question`, `options`, `max_answer` |
| POST | `/send/presence` | `type`: `available` ou `unavailable` |
| POST | `/send/chat-presence` | `phone`, `action`: `start` / `stop` (digitando) |
| POST | `/send/interactive` | Experimental. `phone`, `body`, `buttons` ou `cards`. Ver [interactive-messages.md](interactive-messages.md) |

Texto:

```sh
curl -u "$AUTH" -H "Content-Type: application/json" -H "X-Device-Id: $DEVICE" \
  -d '{"phone":"5511999999999","message":"Pedido confirmado","reply_message_id":"3EB0..."}' \
  "$BASE/send/message"
```

Imagem:

```sh
curl -u "$AUTH" -H "X-Device-Id: $DEVICE" \
  -F "phone=5511999999999" \
  -F "caption=Segue o comprovante" \
  -F "image=@/caminho/foto.jpg" \
  "$BASE/send/image"
```

Agendar texto:

```sh
curl -u "$AUTH" -H "Content-Type: application/json" -H "X-Device-Id: $DEVICE" \
  -d '{"phone":"5511999999999","message":"Lembrete","scheduled_at":"2026-12-23T12:00:00Z","timezone":"America/Sao_Paulo"}' \
  "$BASE/send/message"
```

A resposta de envio traz o `message_id` usado depois em `/message/{message_id}/...`.

Para status, use `phone=status@broadcast`. `allow_reshare` vale só nesse destino.

---

## 4. Agendamentos

| Método | Rota | Uso |
| --- | --- | --- |
| GET | `/send/schedules` | Lista. Query: `status`, `search`, `message_type`, `limit`, `offset` |
| GET | `/send/schedules/{schedule_id}` | Detalhe |
| POST | `/send/schedules/{schedule_id}/pause` | Pausa |
| POST | `/send/schedules/{schedule_id}/resume` | Retoma |
| POST | `/send/schedules/{schedule_id}/cancel` | Cancela |

O agendamento nasce no próprio `POST /send/*` quando `scheduled_at` vem preenchido.

---

## 5. Blast (CSV)

Só REST. Multipart. Exige `X-Device-Id`. Confira `results.blast_sends` em `/app/info`.

| Método | Rota | Uso |
| --- | --- | --- |
| POST | `/send/blasts/preview` | Valida o CSV e devolve prévia. Com conta pareada, a prévia completa traz `sender_ref` |
| POST | `/send/blasts` | Cria a campanha. Aceita `sender_ref` da prévia |
| GET | `/send/blasts` | Lista campanhas |
| GET | `/send/blasts/{id}` | Detalhe |
| GET | `/send/blasts/{id}/recipients` | Destinatários |
| POST | `/send/blasts/{id}/pause` | Pausa |
| POST | `/send/blasts/{id}/resume` | Retoma |
| POST | `/send/blasts/{id}/cancel` | Cancela |

Campos do formulário: `recipients_csv` (obrigatório), `name`, `message_type` (`text`, `image`, `video`, `file`), `template`, `interval_seconds` (2 a 60), `scheduled_at`, `timezone`, `sender_ref`, e no máximo um anexo com o mesmo nome de `message_type`.

```sh
curl -u "$AUTH" -H "X-Device-Id: $DEVICE" \
  -F "recipients_csv=@contatos.csv" \
  -F "message_type=text" \
  -F "template=Olá {{nome}}" \
  "$BASE/send/blasts/preview"
```

No Blast, `+` no `X-Device-Id` é literal. Use `%20` e `%2B`.

---

## 6. Mensagens já existentes

O `phone` no body/query é o chat da mensagem. `message_id` vai no path.

| Método | Rota | Uso |
| --- | --- | --- |
| POST | `/message/{message_id}/reaction` | Reage. Body: `phone`, `emoji`. Emoji vazio remove a reação |
| POST | `/message/{message_id}/revoke` | Apaga para todos |
| POST | `/message/{message_id}/delete` | Apaga só neste aparelho / histórico local |
| POST | `/message/{message_id}/update` | Edita texto ou legenda. Body: `phone`, `message`. Opcional: `link`, `media_type` |
| POST | `/message/{message_id}/read` | Marca como lida |
| POST | `/message/{message_id}/played` | Marca áudio como ouvido |
| POST | `/message/{message_id}/star` | Favorita |
| POST | `/message/{message_id}/unstar` | Remove favorito |
| POST | `/message/{message_id}/pin` | Fixa. `duration`: `86400`, `604800` ou `2592000`. Omitido = 7 dias |
| POST | `/message/{message_id}/unpin` | Desafixa |
| POST | `/message/{message_id}/forward` | Encaminha para outro `phone` |
| POST | `/message/{message_id}/poll-vote` | Vota. Body: `phone`, `options` |
| GET | `/message/{message_id}/download` | Baixa mídia. Query: `phone`. Devolve `file_url` |

```sh
curl -u "$AUTH" -H "Content-Type: application/json" -H "X-Device-Id: $DEVICE" \
  -d '{"phone":"5511999999999","emoji":"👍"}' \
  "$BASE/message/3EB0ABCDEF/reaction"
```

---

## 7. Chats e etiquetas

| Método | Rota | Uso |
| --- | --- | --- |
| GET | `/chats` | Lista conversas. Query: `limit`, `offset`, `search`, `has_media`, `archived`, `label_id`, `include_labels` |
| GET | `/chat/{chat_jid}/messages` | Histórico. Query: `limit`, `offset`, `start_time`, `end_time`, `media_only`, `is_from_me`, `search`, `include_labels` |
| POST | `/chat/{chat_jid}/history` | Pede mais histórico ao celular. Body: `count` |
| POST | `/chat/{chat_jid}/pin` | Body: `{"pinned":true}` |
| POST | `/chat/{chat_jid}/archive` | Body: `{"archived":true}` |
| POST | `/chat/{chat_jid}/read` | Body: `{"read":true}` ou `false` para não lida |
| POST | `/chat/{chat_jid}/mute` | Body: `muted` obrigatório. `duration_seconds`: `28800`, `604800` ou `0` |
| POST | `/chat/{chat_jid}/disappearing` | Body: `timer_seconds` |
| POST | `/chat/{chat_jid}/delete` | Remove o chat local |
| POST | `/chat/{chat_jid}/label` | Body: `label_id`, `labeled` |
| GET | `/labels` | Lista etiquetas |
| POST | `/labels` | Cria etiqueta |
| PATCH | `/labels/{label_id}` | Atualiza etiqueta |
| DELETE | `/labels/{label_id}` | Apaga etiqueta |

`chat_jid` deve ir URL-encoded, por exemplo `5511999999999%40s.whatsapp.net`.

Por padrão, listas REST **omitem** `labels`. Peça `include_labels=true` quando o cliente precisar dos IDs. O filtro `label_id` funciona mesmo sem essa flag.

```sh
curl -u "$AUTH" -H "X-Device-Id: $DEVICE" \
  "$BASE/chats?limit=25&offset=0"

curl -u "$AUTH" -H "X-Device-Id: $DEVICE" \
  "$BASE/chat/5511999999999%40s.whatsapp.net/messages?limit=50"
```

---

## 8. Usuário e contatos

| Método | Rota | Uso |
| --- | --- | --- |
| GET | `/user/info` | Perfil. Query: `phone` |
| GET | `/user/check` | Query: `phone`. `results.is_on_whatsapp` |
| GET | `/user/avatar` | Query: `phone`, `is_preview`, `is_community` |
| POST | `/user/avatar` | Troca a foto. Multipart: `avatar` |
| DELETE | `/user/avatar` | Remove a foto |
| POST | `/user/about` | Atualiza o recado |
| POST | `/user/pushname` | Body: `push_name` |
| GET | `/user/business-profile` | Perfil comercial. Query: `phone` |
| GET | `/user/my/privacy` | Privacidade da conta |
| GET | `/user/my/contacts` | Contatos |
| GET | `/user/my/contacts/detailed` | Contatos com nome salvo, push name e nome comercial |
| GET | `/user/my/groups` | Grupos. Query: `search`, `limit`, `offset`, `participants` |
| GET | `/user/my/newsletters` | Canais seguidos |
| GET | `/user/my/blocklist` | Bloqueados |
| POST | `/user/block` | Body: `phone` |
| POST | `/user/unblock` | Body: `phone` |
| POST | `/user/presence/subscribe` | Query: `phone`. Passa a receber presença desse contato |

```sh
curl -u "$AUTH" -H "X-Device-Id: $DEVICE" \
  "$BASE/user/check?phone=5511999999999"
```

---

## 9. Grupos

| Método | Rota | Uso |
| --- | --- | --- |
| POST | `/group` | Cria. Body: `title`, `participants` |
| GET | `/group/info` | Query: `group_id` |
| GET | `/group/info-from-link` | Query: `link` |
| POST | `/group/join-with-link` | Body: `link` |
| POST | `/group/leave` | Body: `group_id` |
| GET | `/group/participants` | Query: `group_id`, `limit`, `offset` |
| GET | `/group/participants/export` | Exporta participantes |
| POST | `/group/participants` | Adiciona. Body: `group_id`, `participants`. Opcional: `send_invite`, `invite_caption` |
| POST | `/group/participants/remove` | Remove |
| POST | `/group/participants/promote` | Promove a admin |
| POST | `/group/participants/demote` | Rebaixa admin |
| GET | `/group/participant-requests` | Pedidos de entrada. Query: `group_id` |
| POST | `/group/participant-requests/approve` | Aprova |
| POST | `/group/participant-requests/reject` | Recusa |
| POST | `/group/photo` | Multipart: `group_id`, `photo`. Sem arquivo, remove a foto |
| POST | `/group/name` | Body: `group_id`, `name` |
| POST | `/group/topic` | Body: `group_id`, `topic` |
| POST | `/group/locked` | Body: `group_id`, `locked` |
| POST | `/group/announce` | Body: `group_id`, `announce` |
| POST | `/group/member-add-mode` | Quem pode adicionar membros |
| POST | `/group/join-approval` | Liga/desliga aprovação de entrada |
| GET | `/group/invite-link` | Query: `group_id` |

Para enviar mensagem ao grupo, use o JID `@g.us` em `phone` nas rotas `/send/*`.

---

## 10. Canais (newsletter)

| Método | Rota | Uso |
| --- | --- | --- |
| POST | `/newsletter/create` | Body: `name`, `description` |
| POST | `/newsletter/follow` | Body: `newsletter_id` |
| POST | `/newsletter/unfollow` | Body: `newsletter_id` |
| POST | `/newsletter/mute` | Silencia |
| POST | `/newsletter/unmute` | Reativa notificações |
| GET | `/newsletter/info` | Query: `newsletter_id` **ou** `invite` |
| GET | `/newsletter/directory` | Diretório público |
| GET | `/newsletter/messages` | Mensagens do canal |
| GET | `/newsletter/message-updates` | Atualizações |
| GET | `/newsletter/live-updates` | Inscrições ativas |
| POST | `/newsletter/live-updates` | Inscreve em atualizações ao vivo |
| DELETE | `/newsletter/live-updates` | Cancela a inscrição |
| GET | `/newsletter/messages/{server_id}/download` | Baixa mídia da mensagem |

---

## 11. Chamadas

`POST /call/reject` e `GET /call/logs` existem sempre. As demais rotas de voz/vídeo só funcionam com o plugin VoIP (`WHATSAPP_VOIP_ENABLED` / `--voip-enabled`). Confira `voice_calls` e `video_calls` em `/app/info`. Detalhes em [voice-calls.md](voice-calls.md).

| Método | Rota | Uso |
| --- | --- | --- |
| POST | `/call/reject` | Recusa. Body: `caller_jid`, `call_id` |
| GET | `/call/logs` | Histórico de chamadas |
| POST | `/call/start` | Inicia. Body: `target`. Opcional: `browser_audio`, `video`, `test_tone`, `media_control` |
| POST | `/call/answer` | Atende. Body: `call_id` |
| POST | `/call/hangup` | Encerra. Body: `call_id` |
| GET | `/call/status` | Estado da chamada atual |
| POST | `/call/media` | Mute, câmera, etc. Header `X-Call-Token` |
| GET | `/call/recording` | WAV da gravação. Query: `call_id`. Header `X-Call-Token` |
| GET | `/call/audio` | WebSocket de áudio do navegador |
| GET | `/call/video` | WebSocket de vídeo H.264 |

---

## 12. Chatwoot

Só existe com `CHATWOOT_ENABLED=true`. Configuração em [chatwoot.md](chatwoot.md).

| Método | Rota | Auth | Uso |
| --- | --- | --- | --- |
| POST | `/chatwoot/webhook` | Segredo do webhook | Recebe eventos do Chatwoot |
| POST | `/chatwoot/webhook/{device_id}` | Segredo do dispositivo ou global | Encaminha a resposta do agente ao slot certo |
| POST | `/chatwoot/sync` | Basic Auth | Importa histórico. Body/query: `device_id`, `days` |
| GET | `/chatwoot/sync/status` | Basic Auth | Andamento da importação |
| GET | `/chatwoot/configs` | Basic Auth | Lista configs por dispositivo |
| GET | `/devices/{device_id}/chatwoot/config` | Basic Auth | Lê a config do slot |
| PUT | `/devices/{device_id}/chatwoot/config` | Basic Auth | Cria/atualiza. Body: `chatwoot_url`, `account_id`, `inbox_id`, `api_token`, `enabled`, `webhook_secret`, `auto_create`, `inbox_name` |
| DELETE | `/devices/{device_id}/chatwoot/config` | Basic Auth | Remove a config do slot |

O token da API do Chatwoot volta mascarado nas leituras.

---

## 13. WebSocket, MCP e OAuth

| Superfície | Como usar |
| --- | --- |
| `GET /ws?device_id={id}` | Eventos só daquele slot. Sem `device_id`, não chegam eventos de dispositivo |
| `GET /ws?device_id={id}&events=message,message.ack` | Também entrega esses webhooks como `WEBHOOK_EVENT`. `events=*` envia todos |
| Query `authorization` | Basic Auth em Base64, porque o browser não manda header no WebSocket |
| `POST/GET/DELETE /mcp` | MCP. Com OAuth desligado, usa o mesmo Basic Auth da API |
| `/.well-known/oauth-authorization-server` | Metadados OAuth, se `MCP_OAUTH_ENABLED=true` |
| `/oauth/authorize`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` | Fluxo OAuth do MCP. Ver [mcp-oauth.md](mcp-oauth.md) |

Payloads de webhook: [webhook-payload.md](webhook-payload.md).

---

## 14. Índice rápido por método

### GET

`/health`, `/`, `/app/info`, `/app/metrics`, `/metrics`, `/devices`, `/devices/{device_id}`, `/devices/{device_id}/login`, `/devices/{device_id}/status`, `/devices/{device_id}/passkey`, `/devices/{device_id}/webhook`, `/devices/{device_id}/proxy`, `/devices/{device_id}/chatwoot/config`, `/user/info`, `/user/avatar`, `/user/my/privacy`, `/user/my/groups`, `/user/my/newsletters`, `/user/my/contacts`, `/user/my/contacts/detailed`, `/user/my/blocklist`, `/user/check`, `/user/business-profile`, `/send/schedules`, `/send/schedules/{schedule_id}`, `/send/blasts`, `/send/blasts/{id}`, `/send/blasts/{id}/recipients`, `/message/{message_id}/download`, `/call/status`, `/call/recording`, `/call/logs`, `/call/audio`, `/call/video`, `/chats`, `/chat/{chat_jid}/messages`, `/labels`, `/group/info`, `/group/info-from-link`, `/group/participants`, `/group/participants/export`, `/group/participant-requests`, `/group/invite-link`, `/newsletter/info`, `/newsletter/directory`, `/newsletter/messages`, `/newsletter/message-updates`, `/newsletter/live-updates`, `/newsletter/messages/{server_id}/download`, `/chatwoot/sync/status`, `/chatwoot/configs`, `/ws`, `/mcp`

### POST

`/devices`, `/devices/{device_id}/login/code`, `/devices/{device_id}/logout`, `/devices/{device_id}/reconnect`, `/devices/{device_id}/passkey/response`, `/devices/{device_id}/passkey/confirm`, `/devices/{device_id}/proxy/check`, `/user/avatar`, `/user/about`, `/user/pushname`, `/user/presence/subscribe`, `/user/block`, `/user/unblock`, `/send/message`, `/send/interactive`, `/send/image`, `/send/file`, `/send/video`, `/send/sticker`, `/send/contact`, `/send/link`, `/send/location`, `/send/audio`, `/send/poll`, `/send/presence`, `/send/chat-presence`, `/send/schedules/{schedule_id}/pause`, `/send/schedules/{schedule_id}/resume`, `/send/schedules/{schedule_id}/cancel`, `/send/blasts/preview`, `/send/blasts`, `/send/blasts/{id}/pause`, `/send/blasts/{id}/resume`, `/send/blasts/{id}/cancel`, `/message/{message_id}/poll-vote`, `/message/{message_id}/reaction`, `/message/{message_id}/revoke`, `/message/{message_id}/delete`, `/message/{message_id}/update`, `/message/{message_id}/read`, `/message/{message_id}/played`, `/message/{message_id}/star`, `/message/{message_id}/unstar`, `/message/{message_id}/pin`, `/message/{message_id}/unpin`, `/message/{message_id}/forward`, `/call/reject`, `/call/start`, `/call/answer`, `/call/hangup`, `/call/media`, `/chat/{chat_jid}/delete`, `/chat/{chat_jid}/pin`, `/chat/{chat_jid}/disappearing`, `/chat/{chat_jid}/archive`, `/chat/{chat_jid}/read`, `/chat/{chat_jid}/mute`, `/chat/{chat_jid}/history`, `/chat/{chat_jid}/label`, `/labels`, `/group`, `/group/join-with-link`, `/group/leave`, `/group/participants`, `/group/participants/remove`, `/group/participants/promote`, `/group/participants/demote`, `/group/participant-requests/approve`, `/group/participant-requests/reject`, `/group/photo`, `/group/name`, `/group/locked`, `/group/member-add-mode`, `/group/join-approval`, `/group/announce`, `/group/topic`, `/newsletter/follow`, `/newsletter/unfollow`, `/newsletter/create`, `/newsletter/mute`, `/newsletter/unmute`, `/newsletter/live-updates`, `/chatwoot/webhook`, `/chatwoot/webhook/{device_id}`, `/chatwoot/sync`, `/mcp`

### PUT / PATCH / DELETE

| Método | Rotas |
| --- | --- |
| PUT | `/devices/{device_id}/proxy`, `/devices/{device_id}/chatwoot/config` |
| PATCH | `/devices/{device_id}/webhook`, `/labels/{label_id}` |
| DELETE | `/devices/{device_id}`, `/user/avatar`, `/labels/{label_id}`, `/newsletter/live-updates`, `/devices/{device_id}/chatwoot/config`, `/mcp` |

---

## Documentos relacionados

- Contrato OpenAPI: [openapi.yaml](openapi.yaml)
- Migração v10: [migrasi-v10.md](migrasi-v10.md)
- Webhooks: [webhook-payload.md](webhook-payload.md)
- Chatwoot: [chatwoot.md](chatwoot.md)
- Mensagens interativas: [interactive-messages.md](interactive-messages.md)
- Chamadas: [voice-calls.md](voice-calls.md)
- MCP OAuth: [mcp-oauth.md](mcp-oauth.md)
- Mídia: [media-storage.md](media-storage.md)
