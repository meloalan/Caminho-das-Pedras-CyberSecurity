# ISC2 CC: Operações de segurança e resposta a incidentes

[← Guia ISC2 CC](../ISC2-CC.md) · [Catálogo](../README.md)

Peso médio do domínio na atualização de setembro de 2026: **17,3%**. Esta página é uma explicação autoral de estudo e não substitui o programa oficial.

## Conceitos essenciais

Um evento registra uma atividade; um alerta indica que determinada condição foi detectada; um incidente envolve situação que requer avaliação e tratamento. Logs precisam de contexto temporal, entidades, origem e confiabilidade. SIEM agrega e analisa telemetria; EDR oferece visibilidade e ações sobre endpoints.

## Aplicação em segurança

Resposta envolve preparação, identificação, contenção, erradicação, recuperação e melhoria, com escopo e autoridade definidos. Preserve evidências e registre ações. Gestão de vulnerabilidades, ativos, patches e mudanças contribui para reduzir exposição.

## Contexto profissional e IA

Classificação orienta proteção e descarte de dados. Hash, criptografia e assinatura têm finalidades distintas. Segurança de aplicações inclui avaliação de vulnerabilidades e modelagem de ameaças. IA pode apoiar triagem, mas resultados automatizados precisam de validação humana e contexto.

## Exercício prático

Analise logs sintéticos de falhas de autenticação seguidas de sucesso. Identifique conta, origem, período, explicações legítimas e evidências adicionais antes de sugerir contenção.

Registre as decisões e as evidências em documento de laboratório. Não utilize dados reais de clientes ou ambientes sem autorização.

## Questão autoral comentada

**Muitas falhas de login seguidas de sucesso provam comprometimento?**

Não. São sinal para investigação; é preciso verificar contexto, origem, MFA, atividades posteriores e hipóteses legítimas.

## Checklist

- [ ] Consigo explicar os conceitos sem decorar frases.
- [ ] Consigo resolver o cenário e justificar cada decisão.
- [ ] Comparei este resumo com os objetivos oficiais do domínio.
- [ ] Revisei os erros e identifiquei temas para praticar.

## Fontes e continuidade

- [ISC2 CC: objetivos oficiais](https://www.isc2.org/certifications/cc/cc-certification-exam-outline)
- [Segurança da informação](../../04-Seguranca-da-Informacao/README.md)
- [Laboratórios práticos](../../12-Labs-Praticos/README.md)

[Princípios de segurança](01-Principios-de-Seguranca.md) · [Governança de segurança](02-Governanca.md) · [Identidade e controle de acesso](03-IAM.md) · [Redes e segurança de nuvem](04-Redes-e-Cloud.md)

## Ciclo de resposta a incidentes

| Etapa | Pergunta central |
| --- | --- |
| Preparação | Quem responde e com quais fontes? |
| Identificação | O que ocorreu e quais evidências existem? |
| Contenção | Como reduzir impacto preservando evidências? |
| Erradicação | A causa foi tratada? |
| Recuperação | O serviço voltou de forma segura? |
| Melhoria | Quais controles precisam mudar? |

SIEM reúne telemetria; EDR observa e protege endpoints; SOAR orquestra tarefas. Automação precisa de permissões, critérios e tratamento de falhas.

Classificação define proteção e manuseio; retenção define prazo; descarte encerra ciclo. Hash verifica integridade com referência; assinatura verifica origem e integridade; criptografia protege confidencialidade. Inventário e fim de suporte orientam atualização.

**Caso comentado:** alerta indica criação de conta administrativa. Verifique ator, alvo, host, horário, autorização e atividades posteriores. Event ID isolado não comprova comprometimento.
