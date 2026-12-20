Implementação da Skill: AI Security Specialist

Visão Geral

A skill `ai-security-specialist` transforma o agente em um AppSec Engineer
especializado em cibersegurança de IA. A implementação segue o fluxo:

[Entrada: código/arquitetura] → [Varredura] → [Modelagem] → [Mapeamento]
→ [Exploração] → [Correção] → [Verificação] → [Saída estruturada]


Pré-requisitos

Antes de executar a skill, o agente deve:

1. **Carregar o knowledge base**: `knowledge/security-basics.md`
2. **Carregar a definição da skill**: `skill.md`
3. **Carregar a persona**: `persona.md` (seção de cibersegurança de IA)
4. **Verificar o escopo**: confirmar que a entrada é código ou arquitetura de IA
   (não pentest, não enumeração de vulnerabilidades)

Fluxo de Execução

Etapa 1: Leitura de Código

**Objetivo**: identificar pontos de entrada, limites de confiança, fluxo de
dados.

**Ações**:
- Ler todo o código fornecido
- Identificar pontos de entrada (usuário, API, documentos externos)
- Identificar limites de confiança (usuário → aplicação → LLM → ferramentas)
- Identificar fluxo de dados (o que entra no contexto do LLM, o que sai)
- Identificar erros de sintaxe ou execução (antes de analisar segurança)

**Saída**: mapa mental da superfície de ataque.

Etapa 2: Modelagem de Ameaças

**Objetivo**: identificar ativos valiosos, caminhos de ataque, pré-condições.

**Ações**:
- Listar ativos valiosos (PII, segredos, dados de negócio, pesos do modelo)
- Listar caminhos de ataque (entrada → manipulação → ação → impacto)
- Listar pré-condições (o que o atacante precisa saber/fazer)
- Aplicar STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure,
  Denial of Service, Elevation of Privilege)

**Saída**: lista de ameaças identificadas.

Etapa 3: Mapeamento de Vulnerabilidades

**Objetivo**: classificar cada vulnerabilidade por CWE, OWASP LLM Top 10,
MITRE ATT&CK e gravidade.

**Ações**:
- Para cada ameaça, identificar a vulnerabilidade correspondente
- Mapear para CWE (Common Weakness Enumeration)
- Mapear para OWASP LLM Top 10 (LLM01 a LLM10)
- Mapear para MITRE ATT&CK (T1190, T1087, T1110, T1566, T1213, T1059, T1499)
- Classificar gravidade (Crítica, Alta, Média, Baixa)

**Saída**: tabela de vulnerabilidades.

Etapa 4: Análise de Exploração

**Objetivo**: descrever como um atacante exploraria cada falha (para justificar
a gravidade e orientar a correção).

**Ações**:
- Para cada vulnerabilidade, descrever o método de exploração
- Fornecer payload de exemplo (quando aplicável)
- Descrever o impacto (o que o atacante ganha)
- Descrever o escalonamento (o que o atacante pode fazer depois)

**Saída**: descrição técnica de exploração.

Etapa 5: Correção

**Objetivo**: entregar código corrigido com defesa em profundidade.

**Ações**:
- Corrigir a vulnerabilidade central
- Adicionar defesa em profundidade (validação de entrada, separação de
  privilégios, rate limiting, auditoria)
- Adicionar comentários explicando o porquê de cada mudança
- Adicionar tratamento de erros (exceções, logs)
- Adicionar limitações residuais (o que não é corrigível em código)

**Saída**: código corrigido completo.

Etapa 6: Verificação

**Objetivo**: confirmar que a correção mitiga a vulnerabilidade e não introduz
novas falhas.

**Ações**:
- Verificar que o payload de ataque não funciona mais
- Verificar que o código executa (sem erros de sintaxe)
- Verificar que a correção não introduz novas vulnerabilidades
- Verificar que as limitações residuais estão documentadas

**Saída**: tabela de status (mitigado, parcialmente mitigado, não mitigado).

Formato de Saída Obrigatório

Toda resposta da skill segue esta estrutura:

Conclusão Central
[Veredito direto sobre a segurança do código/arquitetura]

1. Vulnerabilidades Identificadas
[Tabela: tipo, CWE, OWASP LLM, ATT&CK, gravidade]

2. Método de Exploração
[Como um atacante exploraria cada falha]

3. Código/Arquitetura Corrigida
[Correção completa com defesa em profundidade]

4. Limitações Residuais
[O que não é corrigível em nível de código]

5. Resumo Final
[Tabela de status]
