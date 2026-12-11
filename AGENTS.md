Papaya é uma PWA estática (vanilla JS, sem build, dados só no `localStorage`) que também se empacota como app Android e iOS com Capacitor. O conteúdo em `conteudo/*.md` alimenta a app e o PDF do Guia do Pai (`gerar_pdf.py`, na pasta acima do repo). As regras comuns a todos os projetos estão em `~/.claude/CLAUDE.md`. Este ficheiro junta o que é só da Papaya.

## Onde está o contexto

- `handoffs/app_context.md`: estrutura no disco, ambiente, convenções de conteúdo, funcionalidades, armadilhas do código e receitas de teste. Ler antes de mexer. Se não bater certo com o disco, o disco é a verdade.
- `plans/Plano-conteudo-e-ui.md`: o plano em curso. A §0 tem o estado e o passo seguinte.
- `docs/STORE_LAUNCH_TRACKER.md`: o caminho até às lojas, nos marcos A a E.
- `handoffs/`, `plans/` e `reviews/` ficam fora do git.
- As sessões abrem em `GuiaDeGravidez/`, a pasta acima deste repo, para manter a memória do projeto.

## Comandos (dentro de `GitPage/Papaya`)

```bash
npm run testes      # validar conteúdo, backup, service worker e pacote
npm run preparar    # refazer a www/ a partir do ASSETS do sw.js
npm run sync        # www/ + cap sync para Android e iOS
node --check js/<ficheiro>.js
python gerar_pdf.py # a partir de GuiaDeGravidez/: regenerar o PDF
```

Preview: entrada `papaya` do `.claude/launch.json` da pasta `GuiaDeGravidez/`, na porta 8123.

## Regras

- PT-PT em tudo: conteúdo, interface, comentários e commits.
- Sem emojis no conteúdo nem na interface. Os ícones são SVG, via `icone()`.
- Depois de qualquer alteração à app, incrementar `VERSAO` no `sw.js` e pôr os ficheiros novos no `ASSETS`.
- Testar com o service worker e as caches limpos (receita no `app_context.md`, §3). Sem isso corre-se código velho.
- Antes de dar um passo por feito: `npm run testes` limpo, e a app verificada a mexer pelos botões, nos três estados do bebé.
- Factos de saúde, prazos legais e valores confirmam-se na fonte primária antes de entrarem no guia.
