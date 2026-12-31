# Prompts para recriar as imagens do VÉRTICE

## Como usar

Este documento separa um prompt-base de direção visual e um prompt para cada fotografia encontrada no HTML público `ref_site/vertice_portal_v1.html`. Para chegar mais perto do site, use o arquivo PNG de logo já existente e mantenha as URLs originais das fotos sempre que permitido. Um prompt de geração cria uma imagem nova e não reproduz exatamente os pixels da foto de referência.

Os textos dos prompts abaixo foram escritos em português. Se o gerador responder melhor a instruções em inglês, traduza preservando a composição e os parâmetros, sem adicionar texto dentro da foto. Para obter correspondência mais fiel, carregue a foto original como imagem de referência no GPT de geração e peça para editar/reproduzir enquadramento e atmosfera sem alterar a cena. As descrições foram inferidas do contexto, alt text e assunto dos artigos; não são leitura visual direta das imagens remotas.

## Prompt-base

> Crie uma fotografia editorial original para um portal brasileiro de notícias chamado VÉRTICE. A imagem deve parecer uma fotografia jornalística/documental real, contemporânea, natural e confiável, com luz plausível, cores discretas e composição limpa. Use enquadramento horizontal 3:2 (ou 16:9 para o banner principal), alta resolução e assunto principal claramente reconhecível mesmo quando a imagem for cortada em miniatura. Preserve espaço de composição que permita recorte central em cartão web. Estilo fotográfico realista, sem estética de ilustração, sem marcas d’água e sem logotipos. Não inserir palavras, manchetes, letras, números, interfaces legíveis, legendas ou tipografia na imagem. Evite dramatização excessiva, símbolos políticos partidários e elementos que sugiram fatos específicos não fornecidos. Produza uma única imagem, sem moldura, sem colagem e sem mockup de página.

### Extensão para a imagem principal do hero

> Formato panorâmico 16:9, composição horizontal, cena com leitura imediata em tela ampla. Deixe a área inferior e uma parte da lateral com detalhe visual moderado para acomodar uma camada escura e título branco sobreposto; não colocar um assunto importante atrás do texto. O cartão usa `object-fit: cover`, portanto mantenha o centro da ação dentro da área segura central.

### Extensão para thumbnails

> Fotografia horizontal 3:2. O portal recorta a imagem com `object-fit: cover` sem controlar o ponto focal; coloque rosto/objeto principal no centro e evite detalhes essenciais nas bordas. Contraste moderado, fundo sem informação visualmente confusa.

## Prompts individuais

### IMG-01 — Hero “Jornal e notícias”

Referência no HTML: `photo-1495020689067-958852a7765e`, servida a 1400px/q85. ALT original: “Jornal e notícias”.

> Fotografia editorial panorâmica de uma mesa de redação com jornais impressos abertos e páginas de notícias, papel e impressão com textura realista mas sem manchetes legíveis. Enquadramento amplo, luz suave de janela, tons neutros frios, atmosfera profissional e informativa. Deixe o terço inferior suficientemente simples e escuro para receber título branco sobreposto; manter textura fotográfica, sem pessoas em primeiro plano, sem palavras reconhecíveis, sem logotipos, sem marcas d’água. 16:9, alta resolução, assunto distribuído com segurança no centro.

### IMG-02 — Política / Congresso

Referência: `photo-1529107386315-e1a2ed48a620`, usada no destaque lateral e no artigo de Política. ALT: “Congresso”.

> Fotografia jornalística horizontal de um edifício legislativo nacional monumental, arquitetura institucional com colunas ou cúpulas e céu natural, vista externa em perspectiva moderada. Luz diurna neutra, aspecto documental e imparcial, sem bandeiras partidárias em destaque, sem slogans, sem texto legível, sem pessoas identificáveis em foco, sem marcas d’água. 3:2, composição central adequada a miniatura com crop.

### IMG-03 — Tecnologia / inovação

Referência: `photo-1516321318423-f06f85e504b3`, destaque lateral de Tecnologia. ALT: “Tecnologia”.

> Fotografia editorial realista sobre tecnologia no cotidiano: pessoa usando computador portátil e ferramentas digitais em ambiente de trabalho moderno, com tela mostrando elementos abstratos e ilegíveis. Luz natural, paleta fria moderada, foco em mãos/dispositivo e contexto humano, visual acessível e não futurista. Sem texto legível, logos, marcas d’água ou interfaces identificáveis. 3:2 horizontal, sujeito no centro para recorte em cartão.

### IMG-04 — Piauí / iniciativas locais

Referência: `photo-1519608487953-e999c86e7455`, card de Piauí.

> Fotografia editorial de paisagem do Nordeste brasileiro ao entardecer, céu amplo em transição de luz, horizonte e vegetação ou relevo local em silhueta discreta. Transmita território, comunidade e desenvolvimento regional sem estereótipos turísticos. Tons naturais, composição serena e documental, sem texto, sem placas legíveis, sem logos ou marca d’água. Foto horizontal 3:2, ponto de interesse central.

### IMG-05 — Brasil / cenário nacional

Referência: `photo-1489493585363-d69421e0edd3`, card de Brasil.

> Fotografia editorial horizontal que represente o Brasil contemporâneo de forma ampla e não partidária: paisagem urbana brasileira reconhecível por arquitetura e vida cotidiana, sem monumento exagerado, sem bandeiras ou mensagens políticas. Luz natural, cores equilibradas, sensação de escala nacional e realidade cotidiana. Não inserir texto, logotipos, placas legíveis ou marca d’água. 3:2, composição central e realista para thumbnail.

### IMG-06 — Economia / finanças

Referência: `photo-1460925895917-afdab827c52f`, card de Economia.

> Fotografia editorial realista de análise econômica em uma estação de trabalho: notebook ou monitor com gráficos financeiros abstratos desfocados/ilegíveis, mesa organizada e iluminação profissional. Não mostrar números, cifras ou texto legível. Paleta azul/cinza sóbria, sem marca de produto, sem mãos em pose artificial, sem marca d’água. Enquadramento horizontal 3:2, foco central e leitura clara em tamanho pequeno.

### IMG-07 — Tecnologia / componentes

Referência: `photo-1518770660439-4636190af475`, card de Tecnologia.

> Fotografia macro editorial de uma placa eletrônica ou circuito moderno, componentes reais com detalhes nítidos e iluminação controlada. Fundo escuro ou neutro, acentos discretos em azul e verde, visual técnico acessível, sem aparência de ficção científica. Sem marcas, códigos ou texto legíveis, sem logotipos e sem marca d’água. Horizontal 3:2, foco principal no centro.

### IMG-08 — Mundo / assuntos internacionais

Referência: `photo-1521295121783-8a321d551ad2`, card de Mundo.

> Fotografia editorial sobre notícias internacionais: globo terrestre ou mapa-múndi em contexto de análise global, representação neutra e contemporânea, luz suave e tons azuis naturais. Evite fronteiras ou nomes legíveis, símbolos nacionais dominantes e aparência de infográfico. Sem textos, logos ou marca d’água. Composição horizontal 3:2, assunto central e fundo limpo para crop.

### IMG-09 — Educação

Referência: `photo-1509062522246-3755977927d7`, card de Educação.

> Fotografia documental de uma sala de aula brasileira em atividade, estudantes aprendendo e professor orientando, ambiente acolhedor e cotidiano, diversidade natural sem posar para a câmera. Luz de dia, cores honestas, contexto escolar reconhecível. Não mostrar texto legível em livros, quadro ou telas; sem logotipos ou marca d’água. Horizontal 3:2, ação central para thumbnail.

### IMG-10 — Saúde

Referência: `photo-1504813184591-01572f98c85f`, card de Saúde.

> Fotografia editorial realista de atendimento de saúde em clínica ou hospital, profissional de saúde em atividade cuidadosa em ambiente limpo, sem procedimento invasivo e sem paciente identificável. Luz clara e natural, paleta branca/azul discreta, postura profissional e acolhedora. Sem texto legível, logos, marcas de medicamento ou marca d’água. Horizontal 3:2, ponto focal central.

### IMG-11 — Cultura

Referência: `photo-1514525253161-7a46d19cd819`, card de Cultura.

> Fotografia jornalística de apresentação musical ou evento cultural ao vivo, palco iluminado, artista e público sugeridos com energia autêntica, luzes coloridas controladas e atmosfera de evento real. Evitar marcas, letras em telões e rosto de celebridade reconhecível. Sem texto legível, logos, marca d’água ou composição de cartaz. Foto horizontal 3:2, centro de interesse claro para recorte de thumbnail.

## Logo (não gerar novamente)

Arquivo existente: `ref_site/vertice-logo.png`, PNG `1560 × 624px`, transparente, com símbolo geométrico “V”, wordmark VÉRTICE e tagline. Use o arquivo fornecido diretamente. Se necessário, solicite apenas recorte/otimização sem redesenhar, traduzir, corrigir ou reescrever o logotipo. O masthead limita sua exibição a `min(520px, 58vw)` de largura e `118px` de altura; em tela até 540px usa `min(100%, 420px)` e `100px` de altura.

## Prompt de consistência do conjunto

> Gere esta imagem como parte de um conjunto de fotografias para o mesmo portal jornalístico VÉRTICE. Mantenha fotografia documental contemporânea, luz realista, contraste moderado, cor natural e enquadramento horizontal. Cada assunto deve ser reconhecido sem texto explicativo. Não aplique filtro comum exagerado, não inclua identidade visual ou elementos gráficos do site na fotografia. Preserve um ponto focal central que sobreviva ao recorte automático `object-fit: cover` em cartões web. Não invente notícias, pessoas públicas, números ou manchetes.

## Correspondência exata e notas

- As URLs do HTML apontam para fotos externas do Unsplash. Para usar os originais, substitua os nomes abaixo pela URL completa `https://images.unsplash.com/<id>?auto=format&fit=crop&w=<largura>&q=<qualidade>` conforme consta no HTML: hero `w=1400&q=85`; duas notícias laterais `w=600&q=80`; nove artigos `w=900&q=80`.
- A imagem IMG-02 aparece duas vezes. Não é necessário criar duas variações.
- A extensão `fit=crop` e o CSS `object-fit: cover` afetam o recorte; preserve orientação horizontal e o ponto focal central nas alternativas geradas.
- Elementos de interface, marcação, tipografia, cores, títulos e etiquetas pertencem ao HTML; não peça ao gerador de imagens que os desenhe dentro das fotos.
