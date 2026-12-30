![NeoTokyo Racer](logo.webp)

# NeoTokyo Racer

Jogo 3D de corrida de motos em uma Tóquio cyberpunk chuvosa, para computador e celular. Roda direto no navegador, sem instalar nada.

**Jogar:** https://ricoribeirodesigner-dev.github.io/neotokyo-racer/

Modo história em quatro fases: O pedágio da Delta, A boca do kaiju, Hellzilla e Death Subway. Na fase 1, Kenji faz a entrega noturna de remédios da clínica e precisa recuperar a última caixa, roubada pela Delta, antes do amanhecer. Na fase 4, Death Subway, os Undergods dominam uma estação de metrô destruída, com um trem que passa ao lado da pista, saltos por cima de vagões e o Sky Reaper, um kaiju que voa sobre a corrida. Também há corrida livre em duas pistas: Neo Tóquio e Wadatsumi, uma corrida de 8,2 km pela baía em tempestade com um kaiju gigante que sai do mar.

## Controles

- Computador: setas ou A e D para virar, seta para baixo ou S para frear, Espaço ou Shift para o turbo, Z para pular, X para atacar, P ou Esc para pausar, F para tela cheia
- Celular: arraste o controle da esquerda para virar e use os botões Turbo, Freio, Pulo e Ataque

## Rodar no computador

O jogo carrega modelos, imagens e músicas por HTTP, então abrir o `index.html` com dois cliques não basta. Na pasta do projeto:

```
python3 -m http.server 8000
```

Depois abra http://localhost:8000. É preciso internet, porque a Three.js e as fontes vêm de fora.

## Arquivos

- `index.html`: o jogo inteiro (código, menus e estilos)
- `kenji*`, `ryusei*`, `yuki*`, `goro*`, `akemi*`, `kabuto*`, `enma*`: retratos, malhas 3D (`-malha.json`) e texturas (`-pele.webp`) dos pilotos e do Enma, líder dos Oni Riders
- `raiju-malha.json`: malha 3D da moto Raijū, em quatro níveis de detalhe; a Storm Purple é montada a partir dela, e a Jade (custom americana) e a Âmbar (offroad) são feitas em código, tudo dentro do `index.html`
- `cena-*.webp`, `doutora.webp`: ilustrações da história da fase 1 e retrato da doutora
- `abertura.mp3`, `corrida.mp3`: músicas
- `logo.webp`: logotipo do jogo; o da produtora, Kaiju Games, é um SVG dentro do `index.html`

## Créditos

- Corpos 3D do Kenji, do Ryūsei, da Yuki, do Goro, da Akemi, do Kabuto Rider e do Enma: modelo base gerado com [Meshy AI](https://www.meshy.ai), licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br), adaptado para este jogo.
- [Three.js](https://threejs.org) 0.160.0, licença MIT, carregada pelo jsDelivr.
- Fontes Chakra Petch, Dela Gothic One e Oxanium, pelo Google Fonts.
