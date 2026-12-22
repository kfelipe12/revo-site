# REVO — download Android + iPhone (PWA)

Site estático gratuito, pronto para GitHub Pages ou Render Static Site.

## Arquivos

- `index.html` — página de download (botões Android APK + iPhone)
- `app/` — REVO PWA instalável no iPhone (Safari → Compartilhar → Adicionar à Tela de Início) e no Android (Instalar app), com manifest, service worker, ícones e offline shell; usa o servidor https://revo-serverr.onrender.com
- `Revo.apk` — APK oficial REVO 15.0
- `assets/` — logo, ícone, capa e capturas de tela
- `INSTALACAO-REVO.txt` — guia de instalação em texto
- `render.yaml` — configuração opcional para Render Static Site

## GitHub Pages

1. Crie um repositório público, por exemplo `revo-download`.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde o GitHub mostrar a URL pública.

## Render Static Site

1. Envie esta pasta para um repositório GitHub.
2. No Render, escolha **New → Static Site**.
3. Conecte o repositório.
4. Build Command: deixe vazio.
5. Publish Directory: `.`
6. Crie o site e aguarde a URL pública.

## Atualizar o APK

Substitua `Revo.apk`, atualize versão/tamanho/SHA-256 em `index.html` e faça commit.
Não troque a chave de assinatura do aplicativo: futuras versões devem usar a mesma
mesma chave oficial da 14.0; instala por cima mantendo dados.


## iPhone / iOS (grátis, sem App Store)

1. Publique esta pasta (GitHub Pages ou Render Static) e abra a URL + `/app/` no **Safari** do iPhone.
2. Toque em **Compartilhar ⎋ → Adicionar à Tela de Início → Adicionar**.
3. O REVO vira ícone na tela inicial e abre em tela cheia, igual app.

Android: baixe o `Revo.apk` ou instale o mesmo PWA pelo Chrome (menu ⋮ → Instalar app).
