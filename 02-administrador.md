---
title: 2. Guia do Administrador
layout: default
nav_order: 3
---

# 2. Guia do Administrador

Este guia orienta administradores de sistemas e gestores de TI na instalação, configuração e governança operacional do Avalis no Moodle.

---

## 1. Instalação do Plugin

### Requisitos Mínimos
- **Moodle:** Versões 4.5 LTS, 5.0, 5.1, 5.2 ou 5.3+.
- **PHP:** 8.1, 8.2, 8.3 ou 8.4 com as extensões `mbstring`, `zip` e `zlib` habilitadas.
- **Banco de Dados:** PostgreSQL 14+, MariaDB 10.6+ ou MySQL 8.0+.
- **Subsistema de IA:** Moodle Core AI (`core_ai`) ativado com pelo menos um provedor configurado.

### Procedimento Passo a Passo
1. Obtenha o pacote oficial `local_avalis.zip` e descompacte na pasta `local/avalis` da sua raiz do Moodle:
   ```bash
   cd /caminho/do/moodle/local
   unzip local_avalis.zip
   ```
2. Execute o processo de upgrade via linha de comando ou pela interface web:
   ```bash
   php admin/cli/upgrade.php
   ```
3. Acesse **Administração do Site > Notificações** e confirme a conclusão da instalação das tabelas e permissões.

---

## 2. Diagnóstico em Semáforo e Configuração do `core_ai`

O Avalis utiliza o subsistema oficial de inteligência artificial do Moodle (`core_ai`). Para verificar a prontidão do seu ambiente, acesse o **Assistente de Prontidão**:
**Administração do Site > Plugins > Plugins Locais > Avalis > Assistente de Prontidão** (ou acesse a URL `local/avalis/setup.php`).

```mermaid
flowchart LR
    S{"Semáforo de Prontidão"}
    S -- "Verde (Apto)" --> G["Subsistema core_ai ativo e provedor configurado com sucesso."]
    S -- "Amarelo (Atenção)" --> Y["core_ai ativo, mas provedor não responde ou saldo baixo."]
    S -- "Vermelho (Crítico)" --> R["core_ai desativado ou nenhuma credencial configurada."]

    classDef green fill:#d4edda,stroke:#28a745,color:#155724;
    classDef yellow fill:#fff3cd,stroke:#ffc107,color:#856404;
    classDef red fill:#f8d7da,stroke:#dc3545,color:#721c24;

    class G green;
    class Y yellow;
    class R red;
```

{: .note }
> **Como ativar o `core_ai` no Moodle:**  
> Navegue até **Administração do Site > Recursos Gerais > IA (Inteligência Artificial)**. Ative a funcionalidade geral de IA e registre um provedor (por exemplo, OpenAI ou Azure OpenAI) com sua chave de API institucional.

---

## 3. Matriz de Recomendação de Modelos de LLM

A escolha do modelo de inteligência artificial define o equilíbrio ideal entre custo financeiro e qualidade pedagógica. Recomendamos priorizar modelos leves e otimizados (*frontier-class small models*):

| Modelo | Provedor | Custo Entrada (1M) | Custo Saída (1M) | Custo Médio / Tarefa | Recomendação Pedagógica |
|---|---|---|---|---|---|
| **GPT-4o mini** | OpenAI | \$0,15 USD | \$0,60 USD | ~\$0,0005 USD | **Altamente Recomendado:** Excelente custo-benefício, precisão em rubricas e baixa latência. |
| **Claude 3.5 Haiku** | Anthropic | \$0,80 USD | \$4,00 USD | ~\$0,0028 USD | **Excelente:** Alta capacidade de interpretação de textos complexos e argumentativos. |
| **Gemini 1.5 Flash** | Google | \$0,075 USD | \$0,30 USD | ~\$0,0003 USD | **Mais Econômico:** Janela de contexto gigantesca, ideal para turmas massivas com orçamentos restritos. |
| **GPT-4o / Claude 3.5 Sonnet** | OpenAI / Anthropic | \$2,50 a \$3,00 USD | \$10,00 a \$15,00 USD | ~\$0,0100 USD | **Uso Pontual:** Recomendado apenas para teses ou trabalhos de pós-graduação complexos. |

{: .tip }
> **Estimativa de Custo Mensal:**  
> Para um curso com **1.000 submissões** mensais utilizando o **GPT-4o mini**, o custo financeiro total estimado fica em torno de **\$0,50 a \$0,80 USD** (menos de R\$ 5,00 mensais).

---

## 4. Governança Financeira e Tetos Orçamentários

Para evitar surpresas com faturas de API, o Avalis oferece travas globais de consumo financeiro:
Acesse **Administração do Site > Plugins > Plugins Locais > Avalis > Configurações Globais**:

- **Teto Orçamentário Mensal (`monthly_budget_cap`):** Limite em dólares para o consumo de tokens pela IA.
- **Ação ao Atingir o Limite (`cap_action`):**
  - *Bloquear Novas Avaliações:* As novas submissões são desviadas para a Fila de Socorro sem chamar a API.
  - *Notificar Apenas:* Envia alertas por e-mail aos administradores quando o consumo atinge 80% e 100% da cota.
- **Cache de Insumos do Curso:** Os textos institucionais e critérios das tarefas são cacheados localmente, reduzindo chamadas redundantes.

---

## 5. Operação do Painel de Gestão e Fila de Socorro

O **Painel de Gestão** (`local/avalis/dashboard.php`) é a central de comando da coordenação pedagógica. Ele reúne três instrumentos fundamentais:

```mermaid
graph TD
    D["Painel de Gestão (dashboard.php)"]
    D --> FS["1. Fila de Socorro<br/>Submissões com 3 tentativas, PDFs ilegíveis e erros"]
    D --> TP["2. Termômetro Pedagógico<br/>Taxa de aprovação na 1ª, 2ª e 3ª tentativas"]
    D --> TC["3. Controle de Custos<br/>Consumo de tokens e projeção em tempo real"]
```

### O que entra na Fila de Socorro?
1. **Cursantes que Atingiram o Teto de 3 Tentativas:** O aluno realizou 3 tentativas sem atingir a nota mínima. A submissão é congelada para avaliação e orientação direta do professor.
2. **Documentos Ilegíveis ou PDFs Escaneados:** Arquivos corrompidos ou PDFs formados exclusivamente por imagens escaneadas (sem camada de texto pesquisável). O sistema sinaliza o erro de legibilidade antes de gastar tokens.
3. **Respostas com Inconsistência Crítica:** Submissões onde o retorno da IA apresentou discordância estrutural na rubrica.

### Atuação Docente na Fila de Socorro
No painel, o professor ou administrador visualiza a lista ordenada por gravidade e data. Com um clique em **"Intervir Manualmente"**, a interface de atribuição de notas nativa do Moodle é aberta com as anotações do sistema, permitindo que o tutor edite a rubrica, adicione observações personalizadas e encerre o ciclo.
