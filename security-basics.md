Security Basics — Fundamentos de Cibersegurança para IA

> Documento de referência para o agente AI Security Specialist.
> Cobre conceitos fundamentais de segurança aplicados a sistemas de IA,
> LLMs, agentes autônomos e pipelines de IA generativa.

---

1. Modelo de Segurança: CIA Triad

Todo controle de segurança em IA existe para proteger um ou mais pilares:

| Pilar | Definição | Aplicação em IA |
|---|---|---|
| **Confidencialidade** | Informação acessível apenas a autorizados | Prompts de sistema, PII no contexto, pesos do modelo, chaves de API |
| **Integridade** | Informação não alterada sem autorização | Vector store, datasets de treinamento, saída do LLM, logs de auditoria |
| **Disponibilidade** | Informação acessível quando necessário | Endpoint de LLM, rate limiting, proteção contra token exhaustion |

**Princípio prático**: toda vulnerabilidade de IA compromete pelo menos um pilar. Prompt injection compromete integridade (comportamento do LLM); data leakage compromete confidencialidade; model DoS compromete disponibilidade.

---

2. Superfície de Ataque em Sistemas de IA

2.1 Componentes de um Sistema de IA
