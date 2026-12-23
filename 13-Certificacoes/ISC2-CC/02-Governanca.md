# ISC2 CC: Governança de segurança

[← Guia ISC2 CC](../ISC2-CC.md) · [Catálogo](../README.md)

Peso médio do domínio na atualização de setembro de 2026: **17,3%**. Esta página é uma explicação autoral de estudo e não substitui o programa oficial.

## Conceitos essenciais

Governança define direção, responsabilidades e supervisão. Política expressa uma regra organizacional; padrão define requisitos uniformes; procedimento descreve como executá-los. Risco deve ter responsável e tratamento registrado.

## Aplicação em segurança

Continuidade sustenta atividades essenciais; recuperação de desastre restabelece capacidades técnicas. RTO é o tempo-alvo para recuperar; RPO é o limite temporal de perda de dados tolerável. Backups precisam ser restauráveis, não apenas existentes.

## Contexto profissional e IA

Treinamento, gestão de terceiros, métricas e compliance ajudam a operacionalizar a governança. Em IA, considere políticas de uso, fornecedores, aprovação e monitoramento de riscos.

## Exercício prático

Um sistema crítico precisa recuperar em quatro horas e tolera perda máxima de 30 minutos. Defina RTO de quatro horas e RPO de 30 minutos; teste uma restauração coerente com essas metas.

Registre as decisões e as evidências em documento de laboratório. Não utilize dados reais de clientes ou ambientes sem autorização.

## Questão autoral comentada

**Um backup diário atende RPO de 30 minutos sozinho?**

Não. A frequência de cópia e a capacidade real de recuperação precisam atender à perda máxima tolerada.

## Checklist

- [ ] Consigo explicar os conceitos sem decorar frases.
- [ ] Consigo resolver o cenário e justificar cada decisão.
- [ ] Comparei este resumo com os objetivos oficiais do domínio.
- [ ] Revisei os erros e identifiquei temas para praticar.

## Fontes e continuidade

- [ISC2 CC: objetivos oficiais](https://www.isc2.org/certifications/cc/cc-certification-exam-outline)
- [Segurança da informação](../../04-Seguranca-da-Informacao/README.md)
- [Laboratórios práticos](../../12-Labs-Praticos/README.md)

[Princípios de segurança](01-Principios-de-Seguranca.md) · [Identidade e controle de acesso](03-IAM.md) · [Redes e segurança de nuvem](04-Redes-e-Cloud.md) · [Operações de segurança e resposta a incidentes](05-Operacoes-e-Incidentes.md)

## Documentos, métricas e continuidade

Política estabelece obrigação; padrão define requisitos uniformes; procedimento descreve passos; diretriz orienta decisões. Documento não prova execução. Uma revisão de acesso exige evidências de análise, decisão e tratamento de exceções.

KPI mede desempenho; KRI sinaliza exposição. Percentual de revisões no prazo pode ser KPI; número de contas privilegiadas sem revisão pode ser KRI. Defina fórmula, fonte, responsável e limites.

BIA identifica processos críticos e dependências. BCP mantém atividades essenciais; DRP restaura capacidades técnicas. RTO de quatro horas e RPO de trinta minutos não são atendidos apenas por backup diário; teste consistência e recuperação.

**Caso comentado:** fornecedor crítico não apresenta evidência de recuperação. Registre requisito, evidência ausente, impacto potencial, responsável e plano. Falta de evidência não prova falha real, mas impede confirmar eficácia.
