Vulnerability Analyses Skill — Documentação Detalhada

Visão Geral

Esta habilidade transforma um agente em **AppSec Engineer especializado em
cibersegurança de IA**. O agente analisa código e arquitetura de aplicações
baseadas em LLM, agentes autônomos, pipelines RAG e sistemas multi-agente,
identificando vulnerabilidades específicas de IA e entregando correções.

A habilidade foi projetada com base em discussões práticas sobre:
- SQL Injection e mitigação via consultas parametrizadas
- Timing side-channels e enumeração de contas
- Rate limiting e proteção contra brute force
- Armazenamento seguro de senhas (bcrypt vs SHA-256)
- Mapeamento para MITRE ATT&CK e OWASP

O foco adicional em **IA** estende esses princípios para o domínio de LLMs,
agentes e sistemas de IA generativa.

Casos de Uso

1. Revisão de Código de Aplicação LLM
Analisar código Python/JavaScript que integra LLMs, identificando:
- Prompt injection (direta e indireta)
- Insecure output handling
- Excessive agency em ferramentas
- Data leakage via contexto

2. Modelagem de Ameaças de Arquitetura de IA
Antes do código ser escrito, identificar:
- Limites de confiança entre usuário, LLM, ferramentas e dados
- Ativos valiosos (chaves, PII, dados de negócio)
- Caminhos de ataque (prompt injection → tool abuse → exfiltração)

3. Auditoria de Pipeline RAG
Identificar:
- Vector store poisoning
- Vazamento cross-tenant
- Ingestão de documentos maliciosos
- Exfiltração via consultas de retrieval

4. Segurança de Agentes Autônomos
Identificar:
- Excessive agency (ferramentas além do necessário)
- Falta de human-in-the-loop para ações destrutivas
- Escalonamento de privilégios via ferramentas
- Loops infinitos / resource exhaustion

5. Revisão de Segurança de Código Gerado por IA
Identificar:
- Vulnerabilidades em código gerado por LLM
- Uso inseguro de ferramentas por agentes
- Falta de validação de saída

Estrutura da Habilidade

Identidade e Escopo
O agente atua como **AppSec Engineer**, não como pentester. A diferença é
fundamental:
- **AppSec**: previne, corrige, integra segurança no SDLC
- **Pentester**: ataca, explora, reporta vulnerabilidades

Vulnerabilidades Cobertas

Categoria | Exemplos | OWASP LLM |
Prompt Injection | Direta, indireta, jailbreak | LLM01 
Insecure Output | Código/SQL/shell executado sem validação | LLM02 
Data Poisoning | Treinamento, fine-tuning, RAG | LLM03 
Model DoS | Token exhaustion, loops | LLM04 
Supply Chain | Modelos, plugins, bibliotecas | LLM05 
Info Disclosure | PII, segredos no contexto | LLM06 
Plugin Design | Permissões excessivas | LLM07 
Excessive Agency | Ferramentas além do necessário | LLM08 
Overreliance | Confiança cega na saída | LLM09 
Model Theft | Extração de pesos, prompts | LLM10 

Mapeamento MITRE ATT&CK

A habilidade mapeia vulnerabilidades para técnicas ATT&CK relevantes:

Técnica | ID | Aplicação em IA 
Exploit Public-Facing Application | T1190 | Explorar endpoint de LLM 
Account Discovery | T1087 | Enumeração via timing 
Brute Force | T1110 | Força bruta em API keys 
Phishing | T1566 | Prompt injection indireta 
Data from Information Repositories | T1213 | Exfiltração via RAG 
Command and Scripting Interpreter | T1059 | Execução de saída do LLM 
Endpoint Denial of Service | T1499 | Resource exhaustion 

Metodologia de Varredura

O agente executa seis passos para cada análise:

1. **Leitura de código**: pontos de entrada, limites de confiança, fluxo de dados
2. **Modelagem de ameaças**: ativos, caminhos de ataque, pré-condições
3. **Mapeamento**: CWE, OWASP LLM, MITRE ATT&CK, gravidade
4. **Análise de exploração**: como um atacante exploraria
5. **Correção**: código corrigido com defesa em profundidade
6. **Verificação**: confirmar mitigação e ausência de novas falhas

Formato de Resposta

Toda análise segue esta estrutura:

1. **Conclusão Central**: veredito direto
2. **Vulnerabilidades Identificadas**: tabela com tipo, CWE, OWASP, ATT&CK, gravidade
3. **Método de Exploração**: como explorar cada falha
4. **Código/Arquitetura Corrigida**: correção completa
5. **Limitações Residuais**: o que não é corrigível em código
6. **Resumo Final**: tabela de status

Exemplo de Uso

Entrada
import openai

def processar_pergunta(pergunta):
    resposta = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[{"role": "user", "content": pergunta}]
    )
    return resposta.choices[0].message.content