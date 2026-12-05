# Vareio Quest — Site (landing + legal)

Site estático (HTML/CSS puros, sem build) com:

- **Landing**: `index.html` (PT) · `en.html` · `es.html` — 3 arquivos = 3 URLs indexáveis
- **[Política de Privacidade](privacy.html)** (PT/EN/ES no mesmo arquivo, troca por JS)
- **[Termos de Uso](terms.html)** (PT/EN/ES no mesmo arquivo)
- Suporte: vareioapp@gmail.com

## URLs públicas (⚠️ CONGELAR o nome do repo ANTES de cadastrar na Apple)

- Home: `https://vareioapp.github.io/vareio-quest-site/`
- Privacy: `https://vareioapp.github.io/vareio-quest-site/privacy.html`
- Terms: `https://vareioapp.github.io/vareio-quest-site/terms.html`

Essas URLs já estão gravadas no app (Assinatura.swift, paywall e Ajustes) e vão para o
App Store Connect (Privacy Policy URL + Support URL). Renomear o repo depois = 404 no app.

## Publicar

1. Repo público `vareioapp/vareio-quest-site` no GitHub
2. Copiar esta pasta para o repo (`git pull` antes, conferir que o diff é só adição)
3. Settings → Pages → Source: `main` / `(root)` — publica em ~1 min

## Pendências antes de submeter

- [ ] Trocar os links "Em breve na App Store" pelo link real + badge oficial da Apple (um por idioma)
- [ ] Conferir data de "Última atualização" sincronizada entre privacy e terms a cada mudança
- [ ] Preencher o App Privacy do App Store Connect como "Data Not Collected" (consistente com a política)
