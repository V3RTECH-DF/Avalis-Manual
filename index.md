---
title: Início
layout: default
nav_order: 1
---

# Avalis — Manual do Usuário e Guia de Adoção

Bem-vindo ao manual oficial do **Avalis** (`local_avalis`), a plataforma de avaliação formativa autônoma e inteligência pedagógica integrada nativamente ao Moodle.

{: .note }
> **O que é o Avalis?**  
> O Avalis transforma o Moodle ao integrar a inteligência artificial generativa não como um juiz punitivo ou mero validador mecânico, mas como um parceiro de aprendizagem. Ele automatiza a avaliação formativa com base nas rubricas nativas do curso, oferece diagnósticos detalhados e viabiliza um ciclo de refação com até 3 tentativas orientadas.

---

## Estrutura do Manual por Papel

Este manual foi desenhado para atender às necessidades específicas de cada perfil da instituição de ensino:

```mermaid
flowchart TD
    subgraph A["Visão Geral"]
        G["Conceitos & Pedagogia<br/>(Ciclo Formativo, LGPD)"]
    end
    subgraph P["Perfis de Acesso"]
        ADM["Administrador Moodle<br/>• Instalação & Configurações<br/>• Conexão core_ai & LLMs<br/>• Governança & Fila de Socorro"]
        DI["Designer Instrucional & Professor<br/>• Criação de Rubricas Claras<br/>• Gabarito Oculto & Insumos<br/>• Fóruns & Questionários"]
        STU["Cursante / Estudante<br/>• Verificação de Rascunho<br/>• Leitura do Diagnóstico<br/>• Refação Orientada"]
    end
    G --> ADM
    G --> DI
    G --> STU
```

### Navegação Rápida
- [**1. Visão Geral e Fundamentos Pedagógicos**](01-visao-geral.html): A filosofia da avaliação formativa, por que a nota isolada bloqueia a evolução do cursante, o funcionamento das 3 tentativas e conformidade LGPD.
- [**2. Guia do Administrador**](02-administrador.html): Instalação do plugin, checagem do subsistema de IA (`core_ai`), recomendação de modelos econômicos (GPT-4o mini, Haiku, Flash), tetos orçamentários e monitoramento da Fila de Socorro.
- [**3. Guia do Designer Instrucional e Professor**](03-designer-instrucional.html): Boas práticas na criação de rubricas de avaliação, calibração do Gabarito Oculto, ativação do tutor em fóruns de dúvidas e apoio em questões dissertativas.
- [**4. Guia do Cursante**](04-cursante.html): Como utilizar o verificador de rascunhos sem impacto na nota, envio de arquivos (PDF e DOCX), compreensão do feedback e aproveitamento do ciclo de refação.

---

## Recursos e Diferenciais Nativos

| Recurso | Como Funciona | Benefício Educacional |
|---|---|---|
| **Rubricas Nativas do Moodle** | A IA seleciona os níveis existentes em `gradingform_rubric`; o Moodle calcula a nota. | Transparência total e sem aprisionamento em banco de dados proprietário. |
| **Ciclo de 3 Tentativas** | Se o aluno não atingir a nota de aprovação, a tarefa reabre com diagnóstico. | O erro é ressignificado como oportunidade de reflexão e aprimoramento. |
| **Verificador de Rascunho** | O cursante pede uma prévia diagnóstica antes de submeter definitivamente. | Reduz ansiedade e permite autoavaliação antes do encerramento do prazo. |
| **Fila de Socorro** | Alunos que atingem o teto ou enviam arquivos ilegíveis são sinalizados ao professor. | Nenhum cursante fica abandonado pelo sistema automatizado. |
| **Privacidade e LGPD** | Nomes, e-mails, CPFs e matrículas são higienizados antes da chamada à IA. | Segurança jurídica e respeito irrestrito aos dados dos estudantes. |
