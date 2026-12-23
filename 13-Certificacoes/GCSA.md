# GCSA: GIAC Cloud Security Automation

[← Catálogo de certificações](README.md) · [Comparação por emissor](catalogo-por-emissor.md) · [Trilhas de carreira](../14-Roadmap/certificacoes-por-area.md)

## Visão geral

GIAC Cloud Security Automation faz parte do portfólio de GIAC. Esta página apresenta uma trilha de preparação independente, em português, orientada à prática. A classificação de nível abaixo é editorial, não uma classificação oficial de senioridade.

| Perfil | Informação |
| --- | --- |
| Emissor | GIAC |
| Nível sugerido | Avançado |
| Área principal | DevSecOps |
| Tipo de material | Guia de preparação, não certificação oficial |
| Fonte | [Página oficial ou catálogo](https://www.giac.org/certifications/) |

Engenheiros que automatizam controles de segurança em pipelines e infraestrutura cloud.

## Para quem faz sentido e quando fazer

Antes de investir, compare a descrição da vaga desejada com os conhecimentos abaixo. A credencial é particularmente útil quando você consegue explicar por que precisa dela no seu trabalho ou projeto. Se ainda não conhece redes, sistemas, identidade e princípios de segurança, considere [ISC2 CC](ISC2-CC.md) e os [fundamentos do repositório](../01-Fundamentos/README.md). Não é necessário obter todas as credenciais da mesma trilha.

## Requisitos, inscrição e manutenção

Experiência em cloud, scripts e CI/CD; consultar objetivos e modalidade GIAC.

O exame, o treinamento e a emissão da credencial podem ter condições distintas. Confirme na fonte: versão do programa, formato de avaliação, idiomas, modalidade, validade, renovação, taxas, impostos, retake, eventual treinamento obrigatório e documentação de experiência. Faça a inscrição exclusivamente pelos canais autorizados. Este guia não fixa valores nem duração de prova sem confirmação individual da edição.

## Conteúdos explicados e aplicação profissional

### IaC

versione configuração cloud, revise mudanças e verifique políticas antes de aplicar. Estado real pode divergir do declarado; monitore drift.

### Pipelines

proteja identidades, permissões, segredos e artefatos. Valide dependências, assinaturas e origem, separando ambientes e aprovações.

### Automação

testes de IaC, políticas de configuração, inventário e monitoramento ajudam a prevenir mudanças inseguras. Preveja falha, exceção e rollback.

### Operação

integre logs e resultados ao processo de resposta, monitore postura e defina responsáveis por correções.

### Caso comentado

pipeline usa token com acesso global. Use identidade de escopo mínimo e credenciais temporárias quando suportadas, teste permissões e registre mudança.

## Plano de estudo sugerido

| Etapa | Conteúdo | Entrega |
| --- | --- | --- |
| 1: Diagnóstico | Automação cloud; infraestrutura como código | Mapa de lacunas com objetivos oficiais |
| 2: Consolidação | segurança de pipelines; gestão de segredos | Resumo de decisões e casos de uso |
| 3: Aplicação | gestão de segredos; controles e monitoramento automatizados | Projeto de laboratório e revisão técnica |
| 4: Preparação final | Simulados autorais, revisão de lacunas e condições do exame | Diário de erros, checklist e nova avaliação |

A duração depende do ponto de partida e do formato. Para uma prova prática, repita exercícios sem depender de instruções passo a passo; para uma prova de conhecimentos, explique a justificativa das escolhas em cenários novos. Não use dumps ou material protegido.

## Laboratório e portfólio

**Exercício proposto:** Construir pipeline próprio que verifica IaC e dependências, com segredos fictícios e aprovação de mudanças.

**Entregáveis:** Código versionado, relatórios de verificação e evidência de rollback.

Documente objetivo, ambiente, autorização, dados usados, procedimento, resultado observado, hipóteses alternativas, riscos e limitações. Use exclusivamente dados fictícios, públicos de treinamento ou devidamente anonimizados, e ambientes próprios ou autorizados. O exercício é uma proposta, não evidência de execução.

## Como avaliar sua preparação

- [ ] Li a especificação oficial aplicável à minha tentativa.
- [ ] Sei explicar automação cloud e infraestrutura como código em cenários diferentes.
- [ ] Consigo demonstrar o exercício proposto e explicar as decisões tomadas.
- [ ] Sei interpretar falhas, resultados inesperados e limites das evidências.
- [ ] Revisei os tópicos menos dominados com questões ou desafios inéditos.
- [ ] Confirmei requisitos de inscrição, emissão e manutenção antes de pagar.

## Certificações relacionadas

[CKS](CKS.md) · [ISC2-CSSLP](ISC2-CSSLP.md) · [ISC2-CCSP](ISC2-CCSP.md)

Essas opções podem ser complementares ou alternativas; não formam uma cadeia obrigatória. Compare o cargo pretendido, profundidade, tecnologia, custo total e disponibilidade de laboratório.

## Fontes oficiais e atualização

- [GIAC Cloud Security Automation: página ou catálogo oficial](https://www.giac.org/certifications/)
- [Catálogo de GIAC](https://www.giac.org/certifications/)
- [Guia de escolha de certificações](como-escolher.md)

Revisão editorial: 23/12/2026. As informações operacionais de cada tentativa devem ser confirmadas no portal oficial. Este conteúdo não representa vínculo com o emissor, aprovação em exame ou garantia de contratação.
