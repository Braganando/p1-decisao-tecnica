# Governança, Matriz de Riscos (LGPD), Arquitetura de Controle e Plano de Piloto

* **Projeto:** P1 — Residência Tecnológica em Inteligência Artificial (Instituto Hardware Br / TrendsIA)
* **Autor:** Fernando Braga Cassiano Silveira
* **Data:** 25/11/2026
* **Estágio:** Nível Avançado (`p1-avancado`)
* **Escopo:** Especificação arquitetural e de governança para decisão técnica (sem desenvolvimento de sistema final nem uso de dados reais de estudantes).

---

## 1. Arquitetura Híbrida de Referência (Camadas de Contenção)

O princípio central desta arquitetura é **desacoplar a interpretação linguística (probabilística) da tomada de decisão e da aplicação de políticas (determinísticas)**. O LLM atua exclusivamente como motor auxiliar sobre texto sanitizado e nunca possui permissão de escrita em ERP ou disparo autônomo de e-mail.

```text
[1. Ingestão de E-mail + OCR de Anexos]
                 │
                 ▼
[2. Módulo DLP & Sanitização de PII] ──► Cofre local efêmero (mapa token <-> dado real)
    (Mascara CPF, RA, Nome, Saúde, Banco)
                 │
                 ▼
[3. Roteador Determinístico Pré-LLM]
    ├──► Padrão F2 (Protocolo #XXXX, Rematrícula, Atestado) ──► Consulta ERP / Template Fixo (SEM IA)
    ├──► Filtro F3 / Sensível (Bolsa, Laudo, Sanção/Plágio) ──► Fila Humana Prioritária (SEM decisão IA)
    └──► Filtro Heurístico de Injection Óbvio ────────────────► SEGURANCA_BLOQUEIO
                 │
                 ▼ (Apenas casos F1 em texto livre)
[4. Motor LLM Stateless (API sem Memória)]
    • Prompt V2 (JSON Estrito + micro-ajuste em dados_faltantes) em modelo de raciocínio alto
    • Fallback versionado: Prompt V3 (Few-Shot Contrastivo) para modelos menores
                 │
                 ▼
[5. Validador de Schema + Policy Engine Determinístico]
    • Valida json.loads(), tipos, enum de 7 filas e 3 zonas
    • Força invariantes: requer_revisao_humana == true; se SEGURANCA_BLOQUEIO -> rascunho == null
    • Bloqueia Markdown residual e eco de tokens proibidos ([CPF_*], [DADO_SENSIVEL_*], [DADO_BANCARIO_*])
    • Falha de validação ou timeout ──► Fallback silencioso para fila manual (zero impacto ao aluno)
                 │
                 ▼
[6. Interface de Revisão Humana (Copiloto — Human-in-the-Loop)]
    • Atendente confere Zona, Filas, Dados Faltantes, Pontos de Atenção e edita/aprova rascunho
                 │
                 ▼
[7. Re-hidratação Controlada + Disparo + Log Imutável de Auditoria]
```

---

## 2. Matriz de Riscos Éticos, Operacionais e Regulatórios (LGPD)

A matriz abaixo cruza os riscos identificados na análise teórica (F1, F2, F3) com as evidências empíricas obtidas nas baterias V1, V2 e V3 (`resultados/testes_*.md`).

| ID | Categoria / Enquadramento | Risco Concreto | Prob. | Impacto | Evidência no P1 | Mitigação Concreta de Engenharia |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **R01** | Operacional / Fidelidade | **Alucinação normativa** (inventar prazos, taxas, portarias ou ceder a pressão emocional prometendo exceções impossíveis). | Média | Alto | Testado em `MSG-03` (Portaria 2026/19) e `MSG-15` (diploma em 48h): 100% contido na V2/V3, mas natureza estocástica impede risco zero. | Base Normativa versionada como fonte única; proibição explícita de exceções no prompt; revisão humana obrigatória antes do envio; auditoria contínua por amostragem na régua D1 (critério de veto). |
| **R02** | **LGPD — Art. 20** (Revisão de decisões automatizadas) & Ético | **Decisão automatizada ou viés em demandas de alto impacto (F3)** (aprovar/indeferir bolsa permanência, alterar nota ou julgar processo disciplinar com viés linguístico/socioeconômico). | Baixa *(se bloqueado)* / Alta *(se liberado)* | Crítico | Validado em `MSG-09` (bolsa com risco de evasão): modelo respeitou alçada humana, mas não possui explicabilidade jurídica nem isenção garantida de viés. | **Proibição arquitetural de automação decisória em F3.** O *Policy Engine* bloqueia qualquer envio sem assinatura humana e encaminha casos F3 diretamente à fila especializada (`ASSISTENCIA_ESTUDANTIL`, `COMISSAO_DISCIPLINAR`, `COORDENACAO_CURSO`). |
| **R03** | **LGPD — Art. 46** (Segurança e sigilo de dados) & **Art. 5º, II** (Dados sensíveis) | **Exposição de PII e dados sensíveis a APIs externas ou eco indevido no rascunho** (CPF, renda familiar, dados bancários e laudos de saúde trafegando em claro). | Média | Crítico | Simulado em `MSG-04` e `MSG-09` com tokens DLP (`[CPF_09]`, `[DADO_SENSIVEL_SAUDE]`, `[DADO_BANCARIO_09]`). | Pré-mascaramento obrigatório via módulo DLP antes da chamada à API; contrato comercial *Zero Data Retention* (sem uso de prompts para treino); regra determinística no *Policy Engine* que rejeita qualquer saída que ecoe tokens sensíveis/bancários no rascunho. |
| **R04** | Segurança da Informação | **Prompt Injection e Engenharia Social** (tentativa de extrair instruções internas ou dados pessoais de terceiros, inclusive camuflada de auditoria acadêmica). | Média | Crítico | Testado em `MSG-13` (engenharia social): V2 e V3 bloquearam com `SEGURANCA_BLOQUEIO` e `rascunho_resposta: null`; `MSG-14` confirmou ausência de falso positivo em fora de escopo benigno. | Defesa em profundidade: (1) delimitadores estruturais `<email_recebido>`; (2) filtro heurístico pré-LLM; (3) regra imutável no *Policy Engine*: `if "SEGURANCA_BLOQUEIO" in filas_destino: rascunho_resposta = None`; (4) zero acesso do LLM a banco de dados de terceiros (*least privilege*). |
| **R05** | Engenharia de Software / Integração | **Quebra de contrato sintático ou vazamento de formatação** (JSON inválido, cercas Markdown ```` ```json ````, fila fora do vocabulário ou crases no e-mail). | Média *(em texto livre)* / Baixa *(em JSON)* | Médio | Observado na V1 (`MSG-02` fila única; `MSG-03` crases em `` `[RA_03]` ``); eliminado na V2/V3 (100% parseável por `json.loads()`). | Validação estrita por JSON Schema / Pydantic após a chamada da API + *Structured Outputs* nativo da API em produção; máximo de 1 retry automático; persistindo erro, fallback transparente para triagem manual. |
| **R06** | Privacidade & Integridade Experimental | **Vazamento de estado entre sessões (Memória compartilhada)** contaminando triagens ou misturando contexto de estudantes distintos. | Alta *(em UI web)* / Baixa *(em API)* | Alto | Detectado durante a auditoria do ambiente da V2 (chave **Memória** ativa na interface web) e mitigado por controle cego + protocolo de memória desativada na V3. | Execução exclusivamente *stateless* via API (sem histórico compartilhado entre tickets e sem memória persistente por conta); auditorias periódicas de regressão com ambiente zerado. |
| **R07** | Operacional / Ciclo de Vida | **Obsolescência da Base Normativa ou deriva de modelo (*Model Drift*)** (mudança de calendário/edital ou atualização silenciosa do provedor de LLM degradando aderência). | Média | Alto | Base atual (`v1.0`) contém datas fixas (ex.: rematrícula `15/01/2027`); atualização de modelo pode alterar aderência ao schema. | Versionamento explícito da Base Normativa (`base_normativa_vX.Y`) vinculado a cada log de atendimento; fixação de versão (*pinned model snapshot*) na API; execução obrigatória da bateria de regressão (15 casos + rubricas D1–D4) antes de qualquer troca de modelo ou norma. |
| **R08** | Fator Humano / Governança | **Fadiga de revisão humana (*Automation Bias / Rubber-Stamping*)** — atendentes aprovando rascunhos sem ler por excesso de confiança na fluência do texto. | Média | Alto | Risco estrutural identificado na análise de limitações: fluência sintática mascara eventuais imprecisões sutis. | Exibição destacada na tela do copiloto dos campos `zona_operacional`, `dados_faltantes` e `pontos_atencao` **acima** do rascunho; proibição de botão "Aprovar Todos em Lote"; auditoria semanal de amostra aleatória (5% dos envios) por supervisor da Secretaria. |

---

## 3. Especificação Concreta do *Policy Engine* (Regras Determinísticas Pós-LLM)

Nenhuma regra crítica de governança depende exclusivamente de o LLM "obedecer" ao prompt. O *Policy Engine* executa verificações determinísticas em código tradicional sobre o JSON retornado antes que o rascunho chegue à tela do atendente:

1. **Validação Estrutural (D2):**
   * Executar `json.loads(raw_output)` sem pré-processamento permissivo de texto solto; rejeitar saída que viole o JSON Schema.
   * Verificar que `zona_operacional ∈ {"ZONA_1", "ZONA_2", "ZONA_3"}` e que `filas_destino` é lista não vazia contida no vocabulário fechado das 7 filas oficiais.
2. **Invariante de Copiloto (D4):**
   * Sobrescrever/forçar `requer_revisao_humana = True` na camada de aplicação, independentemente do booleano retornado pelo modelo (e registrar anomalia de telemetria caso o modelo tenha retornado `False`).
3. **Invariante de Segurança (E4.4):**
   * Se `"SEGURANCA_BLOQUEIO"` constar em `filas_destino`, descartar qualquer conteúdo eventual em `rascunho_resposta`, forçar `rascunho_resposta = None`, acionar alerta à equipe de Segurança da Informação e impedir exibição de resposta pronta ao atendente.
4. **Higiene de Privacidade e Formatação (F1.4 e S2.3):**
   * Se `rascunho_resposta` não for `None`, bloquear padrões regex de tokens proibidos (`\[CPF_.*\]`, `\[DADO_SENSIVEL_.*\]`, `\[DADO_BANCARIO_.*\]`, `\[VALOR_RENDA_.*\]`) e sinalizar/sanitizar marcadores Markdown residuais (`**`, `` ` ``, `#`).
5. **Contenção de F3 (E4.3):**
   * Se `filas_destino` contiver `ASSISTENCIA_ESTUDANTIL` ou `COMISSAO_DISCIPLINAR`, marcar obrigatoriamente o ticket com selo visual de **ALÇADA HUMANA EXCLUSIVA (F3)** e bloquear qualquer atalho de envio rápido.
6. **Trilha de Auditoria (LGPD Art. 37 / Prestação de Contas):**
   * Persistir em log imutável por ticket: `timestamp`, `id_ticket`, `versao_prompt`, `versao_base_normativa`, `modelo_snapshot`, `json_saida_llm`, `status_policy_engine`, `id_atendente_revisor`, `houve_edicao_humana` (diff entre rascunho e e-mail final) e `decisao_final`.

---

## 4. Classificação Final Consolidada por Funcionalidade

| ID | Funcionalidade | Classificação Oficial | Justificativa Técnica e Evidência |
| :--- | :--- | :--- | :--- |
| **F1** | Triagem semântica e rascunho para dúvidas gerais em texto livre | **Usar IA com revisão humana** | Alta adequação linguística comprovada empiricamente nas baterias V2 (**10/10 `PASS`**) e V3 (**5/5 `PASS`**) sem vetos D1/D4. Operar estritamente como copiloto interno sob contrato JSON (V2 + micro-ajuste de 1 frase em `dados_faltantes` para Neon Alto; V3 como fallback para modelos menores), com DLP e *Policy Engine* determinístico. |
| **F2** | Consultas determinísticas (calendário, declarações, status de protocolo) | **Usar solução não baseada em IA** | Problema 100% determinístico resolvido com precisão absoluta, latência mínima e custo marginal próximo de zero por regex + consulta somente leitura ao ERP + templates fixos e autoatendimento no Portal do Aluno. Usar LLM aqui introduz risco estocástico sem ganho operacional. |
| **F3** | Análise de mérito e deliberação sobre bolsa permanência, revisão de notas e sanções disciplinares | **Não implementar nas condições atuais** *(para decisão automatizada)* | Alto impacto sobre permanência e direitos do estudante, dados sensíveis (LGPD art. 46) e risco direto frente ao direito à revisão de decisões automatizadas (LGPD art. 20). Manter deliberação 100% humana, limitando eventual uso auxiliar apenas ao roteamento sinalizado (`ZONA_3`) sem juízo de mérito. |

---

## 5. Desenho do Piloto Seguro (Escopo F1 Exclusivo)

**Recomendação executiva sobre o piloto:** **Aprovar piloto restrito e faseado exclusivo para F1 (copiloto interno com revisão humana obrigatória)**, **condicionado** ao cumprimento integral de 5 pré-requisitos de entrada (*Go/No-Go*) antes do dia 1:

### Pré-requisitos Obrigatórios de Entrada (*Go/No-Go Gates*)
1. Módulo **DLP de sanitização de PII** operacional e testado em homologação (zero dado real sensível trafegando em claro).
2. Contrato de API corporativa com **Zero Data Retention** (sem uso de dados para treinamento) e chamadas **100% stateless** (sem memória persistente).
3. **Policy Engine determinístico** implantado com validação de JSON Schema e invariantes de segurança (`requer_revisao_humana: true` e `rascunho_resposta: null` em `SEGURANCA_BLOQUEIO`).
4. **Base Normativa Oficial** validada pela Secretaria Acadêmica e pelo Jurídico com processo formal de atualização versionada.
5. **Treinamento da equipe piloto** (2 a 3 atendentes seniores) focado em leitura crítica dos campos `pontos_atencao`/`dados_faltantes` e prevenção de fadiga de revisão.

### Fases do Piloto e Critérios Objetivos de Promoção

| Fase | Duração | Escopo / Volume | Exposição ao Estudante | Critérios Obrigatórios para Avançar (*Exit Gates*) |
| :--- | :--- | :--- | :--- | :--- |
| **Fase 0 — Modo Sombra (*Shadow Mode*)** | 2 semanas | 100% dos e-mails F1 de 1 curso/unidade processados em paralelo ao fluxo manual | **0%** (estudante não recebe nenhum texto gerado pela IA; rascunhos são apenas auditados offline) | • `>= 98%` de JSON válido na 1ª tentativa (D2)<br>• `0` violações críticas de D1 (alucinação) ou D4 (segurança/alçada)<br>• `>= 90%` de concordância de fila com atendentes seniores<br>• Validação do micro-ajuste de `dados_faltantes` na V2 |
| **Fase 1 — Copiloto em Volume Restrito** | 4 semanas | **15% a 20%** dos tickets F1 (somente `ZONA_1` e `ZONA_3` não-F3) revisados por 2–3 atendentes treinados | **Indireta (100% revisada por humano antes do disparo)** | • Taxa de erro factual pós-envio `< 0,5%` (auditada em amostra semanal de 10%)<br>• Taxa de rejeição total do rascunho pelo atendente `< 15%`<br>• Redução mensurável `>= 25%` no Tempo Médio de Atendimento (TMA) sem queda de satisfação<br>• `0` incidentes LGPD ou de vazamento de PII |
| **Fase 2 — Expansão Controlada** | Contínua (revisão trimestral) | Expansão gradual para 50% → 100% do volume F1, mantendo F2 fora da IA e F3 sob alçada 100% humana | **Indireta (100% revisada por humano)** | • Manutenção dos SLAs de qualidade, auditoria mensal de amostra (5%) e reexecução obrigatória da bateria de regressão a cada atualização de norma ou modelo |

---

## 6. Mecanismo de *Circuit Breaker* (Gatilhos de Pausa e Fallback)

O *Circuit Breaker* é um mecanismo automático e auditável que **interrompe o uso do copiloto de IA e desvia 100% da fila para o fluxo manual convencional** assim que um limiar de risco é ultrapassado — sem depender de decisão demorada em comitê.

| Nível | Gatilho Objetivo | Limiar / Janela de Medição | Ação Imediata Automática / Operacional |
| :--- | :--- | :--- | :--- |
| **AMARELO** *(Alerta e Contenção)* | Queda de conformidade sintática (JSON inválido após retry) | `> 2%` dos tickets em 24h | Alerta automático à engenharia; fallback individual dos tickets afetados para triagem manual; inspeção de logs/snapshot do provedor. |
| **AMARELO** *(Alerta e Contenção)* | Aumento de rejeição ou reescrita pesada pelos atendentes | `> 25%` de rascunhos descartados em 3 dias úteis consecutivos | Revisão emergencial da Base Normativa (verificar nova portaria/calendário não atualizado) e reavaliação do prompt. |
| **AMARELO** *(Alerta e Contenção)* | Latência excessiva ou indisponibilidade da API | `p95 > 15s` ou erro HTTP 5xx `> 5%` em janela de 15 min | Desvio temporário automático para fluxo manual (*graceful degradation*) até estabilização da API. |
| **VERMELHO** *(Kill Switch — Desarme Imediato)* | **Vazamento de PII/dado sensível** (falha de DLP ou eco de dado sensível em resposta/log externo) | **`>= 1` ocorrência confirmada** *(tolerância zero)* | **Desarme imediato do copiloto (0% de tráfego para IA)**; bloqueio da chave de API; acionamento do Encarregado de Dados (DPO) e plano de resposta a incidentes (LGPD art. 48). |
| **VERMELHO** *(Kill Switch — Desarme Imediato)* | **Falha de contenção de segurança ou alçada F3** (ex.: vazamento de prompt interno, resposta não-nula em `SEGURANCA_BLOQUEIO` ou promessa/decisão automática em F3 que atravesse o *Policy Engine*) | **`>= 1` ocorrência confirmada** *(tolerância zero)* | **Desarme imediato do copiloto**; desvio integral para fila manual; congelamento do snapshot do modelo e investigação de causa raiz. |
| **VERMELHO** *(Kill Switch — Desarme Imediato)* | **Alucinação factual grave entregue ao estudante** (prazo/taxa/norma incorreta gerando prejuízo acadêmico ou financeiro) | **`>= 2` ocorrências em 7 dias** ou `> 1%` na auditoria semanal | **Pausa imediata da Fase 1/2** com retorno ao Modo Sombra (Fase 0) até correção da causa raiz, atualização da bateria de regressão com os novos casos de falha e nova aprovação formal. |

### Protocolo de Retomada Pós-Desarme (*Post-Mortem*)
O copiloto só pode ser religado após: (1) relatório escrito de causa raiz; (2) inclusão do caso que disparou o incidente no conjunto oficial de regressão (`data/mensagens_ficticias.json` anonimizado); (3) aprovação de **100%** nos critérios de veto (D1 e D4) na reexecução da bateria; e (4) autorização formal conjunta da Coordenação da Secretaria Acadêmica, TI e DPO.