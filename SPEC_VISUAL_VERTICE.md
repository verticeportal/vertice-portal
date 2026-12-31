# Especificação visual — Portal VÉRTICE

Fonte examinada: `ref_site/vertice_portal_v1.html` e `ref_site/vertice-logo.png`, extraídos de `vertice_site_com_logo (1).zip`. A cópia `ref_painel/vertice_portal_v1.html` é uma variante quase igual; o arquivo escolhido como referência é o primeiro ZIP, correspondente ao HTML indicado pelo usuário.

## Objetivo de reprodução

Recriar a página pública com correspondência visual pixel a pixel em cada breakpoint: mesma hierarquia, conteúdo, ordem, espaçamentos, dimensões, cores, tipografia, recortes de imagem, bordas, estados e comportamento responsivo. Usar o PNG de logo e as fotografias originais em vez de gerar substitutos sempre que a meta for identidade visual idêntica. O HTML fornece os valores CSS exatos abaixo.

## Tokens e estilo

| Token | Valor | Aplicação |
|---|---|---|
| `--navy` | `#14283d` | Cabeçalho principal, newsletter, botões de produto |
| `--navy2` | `#203b55` | Token definido, sem uso visual relevante no portal |
| `--red` | `#a33d42` | Etiquetas, links, destaques e botão da newsletter |
| `--ink` | `#17212b` | Texto principal |
| `--muted` | `#687583` | Metadados e texto auxiliar |
| `--paper` | `#f5f6f7` | Fundo geral |
| `--line` | `#e2e6e9` | Bordas e separadores |
| `--white` | `#fff` | Superfícies de conteúdo |
| `--gold` | `#c99a45` | Token definido, sem uso visual relevante |
| topo/footer escuro | `#0d1c2a` | Faixa de data e rodapé |
| sombra/gradiente hero | `#0b1b2b` | Gradiente sobre a imagem principal |

- Fonte geral: Arial, Helvetica, sans-serif; corpo `16px` implícito, `line-height: 1.55`.
- Títulos e manchetes: Georgia, serif. Texto de assinatura: Georgia itálico.
- Reset universal `box-sizing: border-box`; links sem sublinhado; rolagem suave.
- Layout editorial limpo, superfícies brancas com borda cinza clara, azul marinho e vermelho queimado como acento. Sem cantos arredondados nos cartões públicos.

## Geometria e componentes (desktop)

Viewport de referência ampla: o conteúdo é limitado a `1200px`, centralizado; o padding lateral padrão é `22px`. O CSS mantém as dimensões abaixo, sem depender de uma captura de tela específica.

1. **Faixa superior**: fundo `#0d1c2a`, texto cinza claro `12px`; conteúdo em linha, `justify-content: space-between`, gap `16px`, padding vertical `8px`, dentro do wrap de `1200px`.
2. **Masthead**: fundo `#14283d`, texto branco; linha central com `padding:16px 22px`, gap `20px`, logo à esquerda e assinatura à direita. Logo: `width:min(520px,58vw)`, `max-height:118px`, `object-fit:contain`, ancorado à esquerda. Assinatura `14px` Georgia itálica.
3. **Navegação**: superfície branca, borda inferior `1px solid #e2e6e9`, sticky em `top:0`, `z-index:5`, sombra `0 3px 12px #1526380a`. Links em caixa alta, `12px/700`, letter spacing `.5px`, padding `15px 13px`. Botão de busca fica no extremo direito.
4. **Faixa “EM PAUTA”**: margem superior `22px`, padding `10px 14px`, gap `13px`, superfície branca e borda de `1px`; rótulo vermelho com padding `5px 9px`, texto `10px` bold e tracking `1px`.
5. **Hero**: margem superior `22px`; grid `1.55fr 1fr`, gap `18px`. Painel principal com altura mínima `390px`, imagem absoluta cobrindo tudo (`object-fit:cover`, opacidade `.78`), texto ancorado embaixo e gradiente escuro iniciando a 25% da altura. Copy com padding `28px`, largura máx. `700px`. H1 Georgia bold `clamp(26px,3.2vw,39px)`, line-height `1.15`. Coluna lateral com duas linhas iguais, gap `18px`; cada notícia usa colunas `42% 1fr`, altura mínima `185px`; imagem cobre a sua célula. Copy lateral padding `15px`; título `18px/1.25`.
6. **Etiquetas**: vermelho, texto branco, padding `5px 9px`, tamanho `10px`, bold, tracking `1px`, uppercase.
7. **Cabeçalhos de seção**: flex alinhado e distribuído, margem `30px 0 14px`, borda inferior azul marinho de `2px`, padding inferior `8px`. Título `20px` Georgia bold; link `12px` vermelho bold.
8. **Grade “Últimas notícias”**: três colunas iguais, gap `18px`. Cartões brancos com borda; foto em `width:100%`, altura `180px`, cover. Corpo com padding `16px`; título `19px/1.25` Georgia bold; descrição `13px`; ação `12px` vermelha e bold.
9. **Destaques em duas colunas**: proporção `2fr 1fr`, gap `24px`. Lista com cada item em colunas `145px 1fr`, gap `15px`, fundo branco, borda, margem inferior `12px`, padding `10px`; thumbnail `145 × 105px` cover. Sidebar usa caixas brancas com borda, padding `18px`, margem inferior `18px`.
10. **Vitrine**: caixa branca com borda e padding `18px`; três colunas com gap `15px`. Cartões com borda e padding `14px`, alinhamento central. Placeholder visual `110px` alto, fundo `#eef1f3`, texto `12px` cinza. Disclosure `11px`.
11. **Newsletter**: bloco azul marinho, padding `26px`, margem vertical `32px`, layout horizontal com distribuição entre texto e formulário. Título Georgia bold `22px`; texto `13px`. Campo branco, padding `11px`, largura mínima `220px`; botão vermelho, padding horizontal `15px`.
12. **Rodapé**: fundo `#0d1c2a`, padding vertical `35px`; grid `2fr 1fr 1fr`, gap `30px`. Marca Georgia `30px`; links e texto `12px`; copyright separado por borda, margem superior `25px`, padding superior `15px`, fonte `11px`.
13. **Busca aberta**: painel branco com borda inferior, padding `12px 22px`; input central, largura máxima `1156px`, padding `12px`, borda cinza.
14. **Modal de matéria**: overlay fixo `inset:0`, fundo `#081522c9`, `z-index:10`, padding `20px`, overflow auto. Caixa branca max `800px`, margem `35px auto`, padding `28px`; foto largura total, max-height `360px`, cover; título Georgia `32px/1.15`.

## Breakpoints responsivos

### Até 800px

- Hero passa a uma coluna; painel principal min-height `350px`.
- Notícias laterais ficam lado a lado em duas colunas; cada artigo vira bloco vertical, imagem `120px` de altura.
- Grade de notícias passa a duas colunas.
- Seção de destaques vira uma coluna.
- Newsletter empilha e alinha no início.
- Rodapé passa a duas colunas.

### Até 540px

- Topline padding `7px 14px`; masthead empilhado, alinhado ao início, padding `16px 14px`.
- Logo `width:min(100%,420px)`, max-height `100px`; tagline `12px`.
- Wrap passa a padding lateral `14px`; navinner `0 8px`; links `14px 10px`.
- Breaking margin superior `14px`, texto `11px`; hero principal min-height `360px`, copy padding `20px`.
- Hero lateral vira uma coluna; artigos usam `38% 1fr`, min-height `125px`, imagem cobrindo a célula.
- Grades de notícias e vitrine viram uma coluna; imagens de cartão `190px`.
- Lista usa thumbnail `105 × 95px`, texto título `15px`.
- Newsletter empilha; form ocupa 100%, input sem largura mínima e largura total.
- Rodapé uma coluna; modal padding `18px`, margem `10px auto`, título `25px`.

## Conteúdo e sequência da página

1. Faixa com data e slogan.
2. Masthead com logo original e assinatura.
3. Navegação: Início, Últimas, Piauí, Brasil, Mundo, Política, Economia, Tecnologia, Ofertas e Buscar.
4. Busca inicialmente fechada.
5. “EM PAUTA”.
6. Hero editorial: foto de jornais, manchete institucional e dois destaques laterais (Política e Tecnologia).
7. Últimas notícias: cards dinâmicos de artigos.
8. Notícias em destaque + sidebar Editorias/Sobre o Vértice.
9. Vitrine de ofertas (três cartões com placeholders, sem fotografias).
10. Newsletter.
11. Rodapé em três grupos e copyright.
12. Modal de leitura aberto ao selecionar um artigo.

Os nove artigos da lista são: Piauí, Brasil, Economia, Tecnologia, Mundo, Política, Educação, Saúde e Cultura. Na grade aparecem no máximo seis; na lista, no máximo nove. A barra de categoria filtra os itens e a busca filtra título, descrição e editoria.

## Inventário de imagens

O HTML contém um único arquivo local: `vertice-logo.png` (PNG, `1560 × 624px`), usado no masthead e no link para início. Preservar o arquivo original: geração de texto/logotipo por imagem tende a alterar letras, acentos e geometria.

As fotografias são referências Unsplash externas. Os parâmetros de URL fixam formato/corte e qualidade. Copie as URLs exatamente para preservar o resultado original; a geração por prompt não garante a mesma fotografia. Descrições abaixo são orientações para recriação temática e não alegam inspeção visual dos pixels remotos.

| ID | Local/uso | Dimensão solicitada | Referência | Descrição visual inferida |
|---|---|---:|---|---|
| IMG-01 | Hero principal; alt “Jornal e notícias” | 1400px, q85 | `photo-1495020689067-958852a7765e` | Jornais impressos e contexto de redação/notícias; imagem horizontal escura o suficiente para texto branco sobreposto. |
| IMG-02 | Destaque lateral Política; também artigo Política | 600px / 900px, q80 | `photo-1529107386315-e1a2ed48a620` | Congresso/edifício institucional e debate político; alt no hero é “Congresso”. |
| IMG-03 | Destaque lateral Tecnologia | 600px, q80 | `photo-1516321318423-f06f85e504b3` | Tecnologia digital, dispositivos e/ou pessoa usando computador; alt “Tecnologia”. |
| IMG-04 | Card Piauí | 900px, q80 | `photo-1519608487953-e999c86e7455` | Paisagem de céu noturno/crepúsculo, adequado a notícia regional; manter caráter editorial e natural. |
| IMG-05 | Card Brasil | 900px, q80 | `photo-1489493585363-d69421e0edd3` | Paisagem/ambiente relacionado ao cenário brasileiro; foto jornalística horizontal. |
| IMG-06 | Card Economia | 900px, q80 | `photo-1460925895917-afdab827c52f` | Análise financeira em computador/tela com gráficos e dados. |
| IMG-07 | Card Tecnologia | 900px, q80 | `photo-1518770660439-4636190af475` | Componentes eletrônicos, circuito ou placa tecnológica em close. |
| IMG-08 | Card Mundo | 900px, q80 | `photo-1521295121783-8a321d551ad2` | Globo, mapa ou referência visual a relações internacionais. |
| IMG-09 | Card Educação | 900px, q80 | `photo-1509062522246-3755977927d7` | Sala de aula, estudantes e/ou professor em atividade educativa. |
| IMG-10 | Card Saúde | 900px, q80 | `photo-1504813184591-01572f98c85f` | Profissional de saúde/ambiente clínico, visual claro e confiável. |
| IMG-11 | Card Cultura | 900px, q80 | `photo-1514525253161-7a46d19cd819` | Palco, show ou apresentação cultural com luzes e público. |

O HTML usa a mesma imagem IMG-02 no destaque lateral e no artigo Política. A imagem exibida no modal também vem da imagem do respectivo artigo. Produtos são caixas-placeholder de CSS, sem assets fotográficos.

## Verificação visual recomendada

Comparar a implementação e o HTML original lado a lado nas larguras de `1440px`, `1024px`, `800px`, `540px` e `390px`. Capturar página no topo e após carregar os cards; conferir posições de quebra, crop das fotos, altura do hero, sticky nav e modal. Para identidade rigorosa, manter o mesmo conteúdo, fontes locais disponíveis e fontes de imagem originais; comparar com browser/zoom iguais. As imagens remotas podem mudar ou deixar de carregar, então arquivar cópias licenciadas junto do projeto é necessário para repetibilidade.
