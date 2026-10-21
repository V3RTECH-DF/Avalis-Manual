---
title: 1. Visão Geral
layout: default
nav_order: 2
---

# 1. Visão Geral e Fundamentos Pedagógicos

## A Nota como Obstáculo Pedagógico

Na educação tradicional, a atribuição precoce de uma nota numérica atua frequentemente como um encerramento prematuro do raciocínio. Estudos clássicos em avaliação educacional (como as pesquisas de Ruth Butler e de Black & Wiliam) demonstram que, ao receberem uma nota acompanhada de comentários, os estudantes fixam sua atenção no número e ignoram as orientações textuais de melhoria.

{: .important }
> **O Paradigma da Avaliação Formativa:**  
> A aprendizagem significativa não acontece na atribuição do veredito, mas no intervalo entre a identificação do equívoco e a sua reelaboração. O Avalis foi projetado para sustentar esse intervalo, fornecendo diagnósticos ricos e claros para que o cursante saiba exatamente onde avançar.

O Avalis adota o princípio de que a inteligência artificial não deve ser usada para classificar pessoas, mas para ampliar o tempo de tutoria e feedback de qualidade.

---

## O Ciclo Formativo de 3 Tentativas

Para operacionalizar a avaliação formativa sem sobrecarregar a equipe docente com dezenas de correções manuais sucessivas, o Avalis estrutura o fluxo de envio em até **três etapas de aprimoramento**:

```mermaid
flowchart TD
    subgraph S1["Tentativa 1"]
        E1["Envio da Tarefa"] --> IA1["Avaliação Formativa via IA"]
        IA1 --> N1{"Atingiu a nota<br/>de aprovação?"}
        N1 -- Sim --> OK1["Aprovado com Sucesso<br/>(Tentativa Concluída)"]
        N1 -- Não --> R1["Reabertura Automática<br/>+ Diagnóstico Orientador"]
    end

    subgraph S2["Tentativa 2"]
        R1 --> E2["Refação e Reenvio"]
        E2 --> IA2["Nova Avaliação Diagnóstica"]
        IA2 --> N2{"Atingiu a nota<br/>de aprovação?"}
        N2 -- Sim --> OK2["Aprovado com Sucesso"]
        N2 -- Não --> R2["Segunda Reabertura<br/>+ Diagnóstico Aprofundado"]
    end

    subgraph S3["Tentativa 3 (Final)"]
        R2 --> E3["Última Refação"]
        E3 --> IA3["Avaliação IA Final"]
        IA3 --> N3{"Atingiu a nota?"}
        N3 -- Sim --> OK3["Aprovado"]
        N3 -- Não --> FS["Encaminhamento para a<br/>Fila de Socorro (Professor)"]
    end

    classDef ok fill:#d4edda,stroke:#28a745,color:#155724;
    classDef warn fill:#fff3cd,stroke:#ffc107,color:#856404;
    classDef danger fill:#f8d7da,stroke:#dc3545,color:#721c24;

    class OK1,OK2,OK3 ok;
    class R1,R2 warn;
    class FS danger;
```

### Regras do Ciclo
1. **Tentativa 1 (Exploratória e Diagnóstica):** O cursante elabora sua resposta inicial. Caso sua pontuação na rubrica fique abaixo da nota de corte da tarefa, o Moodle não encerra o processo: ele reabre a submissão e apresenta um diagnóstico detalhado, destacando pontos fortes e pontos a melhorar em cada critério da rubrica.
2. **Tentativa 2 (Aprofundamento e Correção de Rota):** O cursante ajusta seu trabalho com base no diagnóstico. Se ainda necessitar de ajustes, recebe um novo retorno focado nos pontos remanescentes.
3. **Tentativa 3 (Consolidação):** Se mesmo após a terceira tentativa o cursante não atingir os critérios mínimos esperados, a submissão é bloqueada para novas edições e **automaticamente enviada para a Fila de Socorro do Painel de Gestão**, onde um professor ou tutor humano assumirá a mediação personalizada.

---

## Privacidade por Padrão e Conformidade LGPD

O tratamento de dados de estudantes em ambientes virtuais de aprendizagem exige rigor absoluto quanto à privacidade e à proteção de dados pessoais (Lei Geral de Proteção de Dados — Lei nº 13.709/2018 e GDPR).

{: .warning }
> **Garantia de Não Exposição:**  
> Nenhum dado identificador do cursante (como nome, endereço de e-mail, CPF, matrícula institucional ou número de telefone) é transmitido aos servidores do modelo de inteligência artificial.

### Como funciona a sanitização em tempo real:
- **Higienização Léxica Prévia:** Antes de compilar a mensagem enviada à IA, o Avalis intercepta o texto da submissão e substitui expressões regulares que correspondam a identificadores pessoais:
  - E-mails são substituídos pelo token neutro `[EMAIL]`.
  - CPFs ou documentos de identificação são substituídos por `[DOCUMENTO]`.
  - Matrículas e registros acadêmicos tornam-se `[MATRICULA]`.
- **Arquivos Anexados:** O extrator interno de documentos converte arquivos DOCX, ODT e PDF diretamente em memória, executando os mesmos filtros de higienização no texto extraído antes de qualquer processamento externo.
- **Suporte Oficial à Privacy API do Moodle:** O plugin implementa a interface `\core_privacy\local\metadata\null_provider`, certificando perante as auditorias institucionais do Moodle que o Avalis não armazena dados de rastreamento de navegação externa nem cruza perfis pessoais fora do ambiente institucional.

---

## Rubricas Nativas: A Garantia de Não Aprisionamento

Muitas ferramentas comerciais de IA para educação forçam a instituição a utilizar sistemas proprietários de notas, gerando dependência tecnológica. O Avalis segue rigorosamente o ecossistema aberto do Moodle:

- **Nenhum Cálculo Opaco:** A IA não "inventa" nem atribui a nota final por conta própria. Ela atua estritamente selecionando os níveis definidos pelo designer instrucional na ferramenta nativa de rubricas do Moodle (`gradingform_rubric`).
- **Cálculo Oficial Centralizado:** O cálculo matemático da pontuação final, pesos dos critérios e conversão para a escala de notas do livro de notas (`gradebook`) é executado exclusivamente pelo motor nativo do Moodle.
- **Backup e Restauração Standard:** Cursos que utilizam o Avalis podem ser exportados via backup padrão do Moodle (`.mbz`) e restaurados em qualquer outro servidor Moodle sem perda de configurações ou dados.
