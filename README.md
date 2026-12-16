# Flash Jal — Links Oficiais (Linktree)

Página estática de links para a bio do Instagram da **Flash Jal** (`@flashjaloficial`), publicada via **GitHub Pages**.

## Como editar ou adicionar novos links
Basta editar o array `FLASHJAL_LINKS` em `links.js` e fazer `git push` para a branch `main` — o GitHub Pages atualiza automaticamente em segundos.

## Subdomínio personalizado (ex.: `links.flashjal.com.br`)
1. No painel DNS da TurboCloud (cPanel → **Editor de Zona DNS**), adicione um registro `CNAME`:
   - **Nome:** `links.flashjal.com.br.`
   - **Registro / Destino:** `ksmkayk.github.io`
2. No repositório do GitHub → **Settings → Pages → Custom domain**, informe `links.flashjal.com.br` e ative **Enforce HTTPS**.
