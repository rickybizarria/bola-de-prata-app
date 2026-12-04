# Bola de Prata — Arquivo Histórico

Protótipo PWA responsivo para Android e web. Inclui pesquisa por jogador, clube e temporada; filtros por década e premiação; perfis de jogadores; rankings derivados da Bola de Ouro; seletor de temporada; fontes ESPN e cache offline.

## Executar localmente

PWA e service worker precisam de HTTP(S). No diretório do projeto:

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000` no navegador. Para instalar no Android, hospede o conteúdo em HTTPS, abra no Chrome e escolha **Instalar app** ou **Adicionar à tela inicial**.

## Dados e limites

- Bola de Ouro masculina histórica: 1973–2026, conforme materiais históricos e anuais da ESPN; Dirceu Lopes (1971) consta como homenagem retroativa.
- Bola de Prata por posição: seleções masculinas de 2023, 2024 e 2025, transcritas de comunicados da ESPN MediaZone.
- Para 2026, Bola de Ouro e Bola de Prata de melhor atacante de Samuel Lino estão confirmadas em conteúdo oficial da ESPN; a seleção anual ainda aparece como parcial.
- Dados de partida (gols, jogos e médias) não foram estimados nem preenchidos sem fonte verificável.

## Estrutura

- `index.html`: interface e lógica do protótipo.
- `manifest.webmanifest`: metadados para instalação PWA.
- `sw.js`: cache offline básico.
- `icon.svg`: ícone do app.
