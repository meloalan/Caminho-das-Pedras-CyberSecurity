# Roadmap de certificações por especialidade em Cybersecurity

[Voltar ao Roadmap](README.md) | [Módulo de Certificações](../13-Certificacoes/README.md) | [ISC2 CC](../13-Certificacoes/ISC2-CC.md)

Atualizado em 23/12/2026. Este guia conecta habilidades, prática e credenciais para orientar a evolução profissional. As sequências são sugestões editoriais, não pré-requisitos oficiais, equivalências ou garantias de promoção. Não é necessário obter todas as certificações de uma linha: escolha as que se encaixam no cargo, na tecnologia e no orçamento.

Acesse também a [biblioteca de 59 guias individuais](../13-Certificacoes/README.md) e o [catálogo por emissor](../13-Certificacoes/catalogo-por-emissor.md) para estudar cada credencial separadamente.

## 1. Base comum

Comece com redes, Linux/Windows, identidade, segurança, Git e noções de programação. A [ISC2 CC](../13-Certificacoes/ISC2-CC.md) é uma opção inicial sem exigência de experiência. Security+ também é uma opção generalista; Network+ ou CCNA podem apoiar quem precisa reforçar redes. SC-900 e AZ-900 são complementos opcionais de plataforma.

| Etapa | Meta |
| --- | --- |
| Fundamentos | Explicar conceitos e executar um laboratório simples |
| Júnior | Investigar ou implementar controles com orientação |
| Pleno | Trabalhar com autonomia, validar resultados e documentar decisões |
| Sênior / especialista | Projetar soluções, lidar com casos complexos e orientar outras pessoas |
| Liderança (opcional) | Gerenciar risco, estratégia, orçamento, pessoas e resultados |

## 2. Mapa visual

```mermaid
flowchart TD
    A["Fundamentos de TI e segurança"] --> B["ISC2 CC ou Security+"]
    B --> C["Defesa: SOC, DFIR, Hunting, CTI"]
    B --> D["Ofensiva: Pentest e Red Team"]
    B --> E["Engenharia: Cloud, Redes, IAM, AppSec, DevSecOps"]
    B --> F["Governança: GRC, Auditoria, Privacidade"]
    B --> G["Especialidades: OT/ICS, IA, DLP, Vulnerabilidades"]
    C --> H["Especialista técnico ou arquiteto"]
    D --> H
    E --> H
    F --> I["Gestão, estratégia e liderança"]
    G --> H
    H --> I
```

## Comparação visual por nível

![Matriz resumida de certificações por área e nível](../assets/images/certificacoes/trilhas-por-nivel.svg)

A matriz apresenta seis grupos como visão resumida. A tabela seguinte detalha as 20 especialidades.

## 3. Trilhas de certificação

| Área de atuação | Júnior / entrada | Pleno / consolidação | Sênior / especialização |
| --- | --- | --- | --- |
| SOC / Blue Team | CC, SC-900 ou BTL1 | SC-200 ou CySA+ | GSOC, GCIH ou BTL2 |
| Detection Engineering / Purple Team | CC, BTL1 | SC-200, GCIA | GCDA, GCIH ou GXPN conforme foco |
| Threat Hunting | CC, Security+ | SC-200, GCIA | GCFA ou GCIH |
| DFIR / Forense digital | CC, BTL1 | GCIH ou GCFE | GCFA ou GREM |
| Cyber Threat Intelligence (CTI) | CC, Security+ | GCTI | GCTI + experiência em inteligência; CISSP para visão ampla |
| Pentest / Red Team | CC, eJPT | PNPT, PenTest+ ou OSCP/OSCP+ | OSEP, OSWE ou GXPN conforme especialidade |
| Gestão de vulnerabilidades | CC, Security+ | CySA+ ou PenTest+ | SecurityX, CISSP (governança técnica) |
| Cloud Security | AZ-900 ou AWS Cloud Practitioner | SC-500, AWS Security: Specialty ou CCSK | CCSP; SC-100 para arquitetura Microsoft |
| Segurança de redes | Network+ ou CCNA | CCNP Security, GCIA | CCIE Security ou CISSP conforme função |
| IAM / PAM | CC, SC-900 | SC-300 ou certificação do fornecedor PAM utilizado | CISSP ou SC-100 (arquitetura) |
| AppSec | CC, fundamentos de desenvolvimento | BSCP ou CSSLP (se elegível) | OSWE ou CSSLP conforme foco |
| DevSecOps / Kubernetes | CC, fundamentos Linux, Git e cloud | CKA e depois CKS | GCSA, CSSLP ou CCSP conforme atuação |
| GRC / Cyber Strategy | CC, fundamentos ISO 27001 | CGRC ou ISO 27001 Lead Implementer (conforme emissor) | CRISC, CISM ou CISSP |
| Auditoria de TI | CC, fundamentos de auditoria | CISA (se elegível) ou ISO 27001 Lead Auditor | CISA + CRISC ou CISM, conforme função |
| Privacidade / proteção de dados | CC, fundamentos LGPD | CIPP/E (contexto europeu) ou CIPM | CDPSE, CIPT ou CIPM conforme foco |
| DLP / Information Protection | CC, SC-900 | SC-401 | SC-100 ou CISSP |
| OT / ICS Security | CC, redes e fundamentos industriais | GICSP | GRID ou GCIP conforme função |
| Segurança de IA | CC, fundamentos de IA e cloud | SC-500 ou formação específica em AI Security | AAISM ou AAIA (conforme função e elegibilidade) |
| Arquitetura de segurança | CC, Security+ | SSCP ou certificação técnica de plataforma | CISSP, SC-100, CCSP ou ISSAP conforme escopo |
| Gestão / liderança / CISO | CC, fundamentos de risco | CGRC ou CRISC (se elegível) | CISM, CISSP; experiência comprovada em gestão |

A mesma credencial pode fazer sentido em níveis distintos. A classificação é uma referência de estudo, não uma avaliação oficial da senioridade de quem passa no exame.

## 4. Competências e portfólio por área

| Área | Habilidades centrais | Projeto demonstrável (laboratório ou dados fictícios) |
| --- | --- | --- |
| SOC / Blue Team | SIEM, EDR, triagem, investigação | [Lab Sentinel](../12-Labs-Praticos/README.md) com relatório de incidente |
| Detection / Purple Team | Sigma, KQL/SPL, tuning e ATT&CK | [Regra com testes](../08-Detection-Engineering/README.md), cobertura e falsos positivos |
| Hunting | Hipóteses, telemetria e análise temporal | [Hunt documentado](../09-Threat-Hunting/README.md) com limitações |
| DFIR | Preservação, cadeia de custódia, timeline | Análise de imagem forense de treinamento e relatório |
| CTI | Ciclo de inteligência, TTPs e fontes | Briefing com indicadores públicos, nível de confiança e impacto |
| Pentest / Red Team | Metodologia, escopo, validação e comunicação | Relatório de vulnerabilidades em aplicação de treinamento autorizada |
| Vulnerabilidades | Inventário, CVSS, risco e remediação | Backlog fictício priorizado com validação de correção |
| Cloud | IAM, logs, redes, postura e custos | Ambiente isolado com controle de acesso e log auditável |
| Redes | Segmentação, firewalls e tráfego | [Diagrama e análise de tráfego](../02-Redes/README.md) com teste de controle |
| IAM / PAM | Ciclo de identidades, MFA, RBAC e privilégios | Matriz de acesso e revisão de permissões |
| AppSec | SDLC seguro, OWASP, threat modeling | Threat model e revisão de uma aplicação própria |
| DevSecOps | CI/CD, SAST/SCA, IaC e segredos | Pipeline de laboratório com verificações e correções documentadas |
| GRC / Strategy | ISO 27001, NIST CSF, risco, maturidade | Gap assessment e roadmap de controles fictício |
| Auditoria | Evidências, amostragem, controles | Plano de auditoria com critérios, achados e recomendações |
| Privacidade | LGPD, inventário de dados, minimização | Inventário fictício e avaliação de impacto à privacidade |
| DLP | Classificação, retenção, políticas e exceções | Política DLP com dados sintéticos e teste de falso positivo |
| OT / ICS | Segurança de processo, disponibilidade, segmentação | Diagrama de arquitetura industrial simulada e análise de risco sem atuar em planta real |
| Segurança de IA | Governança de modelos, dados e agentes | Threat model de aplicação de IA própria e controles de acesso |
| Arquitetura | Zero Trust, requisitos e trade-offs | Arquitetura de referência com decisões justificadas |
| Gestão / CISO | Estratégia, métricas e orçamento | Plano fictício de segurança com prioridades, indicadores e custos |

As especialidades além do foco defensivo atual são direções de carreira; nem todos os projetos desta tabela já existem como labs no repositório. Execute somente em ambientes próprios ou autorizados.

## 5. Certificações e requisitos de experiência

| Credencial | Referência de elegibilidade |
| --- | --- |
| ISC2 CC | Sem experiência prévia obrigatória |
| ISC2 SSCP | Em regra, 1 ano de experiência relevante |
| ISC2 CGRC | Em regra, 2 anos |
| ISC2 CSSLP | Em regra, 4 anos |
| ISC2 CISSP | Em regra, 5 anos em pelo menos dois domínios, com possível redução prevista pela ISC2 |
| ISC2 CCSP | Em regra, 5 anos em TI, incluindo 3 em segurança e 1 em domínio CCSP; há dispensas específicas |
| CISA, CISM, CRISC, CDPSE | Consulte a experiência e condições específicas da ISACA; aprovação no exame não implica emissão |
| SC-100 | Para obter a credencial de arquiteto, confira as certificações associadas aceitas pela Microsoft |
| CKS | Confira o requisito de aprovação no CKA na Linux Foundation |
| ISO 27001 Lead Auditor / Lead Implementer | Regras variam por organismo certificador e categoria profissional |

Quem passa em exames ISC2 de nível avançado sem cumprir experiência pode verificar o caminho Associate of ISC2, quando aplicável. Não use o título da certificação plena antes de recebê-la.

**Atenção a mudanças:** AZ-500 foi aposentada em 31/08/2026; a Microsoft introduziu SC-500 para segurança de nuvem e IA. A CC teve novo conteúdo em 01/09/2026. Confira sempre o catálogo e o idioma do exame antes da compra.

## 6. Como escolher sem desperdiçar dinheiro

1. Leia descrições de vagas do cargo desejado e identifique habilidades recorrentes.
2. Escolha uma certificação generalista ou específica que cubra uma lacuna real.
3. Estude o conteúdo oficial e faça um projeto que demonstre a competência.
4. Compare taxa de prova, câmbio, impostos, treinamento, retake, renovação e CPEs.
5. Priorize materiais gratuitos e reembolso educacional, quando disponível; GIAC e algumas formações avançadas podem exigir orçamento elevado.
6. Revise o plano conforme experiência e resultados, não pela quantidade de badges.

## 7. Catálogos oficiais

- [ISC2](https://www.isc2.org/certifications) e [requisitos CISSP](https://www.isc2.org/certifications/cissp/cissp-experience-requirements).
- [Microsoft Credentials](https://learn.microsoft.com/en-us/credentials/) e [SC-500](https://learn.microsoft.com/en-us/credentials/certifications/cloud-and-ai-security-engineer-associate/).
- [CompTIA](https://www.comptia.org/en-us/certifications/).
- [GIAC](https://www.giac.org/certifications/).
- [ISACA](https://www.isaca.org/credentialing).
- [OffSec](https://www.offsec.com/), [INE Security](https://security.ine.com/) e [TCM Security](https://certifications.tcm-sec.com/).
- [Security Blue Team](https://www.securityblue.team/).
- [AWS Certification](https://aws.amazon.com/certification/), [Cloud Security Alliance: CCSK](https://cloudsecurityalliance.org/education/ccsk) e [Cisco Certifications](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/index.html).
- [Linux Foundation Training & Certification](https://training.linuxfoundation.org/).
- [PortSwigger Web Security Academy: BSCP](https://portswigger.net/web-security/certification).
- [IAPP](https://iapp.org/certify/) e [ISO/IEC 27001](https://www.iso.org/standard/27001).

Os catálogos são pontos de partida; preços, códigos de exames, disponibilidade regional, requisitos e nomenclaturas podem mudar. Certificados de curso e credenciais profissionais não são necessariamente equivalentes.
