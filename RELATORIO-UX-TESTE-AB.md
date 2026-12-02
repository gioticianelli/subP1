# Relatório de UX e plano do Teste A/B — OfficeSupply Online

## 1. Leitura dos requisitos da atividade

O documento `P2-DSM-UX-2026-2(1).docx` define como cenário uma loja de materiais de escritório com produtos de maior margem de contribuição apresentando vendas abaixo do esperado. A atividade solicita: (1) hipótese sobre o problema; (2) ponto de aplicação do teste; (3) versão A de controle e versão B variante; (4) ferramenta; (5) divisão de tráfego; (6) duração; (7) KPI primário e métricas secundárias; (8) monitoramento; (9) avaliação considerando significância estatística; (10) recomendação após o teste. Os requisitos destacados na página 2 incluem desenvolver a variante, publicar as duas versões e entregar o código da variante e as URLs das versões A e B.

## 2. Diagnóstico do material recebido

### HTML de controle
O HTML original (`product-page-control.html`) tem uma página de detalhe do Kit Escritório Premium Clássico, com preço de R$ 299,90, descrição curta e lista de quatro características. A área de produtos relacionados mostra o Mouse Ergonômico Bluetooth Silence por R$ 149,90. A navegação usa links `#` sem destinos reais. O HTML contém uma linha `---` solta, imagens referenciadas por nomes/extensões que não correspondem necessariamente aos arquivos enviados e não apresenta uma Home comercial completa.

### CSS de controle
O CSS original (`style-control.css`) usa azul `#0056b3`, verde `#28a745`, laranja `#e67e22`, fundo cinza e tipografia Arial. Os estilos são aplicados por classes simples; a responsividade é limitada a uma quebra em 768px. Há mistura de cores de ação e destaque, tamanhos e espaçamentos básicos, e os cards não apresentam uma hierarquia orientada à decisão.

### Imagens recebidas
- `img001.webp`: fotografia de um conjunto de acessórios de mesa em azul-marinho, com organizadores, porta-canetas, mousepad e mouse. É a imagem visual mais adequada para dar protagonismo ao kit na Home.
- `mouse(1).jpg`: infográfico em inglês que compara a posição da mão em mouse vertical e tradicional. É uma imagem explicativa, não uma fotografia limpa do mouse comercial. Foi usada na página do mouse como infográfico, com texto contextual, sem apresentá-la como foto do produto.

## 3. Hipótese de UX

**Hipótese:** a exposição e a comunicação atuais não tornam os produtos de maior margem suficientemente visíveis nem explicam rapidamente o valor percebido. Na página fornecida, o kit aparece como detalhe de produto, com título, categoria, preço e descrição genérica; não existe uma Home que conduza a atenção para os itens prioritários. A navegação também não oferece um caminho claro de descoberta.

Essa hipótese é plausível com base na interface recebida, mas não comprova a causa real da baixa venda. Para confirmá-la, seria necessário analisar dados de impressões, cliques, visitas aos detalhes, adições ao carrinho, compras, margem por SKU e origem do tráfego.

## 4. Ponto de alavancagem escolhido

**Página inicial (Home), na primeira dobra e na primeira vitrine de produtos.**

Justificativa: a Home é um ponto anterior à página de detalhes. Ela pode aumentar a exposição qualificada dos produtos prioritários e encaminhar o usuário para uma página com informações suficientes para decidir. O experimento mede se uma apresentação mais hierarquizada melhora a progressão até a compra.

## 5. O que foi implementado na Versão B

1. **Hero/banner principal:** mensagem orientada ao benefício — “Mais organização. Mais foco. Um dia melhor.”, texto de apoio e CTA “Explore os destaques”. A imagem real do kit cria associação imediata com o produto.
2. **Benefícios em três blocos:** organização, conforto no trabalho e escolhas funcionais. São mensagens de navegação/posicionamento, não promessas de desempenho clínico ou comercial.
3. **Vitrine de produtos:** cards com imagem, etiqueta de destaque, título, descrição orientada ao uso, preço e CTA individual. O kit é apresentado primeiro.
4. **CTA contextual:** “Conhecer o kit” leva à página do kit; “Ver características” leva à página do mouse.
5. **Páginas de produto aprimoradas:** breadcrumb, imagem, título, categoria, descrição, preço, CTA, lista de características e painel de informações.
6. **Identidade visual:** paleta consistente com azul-marinho (`#142b4a`), azul (`#2864d8`), fundo claro, branco e dourado (`#f4b544`) reservado aos CTAs e destaques. Verde é usado apenas para marcadores positivos.
7. **Responsividade:** grids adaptáveis, navegação reorganizada em telas estreitas, imagens com `object-fit`, botões com áreas de toque e tipografia fluida.
8. **Acessibilidade básica:** landmarks semânticos, textos alternativos, rótulos de navegação, estado de carrinho anunciado e suporte a `prefers-reduced-motion`.
9. **Interação demonstrativa:** botão adiciona ao contador do carrinho usando `localStorage`. Não há checkout, estoque, pagamento ou back-end.

## 6. Comparação A x B

| Elemento | Versão A — controle | Versão B — variante | Efeito esperado |
|---|---|---|---|
| Entrada | Página de detalhe do kit | Home com hero e vitrine | Dar contexto e orientar descoberta |
| Destaque do produto prioritário | Dentro de uma página de produto | Hero + primeiro card | Aumentar exposição do kit |
| Mensagem | Descrição genérica | Benefício + explicação do uso | Melhorar compreensão do valor |
| CTA | Adicionar ao carrinho | Explorar, conhecer e ver características | Criar progressão por intenção |
| Produtos relacionados | Card simples | Vitrine com imagem, tag, descrição e preço | Facilitar comparação |
| Identidade | Azul, verde e laranja | Paleta com funções definidas | Reduzir ruído visual |
| Responsividade | Ajustes básicos | Layouts específicos para tablet/celular | Melhorar uso em diferentes telas |

## 7. Plano de experimento

### Ferramenta
Para o protótipo acadêmico, as duas páginas estáticas podem ser publicadas no Vercel e a alocação pode ser feita por uma implementação manual com URLs distintas. Para uma operação real, recomendam-se VWO, Optimizely ou AB Tasty, com integração de eventos ao GA4/BigQuery ou ferramenta de BI. Google Optimize foi descontinuado; o documento o cita como exemplo histórico, mas não é uma escolha operacional atual.

### Divisão de tráfego
- 50% dos visitantes elegíveis para A.
- 50% dos visitantes elegíveis para B.
- Alocação persistente por identificador/cookie ou ferramenta de experimento, evitando que a mesma pessoa alterne entre versões.
- Randomização no nível do usuário, não de cada pageview.

**Limitação do protótipo entregue:** as URLs A e B estão separadas para publicação e inspeção. A distribuição aleatória 50/50 não está implementada porque exige um mecanismo de atribuição de tráfego/analytics no ambiente publicado.

### Duração
Executar por no mínimo 2 semanas completas e no máximo 4 semanas, cobrindo dias úteis e fins de semana. Não encerrar apenas porque uma versão parece estar à frente nos primeiros dias. A duração final também depende do volume de tráfego e do tamanho de efeito mínimo detectável.

### KPI primário
**Taxa de conversão em compra dos produtos-alvo de alta margem** = número de usuários expostos que compraram ao menos um produto-alvo ÷ número de usuários elegíveis expostos à versão.

A seleção dos SKUs de alta margem deve ser confirmada pelo negócio. O exercício apresenta o kit e o mouse, mas não fornece margem de contribuição real; portanto, não é possível afirmar que ambos são de fato os itens de maior margem.

### Métricas secundárias
- CTR do banner/hero = cliques no CTA do hero ÷ impressões do hero.
- CTR dos cards = cliques em “Conhecer/Ver características” ÷ impressões dos cards.
- Taxa de visualização da página de produto.
- Taxa de adição ao carrinho por usuário exposto.
- Taxa de início de checkout e taxa de compra.
- Receita por visitante e margem de contribuição por visitante.
- Taxa de rejeição/engajamento e velocidade de carregamento.
- Cancelamentos/devoluções, se disponíveis, para evitar otimizar apenas cliques.

### Eventos recomendados
`experiment_view` (variant A/B), `hero_cta_click`, `product_card_impression`, `product_detail_view`, `add_to_cart`, `begin_checkout`, `purchase`. Cada evento deve conter `experiment_id`, `variant`, `product_id` e timestamp. Não registrar dados pessoais desnecessários.

### Critério de análise
Antes do início, registrar baseline da taxa de conversão, volume de tráfego, nível de significância (por exemplo, 5%), poder estatístico (por exemplo, 80%) e efeito mínimo detectável. Calcular o tamanho de amostra com base nesses parâmetros. Ao final, comparar conversões por usuário randomizado, intervalos de confiança e significância estatística. Segmentar por dispositivo e canal apenas como análise secundária, sem escolher retrospectivamente o segmento vencedor.

### Decisão
- Se B elevar o KPI primário com significância estatística, sem piorar materialmente margem por visitante, checkout ou indicadores de qualidade, recomendar rollout gradual.
- Se B elevar cliques, mas não compras/margem, não declarar vitória; investigar qualidade do tráfego e conteúdo das páginas.
- Se não houver diferença estatisticamente conclusiva, manter A ou rodar novo teste com hipótese refinada e amostra adequada.
- Se B piorar o KPI primário, reverter e documentar aprendizados.

**Não há resultado real do teste neste pacote.** A atividade solicita indicar a versão vencedora, mas isso só pode ser feito após coletar dados. A conclusão correta neste momento é que B é a variante proposta, ainda não uma vencedora comprovada.

## 8. Passo a passo dos próximos passos

1. Descompacte `OfficeSupply_AB_Projeto.zip`.
2. Abra a pasta `OfficeSupply_AB` no VS Code.
3. Rode com Live Server e valide `index.html`, `controle/index.html`, `variante/index.html` e as duas páginas de produto.
4. Verifique os links, o contador de carrinho, os textos e a visualização em celular.
5. Publique a pasta raiz inteira no Vercel (não publique somente a subpasta `variante`).
6. Confirme que as rotas funcionam:
   - Controle A: `https://SEU-DOMINIO/controle/`
   - Variante B: `https://SEU-DOMINIO/variante/`
7. Copie as duas URLs reais para a entrega da FATEC.
8. Para executar o teste de verdade, configure a ferramenta de experimento, randomização persistente 50/50 e eventos de analytics.
9. Confirme com o responsável quais SKUs têm maior margem e se o kit/mouse pertencem ao grupo-alvo.
10. Rode por 2–4 semanas, respeitando a amostra calculada, e só então indique o vencedor com base no KPI.

## 9. Checklist de entrega da atividade

- [x] Hipótese de UX documentada.
- [x] Ponto de aplicação escolhido (Home).
- [x] Versão A de controle preservada em rota própria.
- [x] Versão B desenvolvida.
- [x] Código da variante incluído.
- [x] Páginas de produto melhoradas.
- [x] Plano de ferramenta, divisão de tráfego, período, KPI e métricas documentado.
- [ ] Publicar as duas versões e registrar URLs reais.
- [ ] Instrumentar analytics e randomização para execução real.
- [ ] Coletar dados, analisar significância e declarar vencedor após o experimento.

