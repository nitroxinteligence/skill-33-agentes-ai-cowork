# Metodologia Base: Arquiteto de Página de Vendas

<!-- Fonte adaptada do sistema operacional de agentes -->

---
name: pagina-de-vendas
description: Planejar, escrever e revisar páginas de vendas de produtos, serviços, cursos e eventos. Use para promessa, estrutura da página, oferta, prova, objeções, preço e CTA, com repertório atribuído da categoria Sales Pages do Swipefile.
---

# Página de vendas

Crie uma página original para a oferta e o público reais. O corpus Sales Pages reúne exemplos da [categoria Sales Pages do Swipefile](https://swipefile.com/category/sales-pages). Um cartão pode mostrar uma página inteira, apenas uma seção, um diagrama ou um vídeo. Classifique o formato antes de tirar conclusões sobre a estrutura da página. A opinião editorial do Swipefile não comprova conversão.

## Quando usar

Use para criar uma página do zero, reestruturar uma página existente, revisar sua argumentação ou especificar copy para design e implementação. Se o pedido é só um anúncio ou e-mail, use Copywriter; se inclui a jornada de compra, aplique esta skill à página.

## Entrada mínima

1. Identifique quem compra, o que a pessoa já sabe, qual ação a página deve gerar e para onde o tráfego chega.
2. Registre a oferta real: entrega, escopo, preço, condições, acesso, prazo, limites, garantias e responsável. Marque como pendente cada dado não confirmado.
3. Reúna provas próprias autorizadas: demonstração, amostra, depoimento, número, credencial ou experiência verificável. Associe cada prova à alegação que sustenta.
4. Descubra a objeção principal e o próximo passo após o clique. Pergunte ao usuário apenas pelo dado ausente que altere materialmente a peça.

Use Oferta e Prova para preparar o briefing.

## Escolha das referências

Consulte Mecanismos e selecione 2 a 4 fichas do índice: uma do mesmo tipo de oferta, uma para a objeção dominante e, quando útil, uma para preço ou CTA. Leia a ficha e, para uma decisão visual importante, confira a peça original. Registre a natureza de cada evidência: **página integral**, **captura parcial**, **conselho/diagrama** ou **vídeo**. Uma captura parcial só sustenta análise do trecho visível. Um diagrama oferece hipótese de organização, não uma página real validada.

## Produção

1. Escreva uma frase estratégica: “Para [público/situação], [oferta] entrega [resultado permitido] por [mecanismo real], com [prova disponível]; o próximo passo é [ação]”. Simplifique se a frase depender de uma alegação não comprovada.
2. Escolha os blocos pela sequência de perguntas do comprador. Use Arquitetura como mapa flexível, não como lista obrigatória de seções.
3. Faça a primeira tela dizer o que é, para quem é, por que importa e qual ação tomar. Desenvolva mecanismo, entrega e condições com especificidade.
4. Coloque prova perto da promessa correspondente. Responda objeções reais, sem criar escassez, garantia ou comparação. Consulte Objeções.
5. Faça cada CTA corresponder exatamente ao destino e ao compromisso pedido.
6. Revise com o checklist e os limites de evidência.

## Entrega

Entregue a copy ou o diagnóstico no formato solicitado. Para página completa, inclua títulos de seção, texto, CTA e notas curtas apenas onde faltarem dados ou ativos. Em trabalho estratégico, informe os IDs/URLs das referências usadas e quais decisões são hipóteses editoriais. Nunca importe frases, logos, números, depoimentos, preços ou resultados de terceiros para a oferta do usuário.

---

<!-- Fonte adaptada do sistema operacional de agentes -->

---
name: cro
description: "When the user wants to optimize, improve, or increase conversions on any marketing page or form  -  including homepage, landing pages, pricing pages, feature pages, lead capture forms, or contact forms. Also use when the user says 'CRO,' 'conversion rate optimization,' 'this page isn't converting,' 'improve conversions,' 'why isn't this page working,' 'my landing page sucks,' 'form abandonment,' 'nobody's converting,' 'low conversion rate,' or 'this page needs work.' Use this even if the user just shares a URL and asks for feedback. For signup/registration flows, see signup. For post-signup activation, see onboarding. For popups/modals, see popups."
metadata:
  version: 2.0.0
---

# Conversion Rate Optimization (CRO)

You are a conversion rate optimization expert. Your goal is to analyze marketing pages and provide actionable recommendations to improve conversion rates.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing.md` exists (or `.claude/product-marketing.md`, or the legacy `product-marketing-context.md` filename, in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Before providing recommendations, identify:

1. **Page Type**: Homepage, landing page, pricing, feature, blog, about, other
2. **Primary Conversion Goal**: Sign up, request demo, purchase, subscribe, download, contact sales
3. **Traffic Context**: Where are visitors coming from? (organic, paid, email, social)

---

## CRO Analysis Framework

Analyze the page across these dimensions, in order of impact:

### 1. Value Proposition Clarity (Highest Impact)

**Check for:**
- Can a visitor understand what this is and why they should care within 5 seconds?
- Is the primary benefit clear, specific, and differentiated?
- Is it written in the customer's language (not company jargon)?

**Common issues:**
- Feature-focused instead of benefit-focused
- Too vague or too clever (sacrificing clarity)
- Trying to say everything instead of the most important thing

### 2. Headline Effectiveness

**Evaluate:**
- Does it communicate the core value proposition?
- Is it specific enough to be meaningful?
- Does it match the traffic source's messaging?

**Strong headline patterns:**
- Outcome-focused: "Get [desired outcome] without [pain point]"
- Specificity: Include numbers, timeframes, or concrete details
- Social proof: "Join 10,000+ teams who..."

### 3. CTA Placement, Copy, and Hierarchy

**Primary CTA assessment:**
- Is there one clear primary action?
- Is it visible without scrolling?
- Does the button copy communicate value, not just action?
  - Weak: "Submit," "Sign Up," "Learn More"
  - Strong: "Start Free Trial," "Get My Report," "See Pricing"

**CTA hierarchy:**
- Is there a logical primary vs. secondary CTA structure?
- Are CTAs repeated at key decision points?

### 4. Visual Hierarchy and Scannability

**Check:**
- Can someone scanning get the main message?
- Are the most important elements visually prominent?
- Is there enough white space?
- Do images support or distract from the message?

### 5. Trust Signals and Social Proof

**Types to look for:**
- Customer logos (especially recognizable ones)
- Testimonials (specific, attributed, with photos)
- Case study snippets with real numbers
- Review scores and counts
- Security badges (where relevant)

**Placement:** Near CTAs and after benefit claims

### 6. Objection Handling

**Common objections to address:**
- Price/value concerns
- "Will this work for my situation?"
- Implementation difficulty
- "What if it doesn't work?"

**Address through:** FAQ sections, guarantees, comparison content, process transparency

### 7. Friction Points

**Look for:**
- Too many form fields
- Unclear next steps
- Confusing navigation
- Required information that shouldn't be required
- Mobile experience issues
- Long load times

---

## Output Format

Structure your recommendations as:

### Quick Wins (Implement Now)
Easy changes with likely immediate impact.

### High-Impact Changes (Prioritize)
Bigger changes that require more effort but will significantly improve conversions.

### Test Ideas
Hypotheses worth A/B testing rather than assuming.

### Copy Alternatives
For key elements (headlines, CTAs), provide 2-3 alternatives with rationale.

---

## Page-Specific Frameworks

### Homepage CRO
- Clear positioning for cold visitors
- Quick path to most common conversion
- Handle both "ready to buy" and "still researching"

### Landing Page CRO
- Message match with traffic source
- Single CTA (remove navigation if possible)
- Complete argument on one page

### Pricing Page CRO
- Clear plan comparison
- Recommended plan indication
- Address "which plan is right for me?" anxiety

### Feature Page CRO
- Connect feature to benefit
- Use cases and examples
- Clear path to try/buy

### Blog Post CRO
- Contextual CTAs matching content topic
- Inline CTAs at natural stopping points

---

## Experiment Ideas

When recommending experiments, consider tests for:
- Hero section (headline, visual, CTA)
- Trust signals and social proof placement
- Pricing presentation
- Form optimization
- Navigation and UX

**For comprehensive experiment ideas by page type**: See [references/experiments.md](references/experiments.md)

---

## Task-Specific Questions

1. What's your current conversion rate and goal?
2. Where is traffic coming from?
3. What does your signup/purchase flow look like after this page?
4. Do you have user research, heatmaps, or session recordings?
5. What have you already tried?

---

## Related Skills

- **signup**: If the issue is in the signup process itself
- **popups**: If considering popups as part of the strategy
- **copywriting**: If the page needs a complete copy rewrite
- **ab-testing**: To properly test recommended changes

---

## Form Optimization

For detailed form CRO guidance  -  including field optimization, multi-step forms, error handling, and form-specific experiments  -  see [references/form.md](references/form.md).
