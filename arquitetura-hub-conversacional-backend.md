# Arquitetura do hub de canais

**Situação:** proposta para alinhamento entre equipes; ainda não implementada.

## Objetivo

Criar um hub próprio, multicliente e self-hosted para enviar e receber mensagens pelo **Microsoft Teams** e pelo **WhatsApp via API oficial**. A stack principal é Python. O mesmo núcleo deve atender projetos com agentes de IA e aplicações sem IA.

A entrega terá uma **biblioteca Python reutilizável** e um **serviço com API**, utilizável também por aplicações em outras linguagens. Teams e WhatsApp continuam sendo serviços externos ao ambiente self-hosted.

## Visão geral

```mermaid
flowchart LR
    T["Microsoft Teams"] <--> H["Hub de canais<br/>biblioteca ou serviço"]
    W["WhatsApp oficial"] <--> H
    H <-->|"Mensagens e respostas"| C["Aplicação consumidora<br/>agente ou outro sistema"]
    C <--> I["Identidade e autorização"]
    C <--> D["MCP, dados ou outras integrações"]
```

[Ver diagrama em imagem](./arquitetura-canais.png)

O hub recebe mensagens, as entrega à aplicação consumidora e encaminha as respostas ao canal de origem. A aplicação pode consultar dados e MCP; essas integrações não são necessárias para usar a biblioteca de canais.

## Limites de domínio

O desenho aplica DDD para deixar explícito quem é responsável por cada regra:

| Contexto delimitado | Responsabilidade | Equipe |
|---|---|---|
| **Canais e Conversas** | Conexões, conversas, mensagens, entrega e particularidades dos canais. | Equipe de canais. |
| **Aplicação consumidora** | Decide o que fazer com a mensagem e produz a resposta; pode conter agentes, memória, MCP e regras de negócio. | Equipe consumidora. |
| **Identidade e Autorização** | Vincula a pessoa ao usuário empresarial e determina o acesso a ferramentas e dados. | Plataforma ou aplicação consumidora. |

Os adaptadores Teams e WhatsApp traduzem seus protocolos para o mesmo domínio de canais; não são, por si só, contextos separados. Os limites acima são de responsabilidade e não obrigam a criação de um microsserviço para cada contexto.

## Modelo inicial de Canais e Conversas

| Conceito | Regra principal |
|---|---|
| **Cliente / tenant** | Organização isolada que utiliza o hub. |
| **Conexão** | Configuração de um canal vinculada a um cliente; guarda referência ao segredo, não o segredo no evento. |
| **Conversa** | Destino associado a uma conexão e ao identificador do canal. Deve permanecer no mesmo cliente e conexão. |
| **Mensagem** | Conteúdo e metadados identificados, recebidos ou enviados em uma conversa. |
| **Identidade externa** | Identificador e evidências que o canal fornece sobre o remetente; precisam ser vinculados à pessoa pela plataforma. |
| **Escopo de conversa** | Tipo de conversa e identificadores de thread ou workspace, quando disponíveis no canal. |
| **Entrega** | Acompanhamento do envio e de seu resultado. Aceite pelo provedor não significa entrega ao destinatário. |

Conexão e Conversa são agregados candidatos: protegem suas próprias regras e referenciam outros objetos por identificadores. A conversa não precisa carregar todo o histórico de mensagens em memória. Eventos como `MensagemRecebida` e `EntregaAtualizada` são traduzidos para contratos versionados ao atravessar o limite do contexto. O modelo é inicial e deve ser refinado com as equipes durante a definição do contrato.

## Módulos e dependências

```mermaid
flowchart LR
    T["Adaptador Teams"] <--> A["Aplicação<br/>casos de uso"]
    W["Adaptador WhatsApp"] <--> A
    A <--> N["Domínio<br/>conexão · conversa · mensagem"]
    A <--> P["Portas de integração"]
    P <--> C["Aplicação consumidora"]
    P <--> S["Persistência durável"]
    P -.-> K["Cache opcional"]
```

Na arquitetura hexagonal, o domínio expressa as regras do hub; os casos de uso coordenam recebimento e envio; as portas descrevem as operações necessárias; e os adaptadores implementam comunicação com canais, armazenamento e aplicação consumidora. O domínio não importa SDKs dos canais, framework web, banco ou runtime de IA.

Os módulos compõem a biblioteca e o serviço; não exigem um container para cada caixa. A persistência precisa ser acordada entre equipes. Cache é temporário e não substitui persistência, autenticação ou autorização.

## Fluxo e segurança

1. O adaptador valida a origem conforme o canal e resolve o cliente pela conexão cadastrada e confiável. Um campo `tenant` vindo da mensagem, sozinho, não define o cliente.
2. O hub normaliza e persiste a mensagem antes de confirmar o recebimento, conforme o contrato do provedor, e a encaminha à aplicação consumidora por integração autenticada.
3. A plataforma vincula as evidências de identidade ao usuário, exige autenticação adicional quando necessário e autoriza cada acesso a ferramentas e dados. Autenticar o webhook ou conhecer um número de telefone não autentica, por si só, a pessoa.
4. A aplicação envia a resposta ao hub; o hub verifica a conexão e o destino dentro do cliente, entrega ao canal e acompanha o resultado. Retentativas consideram duplicação e resultado desconhecido.

Uma diretora pode consultar as unidades autorizadas para ela; uma supervisora, as linhas sob sua responsabilidade. Cargo, telefone ou identificador do canal não concedem acesso automaticamente. A audiência da conversa também precisa ser considerada antes de enviar dados pessoais.

## Contextos de memória

O hub informa o tipo e os identificadores disponíveis da conversa. A aplicação consumidora decide se usa memória e mantém os contextos separados por cliente, conexão e conversa; quando houver thread, ela recebe um contexto próprio por padrão. Uma conversa privada não compartilha automaticamente informações com grupos, canais ou workspaces, e nenhuma memória é reunida entre clientes ou canais por padrão.

Grupos, canais e workspaces podem ter memórias compartilhadas conforme a política da aplicação. A memória do workspace contém apenas conteúdo autorizado para sua audiência; conversas privadas não são incluídas automaticamente. O acesso exige validar a pessoa, a audiência atual e a permissão sobre o conteúdo e seu histórico em cada leitura e escrita. A inclusão ou remoção de membros exige nova avaliação. Um workspace é um agrupador, não uma permissão de acesso. Quando o escopo não estiver disponível ou for ambíguo, a aplicação não compartilha nem consulta memória privilegiada até validá-lo.

A aplicação só registra memória durável conforme a política configurada e o consentimento, quando aplicável. O hub não exige nem implementa memória de agentes. Slack ilustra esses tipos de escopo como um possível canal futuro; a primeira entrega continua limitada a Teams e WhatsApp oficial, sem presumir que os canais ofereçam os mesmos recursos.

## Caminho a seguir

1. Acordar o vocabulário, os contratos de mensagens, identidade, cliente e persistência entre as equipes.
2. Desenvolver o núcleo e adaptadores simulados, incluindo uso como biblioteca e como serviço.
3. Implementar Teams e WhatsApp oficial sob as mesmas portas e validar suas capacidades específicas.
4. Integrar uma aplicação consumidora e testar isolamento de clientes e contextos, mudanças de membros, autorização, repetição e falhas de entrega.
5. Homologar com contas reais de teste antes da produção.

## Documentos relacionados

- [Briefing da equipe de canais](./briefing-equipe-canais.md)
- [Linguagem e domínio](./CONTEXT.md)
- [Plano do repositório de canais](./plano-repositorio-canais-teams-whatsapp.md)
- [Contrato de integração](./contrato-integracao-canais.md)
- [Plano de containers](./plano-containers-hub-multicliente.md)

O [ChannelGate](https://github.com/makeitfutureDev/channelgate) é uma referência de arquitetura. Sua [licença](https://github.com/makeitfutureDev/channelgate/blob/3114d68791f6fab684035f0f148e4ce285f7c82f/LICENSE.md) restringe SaaS pago e operação compartilhada entre clientes sem acordo escrito.
