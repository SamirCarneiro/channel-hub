# Repositório de canais: proposta de entrega

**Estado:** proposta para desenvolvimento; nenhuma biblioteca ou serviço foi implementado.

## Objetivo

Entregar um repositório Python que conecte aplicações ao **Microsoft Teams** e ao **WhatsApp pela API oficial**, atendendo vários clientes. O núcleo é agnóstico em relação ao canal, ao framework web, ao banco e à aplicação consumidora.

A entrega terá duas formas de uso: uma **biblioteca Python** instalável e um **serviço self-hosted** com API HTTP, utilizável por aplicações em outras linguagens. Sistemas com agentes, MCP e dados de negócio são exemplos de aplicações consumidoras; o núcleo não depende deles.

## Domínio e padrões

O contexto de **Canais e Conversas** é responsável por conexões, mensagens e entrega. Teams e WhatsApp são adaptadores desse contexto. Identidade corporativa, autorização e dados pertencem à aplicação consumidora.

| Conceito | Papel e limite |
|---|---|
| Conexão | Raiz que vincula um cliente a um canal configurado e às referências das credenciais; uma conexão pertence a um único cliente. |
| Conversa | Raiz identificada no escopo de uma conexão; associa o endereço externo ao cliente e ao canal corretos. |
| Mensagem | Conteúdo e metadados normalizados, associados a uma conversa; não pressupõe que todos os canais tenham os mesmos recursos. |
| Entrega | Raiz que acompanha uma solicitação de envio e seu estado, inclusive resultado desconhecido. |
| Identidade externa | Identificador e evidências disponíveis no canal; isoladamente não autenticam a pessoa nem concedem acesso. |

O núcleo e os casos de uso dependem de **portas** para canais, persistência e integração. Adaptadores implementam essas portas: é o padrão de arquitetura hexagonal. As capacidades suportadas, como texto e anexos, são declaradas por canal. O projeto não precisa criar um microsserviço por módulo.

| Padrão | Aplicação neste projeto |
|---|---|
| Adaptador e camada anticorrupção | Traduzir eventos e comandos dos provedores para a linguagem do domínio, preservando suas limitações. |
| Repositório | Persistir e recuperar os agregados necessários por uma porta, sem acoplar o domínio ao banco escolhido. |
| Eventos de domínio e integração | Registrar fatos do domínio e publicá-los em contratos versionados na fronteira com a aplicação consumidora. |
| Inbox e outbox | Registrar recebimentos e envios de forma durável, permitindo recuperação e tratamento de duplicações. |

Eventos como **MensagemRecebida** e **EntregaAtualizada** informam mudanças à aplicação consumidora. Contratos, nomes e regras de negócio devem usar o [vocabulário de domínio](./CONTEXT.md).

## Organização sugerida

```text
channel_hub/
  domain/          # modelo e regras de Canais e Conversas
  application/     # casos de uso e portas
  adapters/        # Teams, WhatsApp e persistência
  service/         # API HTTP e composição dos componentes
examples/          # aplicação consumidora simulada
tests/             # contratos, domínio e integração
```

A organização é uma proposta inicial: a biblioteca não importa a API HTTP, agentes ou MCP. A infraestrutura implementa as portas; para executar o serviço é necessário conectar uma implementação de persistência durável acordada entre as equipes.

## Entregas

- Biblioteca Python versionada, com núcleo, contratos e adaptadores de Teams e WhatsApp oficial.
- Serviço em container com API autenticada, usando a mesma biblioteca; documentação de configuração por cliente e referências seguras para credenciais.
- Porta e integração de persistência durável para inbox, outbox e estado de entrega; cache e broker são opcionais e não substituem persistência.
- Contrato versionado de recebimento e envio, testes e demonstração com uma aplicação consumidora simulada, sem agente de IA.
- Evidências separadas para testes simulados e homologação dos canais reais.

## Fronteiras entre equipes

A equipe de canais valida a origem conforme o protocolo do provedor, resolve o cliente pela conexão confiável e encaminha a mensagem com evidências da identidade externa. A aplicação consumidora autentica e vincula a pessoa, decide as permissões e cuida dos agentes, MCP e dados.

A API do serviço autentica a aplicação chamadora e autoriza seu acesso ao cliente e à conversa. Identificadores enviados em mensagens, cargos, números de telefone e IDs de canal não concedem acesso automaticamente.

O contrato informa o tipo de conversa — privada, grupo, canal ou desconhecida — e identificadores de conversa e, quando disponíveis, de thread e workspace, no escopo do cliente e da conexão. A aplicação consumidora gerencia sua própria memória e verifica a audiência e os participantes atuais a cada acesso; pertencer a um workspace não autoriza automaticamente a leitura. Memórias não são compartilhadas entre conversas, canais ou clientes por padrão. Escopo ausente ou ambíguo não autoriza leitura protegida. Slack ilustra um possível canal futuro, sem fazer parte da entrega inicial.

## Caminho de implementação

1. Alinhar o modelo, as portas e o [contrato de integração](./contrato-integracao-canais.md).
2. Criar núcleo, persistência e um adaptador falso; demonstrar entrada e resposta com consumidor simulado.
3. Desenvolver os adaptadores Teams e WhatsApp oficial sob os mesmos contratos, respeitando diferenças de cada canal.
4. Testar dois clientes, autenticação, isolamento de contextos privados e compartilhados, mudanças de participantes, escopo desconhecido, repetição, recuperação de falhas e envio com resultado desconhecido. Testar as decisões de memória com o consumidor simulado, sem implementá-las no hub.
5. Empacotar biblioteca e serviço; homologar o fluxo nos ambientes oficiais antes de produção.

[Arquitetura geral](./arquitetura-hub-conversacional-backend.md) · [Briefing](./briefing-equipe-canais.md) · [Containers](./plano-containers-hub-multicliente.md)
