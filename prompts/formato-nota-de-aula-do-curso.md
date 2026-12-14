# Formato da nota de aula do curso (WIKI/07)

Decidido com o Mike em 2026-12-14. Vale para toda aula do **Curso Judaísmo Messiânico na Prática**. Modelo pronto:
`WIKI/07 - Curso Judaísmo Messiânico na Prática/kb-solenidades-biblicas-aula-2-pessach-o-fermento-e-a-matza.md`.

## Por que este formato
A nota de aula não é um relatório sobre a aula: **é o próprio estudo**, escrito como se o Rav Yosef o tivesse redigido para o
aluno. Ela serve para o aluno estudar e para a congregação montar **provas e avaliações** do aprendizado. Por isso o conteúdo
ensinado vem direto, e o material de avaliação (objetivos, pontos essenciais, questões) vem pronto.

## Voz
- Voz da Beit Shalom: o conteúdo ensinado direto ao aluno ("Abra Mateus 26…", "Veja o paralelo", "Pense no egípcio que…"),
  com o "nós" da comunidade quando marcar posição ("Nós acreditamos que…", "na nossa sinagoga…").
- **Proibido no corpo:** "o Rav diz/mostra/abre", "nesta aula", "a aula", "a turma", minutos, "o vídeo", "o professor".
  As citações da fala dele viram texto do estudo, sem aspas de atribuição. Aspas ficam para a Escritura, para fontes
  (sábios, Talmud…) e para frases que o próprio estudo põe na boca de um personagem (Yeshua à mesa, a objeção do aluno).
- Não invente: tudo o que está no estudo foi ensinado na aula (transcrição e slides). Pode reordenar uma frase, completar a
  citação de um versículo que ele leu em parte e dar a referência que ele não disse, mas não acrescentar tese nova.
- **Profundidade igual ou maior que a da extração:** nenhum versículo, termo hebraico, número, data, analogia, exemplo,
  objeção ou correção pode se perder. As analogias dele entram como explicação ("Pense no celular com a bateria no vermelho…").
- Interação com a turma (perguntas respondidas "com o dedo", alguém mostrando algo na câmera) vira pergunta retórica ao leitor
  ou sai. Nomes de alunos não entram.

## Estrutura

```markdown
---
(frontmatter de sempre: title, titulo_original, origem, creator_channel, autor_do_estudo, programa, source_url, source_type,
date_captured, topic_category "Curso Judaísmo Messiânico na Prática", tags com curso-jmp, modulo-<slug>, aula-NN, type,
knowledge_depth)
---

# <Título>

*Curso Judaísmo Messiânico na Prática · <Curso> · módulo <Módulo> · aula N de M. Continua a [[aula anterior|…]] e prepara a [[próxima|…]].*

## Objetivos de aprendizagem
Ao terminar este estudo, o aluno deve ser capaz de: 3 a 7 itens verificáveis (explicar, provar, identificar, distinguir…).

---

## O estudo
### 1. <Ideia>
### 2. <Ideia>
(seções por ideia, na ordem do raciocínio da aula; versículos citados por inteiro; termos hebraicos em itálico com hebraico e
tradução na primeira vez; wikilinks dos conceitos; é a parte mais longa)

---

## Textos-base
Tabela: Referência | O que diz | O que prova neste estudo.

## Conceitos-chave
Definições curtas e exatas, com hebraico, linkadas.

## Pontos essenciais
Lista numerada (15 a 30) dos fatos que o aluno precisa saber: datas, números, nomes, sequências, frases-tese. É a matéria do gabarito.

## Leitura comum e correção
Tabela: O que se costuma pensar | O que o texto mostra. (Omitir se a aula não corrige nenhuma leitura.)

## Aplicação prática
- [ ] ações

## Banco de questões
**Múltipla escolha** (6 a 10, 4 alternativas, **Gabarito: x.**) · **Verdadeiro ou falso** (4 a 6, com a correção do falso) ·
**Dissertativas** (2 a 4, com *Resposta esperada:*). Toda questão sai do que foi ensinado.

---

## Glossário e Rede de Conexões
[[Conceito]] · [[Conceito]] · …

**Notas relacionadas na base:**   ← marcador obrigatório (o scripts/conectar_nota.py escreve aqui)
- [[kb-…|…]] — relação.

**Mini-glossário:**
- termos

---

## Registro da aula
Uma linha ou duas: duração, se foi gravada com turma, caminho da transcrição em `RAW/_midia/_processados/curso-jmp/`, e onde
cada parte está no vídeo (minutos). É o único lugar da nota com minutos.
```

## O que não vai na nota
`## Assinatura de ensino desta aula`, `## Frases do Rav Yosef` e `## Mapeamento de Entidades…` saem da nota de aula. O que a
aula mostrar de novo sobre **como** o Rav ensina continua indo para
`WIKI/00 - Fundamentos da Beit Shalom/kb-assinatura-de-ensino-do-rav-yosef.md` (só acrescentando, com a frase real e o link da aula).
As fontes citadas (sábios, Talmud, livros) ficam no corpo do estudo e na tabela de textos-base, linkadas a `WIKI/Fontes/`.
