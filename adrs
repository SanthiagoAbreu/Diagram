# ADR-001 — Estratégia de Persistência de Dados

| Campo        | Detalhe                          |
|--------------|----------------------------------|
| **Status**   | Aceito                           |
| **Data**     | 2026-03-20                       |
| **Autores**  | Time de Arquitetura — FinTech Wallet |
| **Revisores**| Tech Lead, Segurança, Compliance |

---

## Título

Estratégia de Persistência de Dados: Modelo Híbrido Relacional + Documental

---

## Contexto

A FinTech Wallet precisa armazenar e processar três categorias distintas de dados com requisitos radicalmente diferentes:

1. **Transações financeiras** (pagamentos, transferências, concessões de crédito) — exigem garantias ACID completas, consistência forte e rastreabilidade imutável para conformidade com BACEN e PCI DSS.
2. **Perfis de usuário e análise de crédito** — estrutura semi-estruturada que evolui com frequência conforme novos campos regulatórios são exigidos, tornando schemas rígidos um obstáculo.
3. **Logs de auditoria** — volume extremamente alto, crescimento append-only, necessidade de retenção por no mínimo 5 anos e consulta por filtros variados para auditorias regulatórias.

Uma solução única de persistência não atende simultaneamente todos esses requisitos. Bancos relacionais puros sofrem com a rigidez do schema para perfis evolutivos e com custo de escala para logs de auditoria. Bancos documentais puros não oferecem as garantias transacionais exigidas por regulação financeira.

---

## Decisão

Adotar uma **estratégia de persistência híbrida**, com três camadas especializadas:

| Camada | Tecnologia | Responsabilidade |
|--------|-----------|-----------------|
| **Transacional** | PostgreSQL 15+ | Transações financeiras, saldos, contratos de crédito — com suporte ACID nativo e Row-Level Security para isolamento por cliente |
| **Documental** | MongoDB | Perfis de usuário, histórico de análise de crédito, resultados de KYC — schema flexível com versionamento de documentos |
| **Auditoria** | Amazon S3 + Athena (ou MinIO self-hosted) | Logs imutáveis de todas as operações, particionados por data, consultáveis via SQL sem custo de escala proporcional ao volume |

A comunicação entre as camadas é orquestrada pela camada de aplicação, com **eventos de domínio** (via Kafka) garantindo consistência eventual entre os stores onde transações cross-store são necessárias.

---

## Justificativa

### Por que não uma solução única?

| Alternativa avaliada | Motivo da rejeição |
|---------------------|-------------------|
| Apenas PostgreSQL | Schema rígido onera evolução de perfis de crédito; custo de armazenamento e I/O elevado para logs de auditoria em larga escala |
| Apenas MongoDB | Ausência de transações ACID distribuídas confiáveis para operações financeiras críticas; risco regulatório inaceitável |
| NewSQL (CockroachDB / Spanner) | Custo operacional elevado; complexidade de licenciamento; maturidade de adoção ainda limitada no ecossistema financeiro brasileiro |
| Apenas S3/Data Lake | Latência incompatível com consultas transacionais em tempo real |

### Trade-offs aceitos

| Trade-off | Impacto | Mitigação |
|-----------|---------|-----------|
| Complexidade operacional maior (3 stores) | Time de infra precisa dominar 3 tecnologias | Uso de managed services (RDS, Atlas, S3) reduz overhead |
| Consistência eventual entre stores | Janela de inconsistência em operações cross-store | Saga Pattern + eventos compensatórios via Kafka |
| Custo inicial mais alto | Três licenças/serviços gerenciados | Custo menor que retrabalho regulatório por escolha errada |

### Impacto nos RNFs

- **Segurança**: PostgreSQL com Row-Level Security e criptografia at-rest (AES-256) atende PCI DSS. S3 com Object Lock garante imutabilidade dos logs de auditoria.
- **Confiabilidade (ACID)**: PostgreSQL garante atomicidade e durabilidade nas transações financeiras — requisito inegociável do BACEN.
- **Desempenho**: MongoDB oferece leituras rápidas para perfis semi-estruturados sem joins complexos; Athena permite consultas analíticas nos logs sem impactar o banco transacional.
- **Auditabilidade**: Logs em S3 com particionamento por `ano/mês/dia` permitem consultas eficientes por período — padrão exigido em auditorias do BACEN.
- **Escalabilidade**: Cada camada escala independentemente conforme o vetor de crescimento predominante (volume transacional, base de usuários ou volume de logs).

---

## Consequências

### Positivas
- Cada store é otimizado para seu padrão de acesso específico
- Conformidade regulatória garantida na camada transacional sem comprometer flexibilidade nas demais
- Logs de auditoria com custo de armazenamento previsível e linear

### Negativas / Riscos
- Necessidade de implementar Saga Pattern para operações que atravessam múltiplos stores
- Maior surface de monitoramento (3 tecnologias, 3 conjuntos de métricas)
- Equipe precisa de capacitação nas três tecnologias

---

## Referências

- Pressman, R. S. — *Engenharia de Software*, Cap. 1: A natureza evolutiva do software e a importância de decisões arquiteturais sustentáveis
- BACEN — Resolução nº 4.658/2018 (Política de Segurança Cibernética para IFs)
- PCI DSS v4.0 — Requisito 3 (proteção de dados do portador do cartão)
- Richardson, C. — *Microservices Patterns*, Cap. 4: Saga Pattern
