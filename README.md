# Bola de Prata — Arquivo Histórico

Aplicativo web progressivo (PWA), em português, para consulta da Bola de Prata masculina e da Bola de Ouro do Campeonato Brasileiro. O arquivo de seleções cobre 1970–2026 e permite pesquisar jogador, clube, ano e posição, filtrar por década/premiação e consultar rankings de títulos e presenças nas seleções cadastradas.

## Abrir localmente

É necessário servir os arquivos por HTTP(S) para habilitar o service worker. No terminal, entre nesta pasta e execute:

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000` no navegador. Para instalar como PWA no Android, publique os arquivos em um domínio HTTPS, abra o endereço no Chrome e selecione **Instalar app** ou **Adicionar à tela inicial**.

## Publicação na Google Play

Este repositório entrega uma PWA, não um APK/AAB. Para distribuir pela Play Store, publique primeiro a PWA em HTTPS e empacote o domínio em um Trusted Web Activity (TWA), por exemplo com Bubblewrap. O empacotamento precisa do domínio definitivo, identificador Android do pacote e certificado de assinatura para gerar a associação `assetlinks.json`. Depois, gere e assine o Android App Bundle (AAB) e configure a ficha, classificação indicativa e declarações exigidas no Play Console.

Antes do envio, substitua na `privacy.html` o nome/empresa e e-mail de contato do responsável. Publique essa política em URL pública e informe o mesmo endereço na Play Console. A declaração de segurança de dados deve refletir a versão efetivamente distribuída e os serviços usados pelo domínio/TWA.

## Cobertura e fontes

- Seleções masculinas Bola de Prata: anos de 1970 a 2026. A compilação de 1970–2017 usa a retrospectiva anual do R7; de 2018 em diante, usa comunicados/conteúdo da ESPN, com a lista de 2026 transcrita da matéria do UOL e conferida no vídeo oficial da ESPN. A fonte de cada temporada está disponível no app.
- Bola de Ouro: lista masculina histórica de 1973 a 2026, com Dirceu Lopes (1971) indicado separadamente como homenagem retroativa cadastrada no protótipo.
- Os rankings contam Bola de Ouro e presenças em seleções registradas. Não representam estatísticas de partidas, como gols ou jogos, que não foram incluídas sem fonte verificável.
- O projeto é independente e não tem vínculo oficial com ESPN, R7 ou UOL. Os nomes das marcas e premiações pertencem aos respectivos titulares.

## Arquivos

- `index.html`: interface e lógica do app.
- `archive-data.js`: arquivo anual das seleções masculinas e seus links de fonte.
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`: metadados e ícones da PWA.
- `sw.js`: cache offline da versão estática.
- `privacy.html`: política de privacidade, ainda com campos de responsável e contato a preencher.
