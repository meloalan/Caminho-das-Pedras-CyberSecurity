# BSCP: Burp Suite Certified Practitioner

[← Catálogo de certificações](README.md) · [Comparação por emissor](catalogo-por-emissor.md) · [Trilhas de carreira](../14-Roadmap/certificacoes-por-area.md)

## Visão geral

Burp Suite Certified Practitioner faz parte do portfólio de PortSwigger. Esta página apresenta uma trilha de preparação independente, em português, orientada à prática. A classificação de nível abaixo é editorial, não uma classificação oficial de senioridade.

| Perfil | Informação |
| --- | --- |
| Emissor | PortSwigger |
| Nível sugerido | Intermediário |
| Área principal | AppSec e pentest web |
| Tipo de material | Guia de preparação, não certificação oficial |
| Fonte | [Página oficial ou catálogo](https://portswigger.net/web-security/certification) |

Analistas que querem demonstrar habilidade prática em segurança web com Burp Suite e metodologia de testes.

## Para quem faz sentido e quando fazer

Antes de investir, compare a descrição da vaga desejada com os conhecimentos abaixo. A credencial é particularmente útil quando você consegue explicar por que precisa dela no seu trabalho ou projeto. Se ainda não conhece redes, sistemas, identidade e princípios de segurança, considere [ISC2 CC](ISC2-CC.md) e os [fundamentos do repositório](../01-Fundamentos/README.md). Não é necessário obter todas as credenciais da mesma trilha.

## Requisitos, inscrição e manutenção

Conferir exigência de licença Burp Suite Professional, disponibilidade e regras do exame.

O exame, o treinamento e a emissão da credencial podem ter condições distintas. Confirme na fonte: versão do programa, formato de avaliação, idiomas, modalidade, validade, renovação, taxas, impostos, retake, eventual treinamento obrigatório e documentação de experiência. Faça a inscrição exclusivamente pelos canais autorizados. Este guia não fixa valores nem duração de prova sem confirmação individual da edição.

## Conteúdos explicados e aplicação profissional

### HTTP

compreenda métodos, cabeçalhos, cookies, redirecionamentos e sessões. Proxy de teste autorizado permite observar requisições e respostas, mas não substitui análise de lógica.

### Controle de acesso

diferencie autenticação, autorização horizontal e vertical. Avalie se cada operação verifica identidade, papel e recurso no servidor.

### Aplicações e APIs

estude validação de entrada, tratamento de erros, serialização, origem de dados e limites de confiança. Use labs Web Security Academy conforme regras.

### Relatórios

registre causa, contexto, impacto e correção, incluindo teste de regressão. Resultado de scanner não comprova automaticamente vulnerabilidade.

### Caso comentado

aplicação retorna dados de outra conta mesmo com sessão válida. Problema é autorização por objeto, não falta de autenticação. Teste correção com contas fictícias.

## Plano de estudo sugerido

| Etapa | Conteúdo | Entrega |
| --- | --- | --- |
| 1: Diagnóstico | HTTP e sessões; controle de acesso | Mapa de lacunas com objetivos oficiais |
| 2: Consolidação | validação de entradas; segurança de APIs; testes de aplicações web | Resumo de decisões e casos de uso |
| 3: Aplicação | testes de aplicações web; interpretação de achados | Projeto de laboratório e revisão técnica |
| 4: Preparação final | Simulados autorais, revisão de lacunas e condições do exame | Diário de erros, checklist e nova avaliação |

A duração depende do ponto de partida e do formato. Para uma prova prática, repita exercícios sem depender de instruções passo a passo; para uma prova de conhecimentos, explique a justificativa das escolhas em cenários novos. Não use dumps ou material protegido.

## Laboratório e portfólio

**Exercício proposto:** Resolver labs da Web Security Academy e documentar vulnerabilidade, impacto e mitigação em cada exercício.

**Entregáveis:** Diário de labs e relatórios de achados com correções propostas.

Documente objetivo, ambiente, autorização, dados usados, procedimento, resultado observado, hipóteses alternativas, riscos e limitações. Use exclusivamente dados fictícios, públicos de treinamento ou devidamente anonimizados, e ambientes próprios ou autorizados. O exercício é uma proposta, não evidência de execução.

## Como avaliar sua preparação

- [ ] Li a especificação oficial aplicável à minha tentativa.
- [ ] Sei explicar http e sessões e controle de acesso em cenários diferentes.
- [ ] Consigo demonstrar o exercício proposto e explicar as decisões tomadas.
- [ ] Sei interpretar falhas, resultados inesperados e limites das evidências.
- [ ] Revisei os tópicos menos dominados com questões ou desafios inéditos.
- [ ] Confirmei requisitos de inscrição, emissão e manutenção antes de pagar.

## Certificações relacionadas

[eJPT](eJPT.md) · [OSWE](OSWE.md) · [ISC2-CSSLP](ISC2-CSSLP.md)

Essas opções podem ser complementares ou alternativas; não formam uma cadeia obrigatória. Compare o cargo pretendido, profundidade, tecnologia, custo total e disponibilidade de laboratório.

## Fontes oficiais e atualização

- [Burp Suite Certified Practitioner: página ou catálogo oficial](https://portswigger.net/web-security/certification)
- [Catálogo de PortSwigger](https://portswigger.net/web-security/certification)
- [Guia de escolha de certificações](como-escolher.md)

Revisão editorial: 23/12/2026. As informações operacionais de cada tentativa devem ser confirmadas no portal oficial. Este conteúdo não representa vínculo com o emissor, aprovação em exame ou garantia de contratação.
