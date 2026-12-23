# Briefing — equipe de canais

**Estado:** proposta para desenvolvimento; ainda não implementada.

## Objetivo

Entregar um componente próprio, self-hosted e multicliente que permita a qualquer aplicação integrar conversas pelo **Microsoft Teams** e pelo **WhatsApp por API oficial**. Um caso de uso é a conexão com agentes de IA, sem tornar agentes ou MCP dependências da solução.

```mermaid
flowchart LR
  T[Microsoft Teams] <--> H[Hub de canais]
  W[WhatsApp oficial] <--> H
  H <--> A[Aplicação consumidora]
  A -. caso de uso .-> M[Agentes, MCP e dados]
```

## Limite de domínio

O contexto **Canais e Conversas** é responsável por conexões, conversas, mensagens e entregas. O núcleo aplica as regras do domínio e usa portas para receber eventos, enviar mensagens e persistir estado. Os adaptadores traduzem essas portas para cada canal e infraestrutura.

| Equipe de canais | Aplicação consumidora / outra equipe |
|---|---|
| Biblioteca Python, adaptadores e serviço HTTP opcional. | Integração do produto e tratamento das mensagens. |
| Origem do evento, roteamento por conexão, persistência operacional e entrega. | Identidade corporativa e autorização de usuários, ferramentas e dados. |
| Contratos versionados, testes, documentação e imagem. | Agentes, MCP e dados de negócio, quando existirem. |

A conexão configurada e a origem validada permitem resolver o cliente de forma confiável; o cliente não é escolhido a partir de um campo arbitrário do evento. A validação da origem do canal não prova, por si só, a identidade da pessoa. A aplicação consumidora valida essa identidade e suas permissões conforme o caso de uso.

O hub informa o contexto da conversa — privada, grupo, canal ou desconhecida — e, quando disponíveis, identificadores de thread e workspace, sempre no escopo do cliente e da conexão. Slack é um exemplo de canal futuro; os recursos variam entre provedores. A memória pertence à aplicação consumidora: ela deve verificar identidade, participantes e audiência atuais antes de ler ou compartilhar conteúdo. Um workspace, por si só, não concede acesso; não há compartilhamento automático entre conversas ou clientes.

## Entregáveis

- **Biblioteca Python versionada**, incorporável por aplicações Python, com núcleo independente de canais, banco, framework web e IA.
- **Adaptadores Teams e WhatsApp oficial**, que expõem capacidades e limitações específicas por canal.
- **Serviço self-hosted com API HTTP autenticada**, utilizando a biblioteca para integração com aplicações de outras linguagens.
- **Portas de persistência e mensageria**, com uma implementação de referência durável para inbox e outbox; cache e broker são opcionais.
- **Documentação, testes de contrato e demonstração** com uma aplicação consumidora simulada, sem exigir a plataforma de agentes.

## Critérios de aceite

1. Receber e responder pelo canal de origem na biblioteca e no serviço HTTP, sem depender de agentes ou MCP.
2. Isolar dois clientes e rejeitar conexão desconhecida, origem inválida e tentativa de acesso entre clientes.
3. Confirmar o recebimento após a persistência durável e deduplicar eventos de entrada. A entrega ao consumidor é pelo menos uma vez; ele também deve ser idempotente.
4. Distinguir envio aceito, confirmação de entrega quando disponível, falha e resultado desconhecido; resultados incertos devem ser reconciliados quando possível antes de decidir pelo reenvio.
5. Demonstrar diferenças de capacidades dos canais, versionamento de biblioteca e contratos e testes com falha e recuperação.
6. Separar testes simulados da homologação em contas reais autorizadas do Teams e WhatsApp.
7. Verificar o contrato de escopo em conversas privadas, grupos, canais e threads suportados; no consumidor simulado, negar acesso sem contexto suficiente e testar mudanças de participantes e tentativas de reutilizar memória entre conversas.

## Caminho de entrega

1. Acordar linguagem do domínio, contratos, resolução de cliente, identidade e persistência.
2. Desenvolver o núcleo e um adaptador simulado; depois implementar Teams e WhatsApp.
3. Publicar biblioteca e imagem, integrar a aplicação de demonstração e validar isolamento e recuperação.
4. Conectar a plataforma real e homologar os canais em ambiente autorizado.

[Arquitetura geral](./arquitetura-hub-conversacional-backend.md) · [Plano do repositório](./plano-repositorio-canais-teams-whatsapp.md) · [Contrato de integração](./contrato-integracao-canais.md) · [Plano de containers](./plano-containers-hub-multicliente.md)
