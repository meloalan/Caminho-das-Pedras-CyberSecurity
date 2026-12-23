# ISC2 CC: Certified in Cybersecurity

[Voltar para Certificações](README.md) | [Roadmap por especialidade](../14-Roadmap/certificacoes-por-area.md)

A CC é uma certificação de entrada da ISC2, independente de fabricante, indicada para estudantes, profissionais em transição e pessoas que querem consolidar fundamentos de segurança da informação. Não exige experiência profissional prévia. Não é uma certificação de pentest nem substitui experiência prática.

## Exame e requisitos

Dados consultados em 23/12/2026. O conteúdo atualizado entrou em vigor em 01/09/2026.

| Item | Informação |
| --- | --- |
| Formato | CAT (teste adaptativo computadorizado), múltipla escolha e tipos avançados de itens |
| Questões | 100 a 125 |
| Duração | 2 horas |
| Aprovação | 700 de 1.000 pontos na escala ISC2 (não significa 70% de acertos) |
| Idiomas | Inglês, espanhol, alemão, japonês e chinês (este último em janelas específicas); português não consta na lista oficial consultada |
| Aplicação | Centro Pearson VUE autorizado |
| Experiência | Não exigida |
| Manutenção | 45 CPEs em três anos; AMF anual de US$ 50 para quem possui somente a CC |

Após aprovação, complete a solicitação de certificação, aceite as condições aplicáveis e pague a primeira AMF após aprovação da solicitação. Aprovação na prova não equivale automaticamente à emissão da credencial. Consulte taxas, disponibilidade, regras de remarcação e eventuais programas promocionais antes de agendar; não presuma que a prova seja gratuita.

## Visão visual do exame

![Gráfico de barras dos pesos médios dos cinco domínios ISC2 CC e resumo do exame](../assets/images/certificacoes/isc2-cc-dominios.svg)

Fonte de referência: [programa oficial da ISC2 CC](https://www.isc2.org/certifications/cc/cc-certification-exam-outline), edição indicada neste guia. Os dados textuais abaixo complementam a imagem.

## Domínios vigentes

| Domínio | Peso médio | O que estudar |
| --- | ---: | --- |
| 1. Security Principles | 24% | CIA, AAA, risco, controles, ética, privacidade e governança |
| 2. Security Governance | 17,3% | Continuidade, recuperação, conscientização, métricas e políticas |
| 3. Identity and Access Management (IAM) Concepts | 20% | Ciclo de vida de identidades, MFA, RBAC, DAC, MAC, menor privilégio e segregação de funções |
| 4. Networking and Cloud Security Concepts | 21,3% | OSI, TCP/IP, IPv4/IPv6, VPN, firewalls, segmentação, Zero Trust e responsabilidade compartilhada |
| 5. Security Operations and Incident Response | 17,3% | Logs, triagem, CTI, resposta a incidentes, classificação de dados, criptografia e gestão de ativos |

Os pesos oficiais são aproximados por arredondamento. Conceitos básicos de segurança de IA atravessam os cinco domínios: proteção de dados e modelos, identidade de agentes, riscos e monitoramento. Não confunda o programa anterior a setembro de 2026 com o atual.

## Estudo aprofundado: um guia para cada domínio

- [Princípios de segurança (24%)](ISC2-CC/01-Principios-de-Seguranca.md): explicações, cenário prático, questão autoral e revisão.
- [Governança de segurança (17,3%)](ISC2-CC/02-Governanca.md): explicações, cenário prático, questão autoral e revisão.
- [Identidade e controle de acesso (20%)](ISC2-CC/03-IAM.md): explicações, cenário prático, questão autoral e revisão.
- [Redes e segurança de nuvem (21,3%)](ISC2-CC/04-Redes-e-Cloud.md): explicações, cenário prático, questão autoral e revisão.
- [Operações de segurança e resposta a incidentes (17,3%)](ISC2-CC/05-Operacoes-e-Incidentes.md): explicações, cenário prático, questão autoral e revisão.

## Plano de estudos sugerido (6 semanas)

| Semana | Foco | Entrega |
| --- | --- | --- |
| 1 | Princípios, risco e ética | Mapa de CIA, ameaças, vulnerabilidades e controles |
| 2 | Governança e continuidade | Exercício de RTO/RPO, BCP/DRP e matriz de risco |
| 3 | IAM | Matriz RBAC, MFA e revisão de acessos fictícios |
| 4 | Redes e nuvem | Diagrama de rede segmentada e responsabilidades IaaS/PaaS/SaaS |
| 5 | Operações e incidentes | Triagem de logs de laboratório, registro de incidente e classificação de dados |
| 6 | Revisão | Simulados autorais, revisão dos erros e explicação dos cenários |

Ajuste o prazo conforme o diagnóstico inicial. Pratique questões inéditas, explique por que as alternativas incorretas estão erradas e acompanhe o desempenho por domínio. Não utilize dumps ou questões reais protegidas do exame.

## Prática no repositório

- [Fundamentos de TI](../01-Fundamentos/README.md) e [Redes](../02-Redes/README.md).
- [Linux e Windows](../03-Linux-e-Windows/README.md) e [Segurança da Informação](../04-Seguranca-da-Informacao/README.md).
- [SOC e Blue Team](../05-SOC-Blue-Team/README.md) e [Incident Response](../10-Incident-Response/README.md).
- [Labs práticos](../12-Labs-Praticos/README.md).

## Próximo passo

Escolha uma área em vez de acumular certificações introdutórias. Security+ é uma alternativa ou complemento generalista; SC-900 é opcional para o ecossistema Microsoft. Para SOC, considere SC-200 ou CySA+ após prática; para governança, CGRC; para cloud, uma base de plataforma seguida de certificação especializada. Veja o [roadmap completo por área](../14-Roadmap/certificacoes-por-area.md).

## Fontes oficiais

- [ISC2 CC](https://www.isc2.org/certifications/cc)
- [Objetivos oficiais do exame](https://www.isc2.org/certifications/cc/cc-certification-exam-outline)
- [Atualização do exame de setembro de 2026](https://www.isc2.org/Insights/2026/08/inside-the-updated-isc2-cc-exam)
- [Recursos de estudo](https://www.isc2.org/certifications/cc/cc-self-study-resources)
- [FAQ ISC2](https://www.isc2.org/frequently-asked-questions)
- [Políticas de manutenção](https://www.isc2.org/policies-procedures/member-policies)

Material educacional independente, sem vínculo oficial com a ISC2.

## Comparação com outras credenciais

A CC valida uma base conceitual. A [Security+](Security-Plus.md) também é generalista; a [SSCP](ISC2-SSCP.md) aprofunda administração e operação e possui requisitos de experiência. A [CISSP](ISC2-CISSP.md) é voltada a profissionais experientes. Não é preciso seguir toda a sequência. Consulte o [catálogo por emissor](catalogo-por-emissor.md) e o [guia de escolha](como-escolher.md).

## Como interpretar cenários de prova

A prova adaptativa avalia conhecimentos em diferentes níveis de dificuldade. Não deduza aprovação pela quantidade de questões. Procure entender o problema, identificar o objetivo do controle e eliminar alternativas que confundem etapas ou extrapolam autorização.

| Conceitos | Diferença |
| --- | --- |
| Ameaça e vulnerabilidade | Ameaça é potencial causa de dano; vulnerabilidade é fraqueza. |
| Autenticação e autorização | Verificar identidade não equivale a conceder acesso. |
| Hash e criptografia | Hash verifica integridade com referência confiável; criptografia protege conteúdo. |
| RTO e RPO | Tempo-alvo de recuperação e perda temporal tolerável, respectivamente. |
| Evento e incidente | Atividade registrada não equivale a incidente confirmado. |

## Questões autorais

1. Uma conta precisa apenas ler relatórios. Qual princípio deve orientar o acesso? **Menor privilégio.** Conceder administração seria desproporcional.
2. Um sistema tolera perder dados de 30 minutos. Qual objetivo é esse? **RPO.** O RTO representa tempo de recuperação.
3. Um arquivo tem hash diferente da referência. Qual propriedade foi afetada? **Integridade.** A diferença não identifica quem alterou.
4. Firewall permite conexão, mas aplicação nega leitura. Qual controle atua? **Autorização na aplicação.** A conectividade não garante acesso a dados.
5. Um alerta de login incomum aparece no SIEM. O que concluir? **É necessário investigar.** O alerta não comprova comprometimento.

Use os capítulos de cada domínio para aprofundar erros e explicar por que as alternativas seriam inadequadas.
