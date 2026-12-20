# Fork revisado do Exiled Exchange 2

- `origin` = fork do usuário (joaomeira/Exiled-Exchange-2), `upstream` = Kvan7/Exiled-Exchange-2.
- Nunca fazer merge do upstream sem a revisão de segurança abaixo e o OK do usuário.

## Ao verificar atualização

1. `git fetch upstream` e `git log --oneline master..upstream/master`.
2. Ler o diff `git diff master...upstream/master`, com foco em:
   - `main/src/**` (processo Electron, acesso ao sistema): `child_process`, `shell.*`, `fs` fora de `userData`, `eval`/`new Function`, novos listeners no servidor HTTP/WebSocket, mudança de host em `server.ts` (deve ficar `127.0.0.1`).
   - `main/src/proxy.ts`: hosts novos em `PROXY_HOSTS`.
   - URLs/domínios novos em `renderer/src` e `ipc/`, principalmente qualquer coisa que **envie** dados (POST, query string com dados do usuário, telemetria).
   - `package.json` de `main/` e `renderer/`: dependências novas, scripts `postinstall`/`prepare`, entradas novas em `allowScripts`, `overrides`.
   - `main/build/**` (patches, scripts de build), `main/electron-builder.yml`, `testUpdate.sh`, `.github/workflows/**`.
3. Relatar ao usuário: o que mudou, o que parece suspeito (com arquivo:linha) e recomendação.
4. Só com o OK: `git merge upstream/master`, conferir que `main/electron-builder.yml` continua com `owner: joaomeira` no `publish` (o upstream pode sobrescrever) e `git push origin master`.

## Alterações locais a preservar

- `main/electron-builder.yml`: `publish` aponta para o fork, senão o auto-update instala o binário do Kvan7 sem revisão.
- Opção "Search all items auto" + "Results" (price check): campos opcionais `autoSearchAll`/`autoSearchResults` em `renderer/src/web/overlay/widgets.ts` (sem migração de `configVersion`, de propósito), UI em `settings-price-check.vue`, uso em `CheckedItem.vue` (`doSearch`, `isAutoSearch` → `execSearch(autoSearch)`), `trade/TradeListing.vue` e `trade/trade-api.ts` (`limit`, só na busca automática; clique em Search/Retry baixa normal), textos `auto_search_all`/`auto_search_results` em `public/data/en` e `pt`. Conferir após cada merge.

## Build (Windows)

```
cd renderer && npm install && npm run build
cd ../main && npm install && npm run build && npx electron-builder build --win nsis --publish never
```
Instalador em `main/dist/`. Depois do build, `git checkout -- */package-lock.json` (lockfile do upstream fica fora de sincronia e gera conflito no merge).

## Fraquezas conhecidas (herdadas do upstream, risco baixo)

- Servidor local sem autenticação; `/uploads/` (GET) aceita `../` (path traversal) — só explorável por processo local.
