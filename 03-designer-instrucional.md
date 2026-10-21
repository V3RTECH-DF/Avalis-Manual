---
title: 3. Designer Instrucional e Professor
layout: default
nav_order: 4
---

# 3. Guia do Designer Instrucional e Professor

Este guia apresenta as diretrizes pedagógicas e técnicas para que designers instrucionais e professores estruturem tarefas, rubricas e fóruns com o suporte inteligente do Avalis.

---

## 1. Ativação do Avalis na Tarefa (`mod_assign`)

Ao criar ou editar uma atividade do tipo **Tarefa**:

1. Na seção **Método de Avaliação**, selecione obrigatoriamente **Rubrica** (`Rubric`).
2. Na seção **Tentativas de Envio**, configure **Reabrir tentativas** como **Automaticamente até passar** e limite o **Número máximo de tentativas** para **3**.
3. Na seção expandida **Avalis - Avaliação Formativa com IA**:
   - **Habilitar Avalis nesta Tarefa:** Marque como `Sim`.
   - **Gabarito Oculto / Orientações para a IA:** Insira as instruções pedagógicas confidenciais (veja a seguir).
   - **Tom do Feedback:** Escolha entre *Encorajador*, *Técnico-Acadêmico* ou *Direto e Objetivo*.
   - **Permitir Verificação Prévia de Rascunho:** Habilite para que os alunos possam autoavaliar rascunhos sem impacto na nota.

{: .tip }
> **Segredo Pedagógico do Gabarito Oculto:**  
> O campo *Gabarito Oculto* **nunca é visível para os estudantes**. Ele serve exclusivamente como guia de balizamento para a IA, indicando argumentos essenciais esperados, referências teóricas obrigatórias e equívocos frequentes que devem ser apontados no diagnóstico.

---

## 2. Boas Práticas no Desenho de Rubricas Nativas

A precisão da inteligência artificial depende diretamente da qualidade da redação dos critérios e níveis da rubrica.

### Exemplo de Rubrica Bem Estruturada

| Critério | Nível 0 (Insuficiente - 0 pts) | Nível 1 (Básico - 1 pt) | Nível 2 (Proficiente - 2 pts) | Nível 3 (Excelente - 3 pts) |
|---|---|---|---|---|
| **Fundamentação Teórica** | Não cita os autores estudados na Unidade 2 ou apresenta conceitos incorretos. | Cita autores, mas sem conectar diretamente com a proposta prática. | Aplica corretamente os conceitos da Unidade 2 articulados com a situação proposta. | Demonstra domínio profundo, contrastando autores e propondo soluções fundamentadas. |
| **Clareza e Estrutura** | Texto confuso, sem divisão de tópicos e com erros graves de concordância. | Estrutura compreensível, mas com transições abruptas entre parágrafos. | Texto fluido, bem pontuado, com introdução, desenvolvimento e conclusão claros. | Redação impecável, vocabulário técnico preciso e excelente coesão textual. |

{: .important }
> **Evite Critérios Subjetivos:**  
> Prefira descrições operacionais e observáveis (ex.: *"apresenta ao menos dois exemplos práticos"*) em vez de adjetivos vagos como *"trabalho bom"* ou *"satisfatório"*.

---

## 3. Fontes de Insumos e Contextualização do Curso

O Avalis compila automaticamente três camadas de informação para contextualizar a avaliação da IA:
1. **Enunciado e Anexos da Tarefa:** A descrição oficial da atividade e quaisquer arquivos de apoio anexados pelo professor na introdução (`introattachments`).
2. **Critérios da Rubrica Oficial:** Cada nível de cada critério com sua respectiva descrição e pontuação.
3. **Materiais Didáticos do Curso:** O Avalis lê os sumários das seções e títulos dos materiais do curso para que o feedback da IA sugira leituras e revisões pertinentes da própria disciplina.

---

## 4. Tutor Inteligente em Fóruns de Dúvidas (`mod_forum`)

O Avalis pode atuar como um mediador socrático nos Fóruns de Discussão da turma.

```mermaid
sequenceDiagram
    autonumber
    actor Aluno as Cursante
    participant Forum as Fórum de Dúvidas
    participant Avalis as Avalis Tutor
    actor Prof as Professor / Tutor

    Aluno->>Forum: "Não entendi a diferença entre Piaget e Vygotsky na Unidade 1"
    Forum->>Avalis: Evento post_created capturado
    Note over Avalis: Higieniza dados e lê materiais da Unidade 1
    Avalis-->>Forum: Resposta Socrática com badge "Tutor Virtual Avalis"<br/>"Excelente pergunta! Enquanto Piaget foca no desenvolvimento biológico individual, repare na pág. 14 como Vygotsky destaca a mediação social..."
    Prof->>Forum: Visualiza a interação e complementa caso necessário
```

### Configuração do Tutor no Fórum
1. Nas configurações do Fórum, marque a opção **Ativar Tutor Virtual Avalis**.
2. O tutor opera com o método socrático:
   - **Não entrega respostas prontas** para exercícios avaliativos.
   - Faz perguntas orientadoras que instigam o aluno a pensar criticamente.
   - Aponta exatamente em quais aulas, páginas ou vídeos do curso o tema foi abordado.
   - Todas as postagens recebem uma identificação visual clara (`Badge Tutor Virtual`) para total transparência.

---

## 5. Apoio Diagnóstico em Questões Dissertativas (`qtype_essay`)

Em questionários com questões do tipo ensaio/dissertativa, a correção manual de centenas de respostas longas pode levar semanas.

### Como Funciona
- Ao configurar a questão dissertativa no Questionário do Moodle, preencha o campo nativo **Informação para avaliadores** com o padrão de resposta esperado.
- O Avalis processa a resposta submetida pelo aluno, confronta com o gabarito do professor e gera:
  - **Pontos Fortes (`strengths`):** O que o aluno dominou com precisão.
  - **Oportunidades de Melhoria (`improvements`):** O que faltou ou foi articulado de forma equivocada.
  - **Devolutiva Diagnóstica Formatizada:** Um parágrafo coeso orientando os próximos passos de estudo.
- O professor pode aceitar a sugestão com um clique ou editar livremente a devolutiva antes de publicar a nota.
