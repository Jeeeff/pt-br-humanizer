# Humanizer PT-BR

Uma skill para Claude Desktop e Claude Code que remove marcas de texto gerado por IA em português do Brasil, tornando a escrita mais natural e humana.

Baseada no guia [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), adaptada e expandida com padrões específicos do PT-BR.

## Instalação

### Claude Desktop
1. Abra o Claude Desktop
2. Vá em **Configurações → Habilidades**
3. Adicione o arquivo `SKILL.md`

### Claude Code
```bash
mkdir -p ~/.claude/skills/humanizer-ptbr
cp SKILL.md ~/.claude/skills/humanizer-ptbr/
```

## Uso

### Claude Desktop
Inicie uma conversa e peça diretamente:
```
/humanizer-ptbr

[cole seu texto aqui]
```

Ou instrua naturalmente:
```
Humanize este texto: [seu texto]
```

### Claude Code
```
/humanizer-ptbr

[cole seu texto aqui]
```

## O que a skill faz

Detecta e corrige 25 padrões típicos de IA em PT-BR, depois aplica uma segunda revisão para capturar o que sobrou. O resultado final tem voz, ritmo e personalidade — não apenas ausência de padrões ruins.

## 25 Padrões Detectados

### Padrões de Conteúdo

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 1 | **Inflação de importância** | "marcando um momento pivô na evolução de..." | "foi criado em 1989 para coletar dados regionais" |
| 2 | **Vocabulário típico de IA em PT-BR** | "Ademais, é fundamental ressaltar... de forma abrangente" | linguagem direta e simples |
| 3 | **Gerúndios superficiais** | "simbolizando... refletindo... evidenciando..." | remover ou expandir com fontes reais |
| 4 | **Linguagem promocional** | "encravada na deslumbrante região, vibrante cidade" | "é uma cidade no interior da Bahia" |
| 5 | **Atribuições vagas** | "especialistas acreditam que desempenha papel crucial" | "segundo levantamento de 2021 da UFMG" |
| 6 | **Seção formulaica de desafios** | "Apesar dos desafios... continua a prosperar" | fatos específicos sobre os problemas reais |

### Padrões de Linguagem e Gramática

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 7 | **Evitação de "é"/"são"** | "serve como... funciona como... configura-se como" | "é... tem" |
| 8 | **Paralelismos negativos** | "Não se trata apenas de X; trata-se de Y" | ir direto ao ponto |
| 9 | **Regra dos três** | "inovação, inspiração e insights do setor" | número natural de itens |
| 10 | **Rotação de sinônimos** | "protagonista... personagem principal... figura central... herói" | repetir a palavra certa |
| 11 | **Falsos intervalos** | "do Big Bang à teia cósmica, do nascimento das estrelas à matéria escura" | listar os tópicos diretamente |

### Padrões de Estilo

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 12 | **Travessão excessivo** | "instituições — não a população — ainda assim persiste —" | vírgulas e pontos |
| 13 | **Negrito excessivo** | "**OKRs**, **KPIs**, **BMC**" | "OKRs, KPIs, BMC" |
| 14 | **Listas com cabeçalho em negrito** | "**Desempenho:** O desempenho foi aprimorado" | converter para prosa |
| 15 | **Title Case nos títulos** | "Negociações Estratégicas E Parcerias Globais" | "Negociações estratégicas e parcerias globais" |
| 16 | **Emojis decorativos** | "🚀 **Fase de Lançamento:** 💡 **Insight Chave:**" | remover emojis |
| 17 | **Hifenização excessiva** | "equipe multi-funcional, alta-qualidade, tomada-de-decisão" | "equipe multifuncional, alta qualidade, tomada de decisão" |

### Padrões de Comunicação

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 18 | **Artefatos de chatbot** | "Espero ter ajudado! Fique à vontade para perguntar" | remover completamente |
| 19 | **Avisos de corte de conhecimento** | "com base nas informações disponíveis, parece ter sido fundada..." | "foi fundada em 1994, segundo a Junta Comercial" |
| 20 | **Tom bajulador** | "Que ótima pergunta! Você está absolutamente certo!" | responder diretamente |
| 21 | **Abertura com "No cenário atual"** | "No cenário atual, marcado por constantes transformações..." | começar com fato concreto |
| 22 | **Conclusões genéricas positivas** | "O futuro parece promissor. Tempos empolgantes estão por vir" | fato ou plano concreto |

### Enchimento e Hedging

| # | Padrão | Antes | Depois |
|---|--------|-------|--------|
| 23 | **Frases de enchimento** | "A fim de", "Tendo em vista que", "Vale destacar que" | formas diretas |
| 24 | **Hedging excessivo** | "poderia potencialmente ser argumentado que talvez..." | "pode afetar os resultados" |
| 25 | **Conclusões com "Portanto/Assim"** | "Portanto, fica evidente que as empresas precisam se adaptar" | consequência direta, sem anúncio |

## Exemplo Completo

**Antes:**
> No cenário atual, marcado por constantes transformações tecnológicas, a programação assistida por IA representa um testemunho duradouro do potencial transformador dos grandes modelos de linguagem. Não se trata apenas de autocompletar; trata-se de desbloquear a criatividade em escala. A ferramenta serve como catalisador. O assistente funciona como parceiro. Ademais, a capacidade de gerar documentação demonstra como a IA pode contribuir para melhores resultados, evidenciando a intrincada interação entre automação e julgamento humano. Em conclusão, o futuro parece promissor. Fique à vontade para me pedir que expanda qualquer seção!

**Depois:**
> Assistentes de IA para programação aceleram as partes chatas. Não tudo. Definitivamente não arquitetura.
>
> São ótimos em boilerplate: config, scaffolding de teste, refatorações repetitivas. Também são ótimos em parecer certos enquanto estão errados. Já aceitei código que compilava, passava no lint e ainda assim estava errado porque parei de ler direito.
>
> As métricas de produtividade não fecham. "Taxa de aceitação de sugestões" não é taxa de correção, que não é valor entregue. Se você não tem testes, está chutando — com mais confiança do que deveria.

## Referências

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) — fonte primária (inglês)
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) — organização mantenedora

## Histórico de Versões

- **1.0.0** — Versão inicial em português do Brasil, com 25 padrões mapeados especificamente para PT-BR
