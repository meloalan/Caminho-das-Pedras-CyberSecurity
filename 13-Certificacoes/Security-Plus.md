# CompTIA Security+

[← Certificações](README.md) · [Página principal](../README.md)

## Objetivo

Consolidar fundamentos de segurança independentes de fabricante.

## Conteúdos cobrados

Referência de estudo SY0-701: conceitos gerais; ameaças, vulnerabilidades e mitigações; arquitetura; operações; gerenciamento e supervisão do programa de segurança. Confirme a versão disponível antes de agendar.

Resumo orientativo; a especificação oficial determina o escopo. Este repositório não substitui o programa completo nem comprova certificação obtida.

## Conhecimentos importantes

Relacionar redes, IAM, criptografia, risco, hardening, resposta e governança a cenários práticos.

## Labs relacionados

- [Lab 01: Falhas de autenticação (4625)](../12-Labs-Praticos/01-EventID-4625/README.md)
- [Lab 02: Criação de usuário (4720)](../12-Labs-Praticos/02-EventID-4720/README.md)
- [Lab 04: Falhas seguidas de login com sucesso](../12-Labs-Praticos/04-BruteForce-Login-Sucesso/README.md)

## Checklist de estudos

- [ ] Conferir objetivos oficiais, versão e data da prova.
- [ ] Revisar redes, criptografia e IAM.
- [ ] Explicar risco, controle e impacto de negócio.
- [ ] Executar triagem e exercício de resposta.
- [ ] Executar os labs e explicar os resultados sem consultar as notas.
- [ ] Registrar lacunas e revisar os tópicos ainda não cobertos no repositório.
- [ ] Usar avaliações oficiais disponíveis, sem dumps de questões.

## Fonte oficial

[Objetivos e guia de estudo](https://comptiacdn.azureedge.net/webcontent/docs/default-source/exam-objectives/comptia-security-sy0-701-exam-objectives-%286-0%29.pdf). Referência consultada em 23/09/2026. Não fixamos percentuais, preços, prazo de aposentadoria ou requisitos de inscrição; confirme essas informações na fonte antes de agendar.

## Aprofundamento por tema

### Conceitos gerais
Relacione CIA, AAA, controles preventivos/detectivos/corretivos, Zero Trust, criptografia e gestão de mudanças. Entenda por que hash verifica integridade, assinatura digital associa integridade e autenticidade e criptografia visa confidencialidade.

### Ameaças e vulnerabilidades
Distinga ameaça, vulnerabilidade, exposição e risco. Aprenda a reconhecer phishing, falhas de configuração, riscos de cadeia de suprimentos e vulnerabilidades de software. Escolha mitigação conforme causa, impacto e contexto, sem confiar exclusivamente em ferramenta.

### Arquitetura e operações
Revise segmentação, redes, IAM, hardening, backup, resiliência, SIEM, EDR e proteção de dados. Pratique priorização de vulnerabilidades considerando exposição e criticidade; CVSS isolado não determina o risco empresarial.

### Governança e supervisão
Estude políticas, avaliação de riscos, terceiros, evidências de controle e conscientização. RTO é objetivo de tempo de recuperação; RPO define a perda de dados tolerada em termos de tempo.

## Plano de 6 semanas

| Semana | Foco | Entrega |
| --- | --- | --- |
| 1 | Redes e conceitos | Diagrama de comunicação segura |
| 2 | Ameaças e controles | Matriz ameaça-controle |
| 3 | IAM e criptografia | Modelo de acesso e proteção de dados |
| 4 | Arquitetura e operações | Baseline e triagem de eventos |
| 5 | Risco e governança | Registro de riscos e plano de resposta |
| 6 | Revisão e simulados inéditos | Diário de erros e diagnóstico final |

Use o [catálogo oficial Security+](https://www.comptia.org/en-us/certifications/security/) para confirmar a versão ativa. A referência SY0-701 do material original é histórica caso uma edição posterior já esteja disponível.

**Próximos passos:** [CySA+](CySA-Plus.md), [PenTest+](PenTest-Plus.md), [SecurityX](SecurityX.md), [SSCP](ISC2-SSCP.md).

## Cenário integrado: risco e defesa em profundidade

Uma empresa fictícia mantém aplicação interna, banco e contas administrativas. A configuração que concede privilégios excessivos é vulnerabilidade; o uso indevido de credenciais representa uma ameaça; o impacto pode incluir exposição, alteração ou indisponibilidade. MFA reduz parte do risco de credenciais, RBAC limita autorização, segmentação restringe caminhos, logs apoiam detecção e backup testado ajuda recuperação.

### Criptografia e confiança

Criptografia simétrica utiliza chave compartilhada para operações de proteção e recuperação; assimétrica utiliza par de chaves. Hash produz resumo para verificar integridade com referência confiável. Assinatura digital permite verificar origem e integridade, conforme implementação. Certificados vinculam identidade a chave pública dentro de modelo de confiança.

| Necessidade | Controle |
| --- | --- |
| Proteger confidencialidade em trânsito | TLS corretamente configurado |
| Verificar se arquivo foi alterado | Hash comparado à referência |
| Verificar origem e integridade de mensagem | Assinatura digital |
| Limitar acesso a função administrativa | RBAC e menor privilégio |

### Vulnerabilidades e resposta

CVSS representa severidade técnica, não risco completo. Combine exposição, criticidade, exploração conhecida e controles compensatórios. Um IDS detecta condições suspeitas; IPS pode bloquear. EDR oferece visibilidade e proteção de endpoints; SIEM correlaciona telemetria. Em incidentes, registre evidências e escopo antes de conter.

### Questões autorais comentadas

1. IDS bloqueia automaticamente? **Não.** Sua função típica é detectar; IPS pode interferir.
2. Assinatura digital mantém conteúdo secreto? **Não.** Verifica origem e integridade.
3. Qual objetivo limita perda temporal de dados? **RPO.**
4. CVSS mais alto significa necessariamente maior prioridade? **Não.** O contexto de risco pode alterar prioridade.
