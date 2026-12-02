# OfficeSupply Online — Experimento A/B

## Estrutura
- `index.html`: entrada do projeto; direciona para a variante B.
- `controle/index.html`: Versão A (controle), baseada na página fornecida.
- `variante/index.html`: Versão B (nova Home com banner, benefícios e vitrine).
- `variante/kit-escritorio.html`: página de detalhes do kit.
- `variante/mouse-ergonomico.html`: página de detalhes do mouse e ilustração explicativa.
- `style.css`: sistema visual compartilhado e responsivo.
- `assets/`: imagens fornecidas no exercício.

## Como executar localmente
1. Extraia o ZIP.
2. Abra a pasta no VS Code.
3. Instale a extensão Live Server (ou use outro servidor estático).
4. Clique com o botão direito em `index.html` e escolha **Open with Live Server**.
5. Para comparar, abra `/controle/index.html` e `/variante/index.html`.

Também é possível publicar a pasta inteira em um único projeto Vercel. As URLs ficarão:
- Controle A: `https://SEU-DOMINIO/controle/`
- Variante B: `https://SEU-DOMINIO/variante/`
- Produto kit: `https://SEU-DOMINIO/variante/kit-escritorio.html`
- Produto mouse: `https://SEU-DOMINIO/variante/mouse-ergonomico.html`

## Observações importantes
- Os preços foram mantidos conforme o HTML fornecido e devem ser tratados como dados demonstrativos.
- O arquivo de imagem do mouse é um infográfico comparativo, não uma foto isolada do produto; por isso ele é identificado como ilustração na página.
- Não foram inventados frete grátis, prazo de entrega, estoque, avaliações, garantia ou especificações não presentes nos arquivos.
- O carrinho é demonstrativo, baseado em `localStorage`; não existe checkout nem integração de pagamento.
