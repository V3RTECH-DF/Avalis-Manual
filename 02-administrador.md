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

O Avalis utiliza o subsistema oficial de inteligência artificial do Moodle (`core_ai`). Para verificar a prontidão do seu ambiente, acesse o **Assistente de Conexão**:
**Administração do Site > Plugins > Plugins Locais > Avalis > Assistente de Conexão** (ou acesse a URL `/local/avalis/setup.php`).

![Assistente do Subsistema de IA](assets/img/02-assistente-ia.png)

```mermaid
flowchart LR
    S{"Semáforo de Prontidão"}
    S -- "Verde (Apto)" --> G["Subsistema core_ai ativo e provedor configurado com sucesso."]
    S -- "Amarelo (Atenção)" --> Y["core_ai ativo, mas provedor não responde ou sem saldo."]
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
> Navegue até **Administração do Site > Geral > Categoria IA > Provedores de IA**. Ative o provedor desejado (por exemplo, OpenAI API provider ou Google Gemini) com sua chave de API institucional.

---

## 3. Matriz de Recomendação de Modelos de LLM

A escolha do modelo de inteligência artificial define o equilíbrio ideal entre custo financeiro e qualidade pedagógica. Recomendamos priorizar modelos leves e otimizados (*frontier-class small models*):

| Modelo | Provedor | Custo Entrada (1M) | Custo Saída (1M) | Custo Médio / Tarefa | Recomendação Pedagógica |
|---|---|---|---|---|---|
| **Gemini 3.6 Flash** | Google | \$0,075 USD | \$0,30 USD | ~\$0,0003 USD | **Mais Recomendado:** Ultrarrápido, menor custo do mercado e excelente adesão a esquemas JSON. |
| **GPT-4o mini** | OpenAI | \$0,15 USD | \$0,60 USD | ~\$0,0005 USD | **Excelente Alternativa:** Excelente estabilidade em rubricas oficiais e baixa latência. |
| **Claude 3.5 Haiku** | Anthropic | \$0,80 USD | \$4,00 USD | ~\$0,0028 USD | **Devolutivas Ricas:** Alta capacidade de raciocínio pedagógico para redações complexas. |
| **Llama 3.3 70B** | Meta / Local | Próprio | Próprio | Variável | **Soberano / On-Premise:** Para instituições com restrições severas de dados na nuvem. |

{: .tip }
> **Estimativa de Custo Mensal:**  
> Para um curso com **1.000 submissões** mensais utilizando o **Gemini 3.6 Flash** ou **GPT-4o mini**, o custo financeiro total estimado fica em torno de **\$0,30 a \$0,80 USD** (menos de R\$ 5,00 mensais).

---

## 4. Configurações Globais e Governança do Prompt Institucional

Acesse **Administração do Site > Plugins > Plugins Locais > Avalis > Configurações Gerais** (`/admin/settings.php?section=local_avalis_settings`):

![Configurações Gerais do Avalis](assets/img/01-configuracoes-gerais.png)

### Parâmetros Administrativos
1. **Ativar Avalis Globalmente (`enabled`):** Habilita o plugin para ser usado pelos professores e designers instrucionais em todo o site.
2. **Teto Padrão de Tentativas (`maxattempts_default`):** Valor sugerido por padrão na criação de novas tarefas (padrão: 3).
3. **Custo por 1M de Tokens (`token_cost_per_million`):** Valor monetário de referência utilizado no cálculo de telemetria do Painel de Gestão (aceita decimais com ponto ou vírgula, ex: `1.50` ou `1,50`).
4. **Consentimento LGPD (`require_consent`):** Define se o cursante visualiza apenas um banner informativo discreto ou se deve confirmar termo formal de aceite antes do envio (com opção de recusa para correção exclusivamente humana).
5. **Prompt Pedagógico Padrão do Sistema (`system_prompt_default`):** Diretrizes pedagógicas e tom que orientam a IA em todas as avaliações da instituição. Acompanha texto formativo padrão pronto e conta com botão nativo para restaurar os padrões da instalação a qualquer momento.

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
