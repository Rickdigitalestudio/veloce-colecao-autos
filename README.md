# Veloce Coleção Autos — vitrine conceito de automóveis de coleção

Dashboard-vitrine **conceitual minimalista branco/cinza**, inspirado na referência 0034 (painel-vitrine com carro escultural ao centro sobre plataforma circular, especificações laterais e cards pequenos) do plano de sites do Estúdio Rick Digital. Marca, textos, modelos, desenhos e valores são próprios e de **demonstração** — sem qualquer referência de ficção, sem nomes/marcas/modelos reais de carros, nenhum automóvel real é vendido ou prometido.

**URL prevista:** https://rickdigitalestudio.github.io/veloce-colecao-autos/

## O que funciona
- Vitrine interativa em moldura de dashboard/monitor (barra superior, rail lateral): 4 modelos conceito inventados (Aurelia GT coupé, Bruma S sedan, Cume X SUV, Lume Roadster) com miniaturas clicáveis — o carro SVG central sobre plataforma circular com brilho, cor, nome, valor demo e especificações laterais (potência, 0–100, autonomia/consumo, velocidade máx., torque, propulsão — tudo demo assinalado) mudam na hora
- Coleção com filtro por tipo (coupé/sedan/SUV/roadster) e propulsão (elétrico/híbrido), com contagem e atalho "Ver no palco"
- Configurador conceito: modelo, cor da carroçaria (muda o SVG), rodas (3 desenhos que mudam no SVG), interior (3 acabamentos visíveis nos bancos/vidros) e pacotes opcionais — resumo linha a linha e valor demo calculado ao vivo, com envio pelo WhatsApp (11) 98942-6415
- Comparador de 2 modelos com tabela lado a lado e melhor valor de cada linha assinalado
- Formulário de interesse/visita demo com validação: gera resumo na página (com escape de HTML) e link de WhatsApp pronto, sem enviar nada para servidor
- Premium: tilt 3D no dashboard e nos cards, shine que atravessa palco/cards/botões, carro flutuante, plataforma com brilho, parallax leve ao rolar, gradiente animado no título, reveal ao rolar, microinterações; tudo respeita `prefers-reduced-motion` e desliga tilt em ecrãs touch

## Estrutura
- `index.html` — ficheiro único autocontido (CSS+JS inline, carros em SVG próprio gerado por JS, sem imagens externas)
- `cover.svg` — capa 1200×630 (og:image / card do portfólio)
- `sitemap.xml`, `robots.txt`

Conceito criado pelo **Estúdio Rick Digital — Sites que Vendem**.
Portfólio: https://rickdigitalestudio.github.io/profissional-rickdutra/
