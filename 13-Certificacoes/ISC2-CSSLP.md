# ISC2-CSSLP: Certified Secure Software Lifecycle Professional

[← Catálogo de certificações](README.md) · [Comparação por emissor](catalogo-por-emissor.md) · [Trilhas de carreira](../14-Roadmap/certificacoes-por-area.md)

## Visão geral

Certified Secure Software Lifecycle Professional faz parte do portfólio de ISC2. Esta página apresenta uma trilha de preparação independente, em português, orientada à prática. A classificação de nível abaixo é editorial, não uma classificação oficial de senioridade.

| Perfil | Informação |
| --- | --- |
| Emissor | ISC2 |
| Nível sugerido | Avançado |
| Área principal | AppSec e DevSecOps |
| Tipo de material | Guia de preparação, não certificação oficial |
| Fonte | [Página oficial ou catálogo](https://www.isc2.org/certifications/csslp) |

Engenheiros de software, arquitetos e especialistas responsáveis por integrar segurança ao ciclo de desenvolvimento, não apenas realizar testes finais.

## Para quem faz sentido e quando fazer

Antes de investir, compare a descrição da vaga desejada com os conhecimentos abaixo. A credencial é particularmente útil quando você consegue explicar por que precisa dela no seu trabalho ou projeto. Se ainda não conhece redes, sistemas, identidade e princípios de segurança, considere [ISC2 CC](ISC2-CC.md) e os [fundamentos do repositório](../01-Fundamentos/README.md). Não é necessário obter todas as credenciais da mesma trilha.

## Requisitos, inscrição e manutenção

Em regra, quatro anos em domínios pertinentes; verificar dispensas e Associate.

O exame, o treinamento e a emissão da credencial podem ter condições distintas. Confirme na fonte: versão do programa, formato de avaliação, idiomas, modalidade, validade, renovação, taxas, impostos, retake, eventual treinamento obrigatório e documentação de experiência. Faça a inscrição exclusivamente pelos canais autorizados. Este guia não fixa valores nem duração de prova sem confirmação individual da edição.

## Conteúdos explicados e aplicação profissional

### Requisitos e arquitetura

converta ameaças em critérios testáveis. Modele atores, dados, componentes e fronteiras; autorização define quais ações cada papel pode executar sobre cada recurso.

### Implementação

valide entradas, centralize autorização, use bibliotecas mantidas e não coloque segredos no código. Consultas parametrizadas separam dados de instruções; validação no navegador não substitui controle no servidor.

### Testes

SAST analisa código, DAST observa aplicação em execução, SCA identifica dependências e licenças. Resultados precisam de contexto, revisão manual e testes de regressão.

### Ciclo de vida

controle mudanças, procedência de artefatos, dependências, implantação, rollback e resposta a vulnerabilidades. Defina responsável por correções após lançamento.

### Caso comentado

API permite leitura de registros alheios ao trocar identificador. Implemente autorização por objeto no servidor e teste acessos permitidos e negados. Ocultar identificador não resolve.

## Plano de estudo sugerido

| Etapa | Conteúdo | Entrega |
| --- | --- | --- |
| 1: Diagnóstico | Conceitos de software seguro; requisitos | Mapa de lacunas com objetivos oficiais |
| 2: Consolidação | arquitetura; implementação; testes; gestão do ciclo de vida; implantação e operações | Resumo de decisões e casos de uso |
| 3: Aplicação | implantação e operações; cadeia de suprimentos de software | Projeto de laboratório e revisão técnica |
| 4: Preparação final | Simulados autorais, revisão de lacunas e condições do exame | Diário de erros, checklist e nova avaliação |

A duração depende do ponto de partida e do formato. Para uma prova prática, repita exercícios sem depender de instruções passo a passo; para uma prova de conhecimentos, explique a justificativa das escolhas em cenários novos. Não use dumps ou material protegido.

## Laboratório e portfólio

**Exercício proposto:** Modelar ameaças de uma API própria, definir requisitos de autorização e inserir verificações de dependências no pipeline.

**Entregáveis:** Threat model, critérios de aceitação, resultados de testes e plano de correção.

Documente objetivo, ambiente, autorização, dados usados, procedimento, resultado observado, hipóteses alternativas, riscos e limitações. Use exclusivamente dados fictícios, públicos de treinamento ou devidamente anonimizados, e ambientes próprios ou autorizados. O exercício é uma proposta, não evidência de execução.

## Como avaliar sua preparação

- [ ] Li a especificação oficial aplicável à minha tentativa.
- [ ] Sei explicar conceitos de software seguro e requisitos em cenários diferentes.
- [ ] Consigo demonstrar o exercício proposto e explicar as decisões tomadas.
- [ ] Sei interpretar falhas, resultados inesperados e limites das evidências.
- [ ] Revisei os tópicos menos dominados com questões ou desafios inéditos.
- [ ] Confirmei requisitos de inscrição, emissão e manutenção antes de pagar.

## Certificações relacionadas

[BSCP](BSCP.md) · [CKS](CKS.md) · [ISC2-CISSP](ISC2-CISSP.md)

Essas opções podem ser complementares ou alternativas; não formam uma cadeia obrigatória. Compare o cargo pretendido, profundidade, tecnologia, custo total e disponibilidade de laboratório.

## Fontes oficiais e atualização

- [Certified Secure Software Lifecycle Professional: página ou catálogo oficial](https://www.isc2.org/certifications/csslp)
- [Catálogo de ISC2](https://www.isc2.org/certifications)
- [Guia de escolha de certificações](como-escolher.md)

Revisão editorial: 23/12/2026. As informações operacionais de cada tentativa devem ser confirmadas no portal oficial. Este conteúdo não representa vínculo com o emissor, aprovação em exame ou garantia de contratação.
