# ISC2 CC: Princípios de segurança

[← Guia ISC2 CC](../ISC2-CC.md) · [Catálogo](../README.md)

Peso médio do domínio na atualização de setembro de 2026: **24%**. Esta página é uma explicação autoral de estudo e não substitui o programa oficial.

## Conceitos essenciais

Confidencialidade impede divulgação indevida; integridade protege contra alterações não autorizadas; disponibilidade mantém recursos acessíveis quando necessários. Autenticidade e não repúdio apoiam confiança e atribuição. AAA separa autenticação, autorização e registro das ações.

## Aplicação em segurança

Risco é função do contexto: ameaça pode explorar uma vulnerabilidade e causar impacto. Controles técnicos, físicos e administrativos podem prevenir, detectar ou corrigir. Avalie risco residual e quem tem autoridade para aceitá-lo.

## Contexto profissional e IA

A ética profissional exige agir dentro da autorização, proteger a sociedade e agir com diligência. Sistemas de IA exigem proteger dados de treinamento, integridade de modelos e privacidade, além de controles sobre uso e monitoramento.

## Exercício prático

Um arquivo confidencial ficou acessível a todos por erro de permissão. Identifique impacto à confidencialidade, controle preventivo de menor privilégio, controle detectivo de auditoria e risco residual.

Registre as decisões e as evidências em documento de laboratório. Não utilize dados reais de clientes ou ambientes sem autorização.

## Questão autoral comentada

**Qual propriedade é afetada se um registro é alterado sem autorização?**

Integridade. Confidencialidade e disponibilidade podem também ser afetadas conforme o cenário, mas a alteração indevida é o problema primário.

## Checklist

- [ ] Consigo explicar os conceitos sem decorar frases.
- [ ] Consigo resolver o cenário e justificar cada decisão.
- [ ] Comparei este resumo com os objetivos oficiais do domínio.
- [ ] Revisei os erros e identifiquei temas para praticar.

## Fontes e continuidade

- [ISC2 CC: objetivos oficiais](https://www.isc2.org/certifications/cc/cc-certification-exam-outline)
- [Segurança da informação](../../04-Seguranca-da-Informacao/README.md)
- [Laboratórios práticos](../../12-Labs-Praticos/README.md)

[Governança de segurança](02-Governanca.md) · [Identidade e controle de acesso](03-IAM.md) · [Redes e segurança de nuvem](04-Redes-e-Cloud.md) · [Operações de segurança e resposta a incidentes](05-Operacoes-e-Incidentes.md)

## Propriedades de segurança e controles

Confidencialidade pode ser comprometida por leitura indevida mesmo quando nenhum arquivo muda. Integridade pode ser afetada por edição acidental ou maliciosa. Disponibilidade pode ser afetada por falha de infraestrutura, erro ou ataque. Um incidente pode afetar várias propriedades.

| Controle | Finalidade | Exemplo |
| --- | --- | --- |
| Preventivo | Reduz probabilidade | MFA, menor privilégio |
| Detectivo | Identifica ocorrência | Auditoria de logs |
| Corretivo | Trata efeito | Recuperação de backup |
| Administrativo | Define processo | Política |
| Físico | Protege local | Controle de entrada |

Evitar risco significa não realizar atividade; reduzir significa aplicar controles; transferir distribui parte do impacto; aceitar mantém risco residual por decisão autorizada e documentada. Os cânones ISC2 orientam proteção da sociedade, conduta responsável, diligência e avanço da profissão.

**Caso comentado:** uma aplicação restrita possui backup, mas permite leitura pública. O backup favorece disponibilidade, não confidencialidade. Proponha autorização, teste negativo e investigação da exposição.
