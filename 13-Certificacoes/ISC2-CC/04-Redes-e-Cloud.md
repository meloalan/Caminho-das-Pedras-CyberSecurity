# ISC2 CC — Redes e segurança de nuvem

[← Guia ISC2 CC](../ISC2-CC.md) · [Catálogo](../README.md)

Peso médio do domínio na atualização de setembro de 2026: **21,3%**. Esta página é uma explicação autoral de estudo e não substitui o programa oficial.

## Conceitos essenciais

OSI e TCP/IP organizam funções de comunicação. IP fornece endereçamento e roteamento; TCP oferece transporte orientado à conexão; UDP não garante entrega. DNS resolve nomes; HTTPS protege HTTP por TLS quando corretamente configurado.

## Aplicação em segurança

Firewalls aplicam políticas de tráfego; IDS alerta sobre atividade suspeita; IPS pode bloquear conforme implementação. Segmentação reduz caminhos de acesso e impacto potencial. VPN protege comunicação por túnel, mas não substitui autorização de recursos.

## Contexto profissional e IA

Em IaaS, PaaS e SaaS, a divisão de responsabilidades muda. Identidade, configuração, dados e exposição continuam exigindo atenção do cliente. Zero Trust verifica acesso explicitamente e limita privilégios. Fluxos de dados e APIs de IA também devem ser protegidos.

## Exercício prático

Desenhe uma rede fictícia com estação, servidor e zona administrativa. Liste fluxos autorizados e diferencie regras de rede, autenticação de aplicação e criptografia em trânsito.

Registre as decisões e as evidências em documento de laboratório. Não utilize dados reais de clientes ou ambientes sem autorização.

## Questão autoral comentada

**Usar SaaS elimina a responsabilidade do cliente sobre usuários e dados?**

Não. A divisão depende do serviço, mas o cliente continua responsável por decisões de acesso e uso de seus dados.

## Checklist

- [ ] Consigo explicar os conceitos sem decorar frases.
- [ ] Consigo resolver o cenário e justificar cada decisão.
- [ ] Comparei este resumo com os objetivos oficiais do domínio.
- [ ] Revisei os erros e identifiquei temas para praticar.

## Fontes e continuidade

- [ISC2 CC — objetivos oficiais](https://www.isc2.org/certifications/cc/cc-certification-exam-outline)
- [Segurança da informação](../../04-Seguranca-da-Informacao/README.md)
- [Laboratórios práticos](../../12-Labs-Praticos/README.md)

[Princípios de segurança](01-Principios-de-Seguranca.md) · [Governança de segurança](02-Governanca.md) · [Identidade e controle de acesso](03-IAM.md) · [Operações de segurança e resposta a incidentes](05-Operacoes-e-Incidentes.md)
