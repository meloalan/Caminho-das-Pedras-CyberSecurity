# ISC2 CC: Identidade e controle de acesso

[← Guia ISC2 CC](../ISC2-CC.md) · [Catálogo](../README.md)

Peso médio do domínio na atualização de setembro de 2026: **20%**. Esta página é uma explicação autoral de estudo e não substitui o programa oficial.

## Conceitos essenciais

Identificação declara uma identidade; autenticação verifica a alegação; autorização decide os recursos permitidos. MFA usa fatores de categorias distintas, como conhecimento e posse, não duas senhas.

## Aplicação em segurança

DAC permite decisões por proprietários conforme regras; MAC aplica política obrigatória central, frequentemente com rótulos; RBAC associa permissões a papéis; ABAC avalia atributos e contexto. Menor privilégio limita permissões ao necessário; segregação de funções reduz conflitos.

## Contexto profissional e IA

Gerencie o ciclo de vida de contas, incluindo admissão, mudança de função e desligamento. Identidades não humanas, serviços e agentes de IA também exigem escopo, rastreabilidade, revisão e proteção de credenciais.

## Exercício prático

Crie matriz fictícia com cargos de analista, supervisor e administrador. Revogue acesso de usuário desligado e demonstre que o analista não pode aprovar a própria alteração crítica.

Registre as decisões e as evidências em documento de laboratório. Não utilize dados reais de clientes ou ambientes sem autorização.

## Questão autoral comentada

**Senha mais PIN é necessariamente MFA?**

Não. Ambos são fatores de conhecimento; MFA requer fatores de categorias distintas.

## Checklist

- [ ] Consigo explicar os conceitos sem decorar frases.
- [ ] Consigo resolver o cenário e justificar cada decisão.
- [ ] Comparei este resumo com os objetivos oficiais do domínio.
- [ ] Revisei os erros e identifiquei temas para praticar.

## Fontes e continuidade

- [ISC2 CC: objetivos oficiais](https://www.isc2.org/certifications/cc/cc-certification-exam-outline)
- [Segurança da informação](../../04-Seguranca-da-Informacao/README.md)
- [Laboratórios práticos](../../12-Labs-Praticos/README.md)

[Princípios de segurança](01-Principios-de-Seguranca.md) · [Governança de segurança](02-Governanca.md) · [Redes e segurança de nuvem](04-Redes-e-Cloud.md) · [Operações de segurança e resposta a incidentes](05-Operacoes-e-Incidentes.md)

## Modelos de autorização

| Modelo | Como decide | Exemplo |
| --- | --- | --- |
| DAC | Proprietário ou delegação | Permissões de arquivo |
| MAC | Política central obrigatória e rótulos | Ambiente classificado |
| RBAC | Funções organizacionais | Analista lê, gestor aprova |
| ABAC | Atributos e contexto | Departamento e dispositivo |

Bell-LaPadula enfatiza confidencialidade; Biba enfatiza integridade. SSO reduz logins separados; federação estabelece confiança entre domínios. MFA combina fatores de categorias distintas: conhecimento, posse ou inerência.

Na admissão, conceda acesso conforme função; na mudança de cargo, revise o acesso anterior; no desligamento, revogue contas e sessões conforme procedimento. Contas de serviço exigem dono, escopo e rastreabilidade.

**Caso comentado:** administrador usa conta privilegiada para ler e-mail cotidiano. Separe contas normal e privilegiada, use ativação temporária, MFA, logs e revisão de funções.
