# Hub de canais — documentação de proposta

Proposta para uma biblioteca Python e um serviço self-hosted de canais, utilizáveis por diferentes aplicações. Os primeiros canais são Microsoft Teams e WhatsApp pela API oficial. Nada foi implementado nesta entrega.

O domínio de canais é independente de agentes, MCP e dados de negócio. A biblioteca pode ser incorporada em Python; o serviço expõe um contrato de integração para aplicações em outras linguagens.

O hub informa o contexto da conversa para que a aplicação consumidora possa separar memória e controlar acessos. O armazenamento de memória e as regras de autorização pertencem à aplicação consumidora.

## Documentos

1. [Arquitetura e limites entre equipes](./arquitetura-hub-conversacional-backend.md)
2. [Linguagem e modelo de domínio](./CONTEXT.md)
3. [Plano do repositório e padrões](./plano-repositorio-canais-teams-whatsapp.md)
4. [Contrato de integração](./contrato-integracao-canais.md)
5. [Plano de containers](./plano-containers-hub-multicliente.md)
6. [Briefing para a equipe de canais](./briefing-equipe-canais.md)

Os contratos e a infraestrutura são pontos de partida para alinhamento e validação entre as equipes.
