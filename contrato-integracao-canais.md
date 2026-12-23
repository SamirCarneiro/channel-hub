# Contrato de integração dos canais

**Estado:** proposta inicial a ser acordada entre as equipes; os exemplos não representam uma API implementada.

## Objetivo e fronteiras

O hub recebe mensagens de Teams e WhatsApp oficial e as disponibiliza a qualquer aplicação consumidora autorizada. A aplicação solicita o envio de respostas pelo hub. A integração pode usar a biblioteca Python ou HTTP autenticado; não exige agentes, MCP ou um framework de IA.

| Responsabilidade | Canais | Aplicação consumidora |
|---|---|---|
| Canal e cliente | Validar a origem pelo mecanismo oficial e associar a conexão ao cliente cadastrado. | Autenticar-se no hub e usar apenas clientes e conversas autorizados. |
| Pessoa e acesso | Encaminhar a identidade externa e as evidências disponíveis. | Autenticar e vincular a pessoa; aplicar autorização aos recursos e dados. |
| Mensagens | Persistir, encaminhar e acompanhar entregas. | Processar eventos de modo idempotente e decidir a resposta. |
| Contexto | Informar o escopo da conversa conforme o canal permitir. | Controlar memória, audiência e permissões por escopo, caso utilize memória. |

A autenticação do webhook prova a origem conforme o protocolo do provedor, não a identidade corporativa da pessoa. A conexão, resolvida por configuração confiável e sinais validados do provedor, identifica o cliente. Um tenant informado no payload não determina o cliente; roteamentos desconhecidos ou ambíguos devem ser recusados.

## Recebimento

Fluxo proposto: **provedor → adaptador → validação e vínculo de conexão → inbox durável → evento normalizado → aplicação consumidora**.

No serviço HTTP, o hub entrega o evento a um callback previamente configurado e autenticado. O consumidor responde com sucesso somente após processar ou registrar o evento de forma durável, conforme acordado. Ao repetir a entrega, o hub preserva o mesmo `event_id`. A biblioteca oferece a mesma semântica por interfaces Python.

Exemplo sintético de **MensagemRecebida**:

```json
{
  "schema_version": "1.0",
  "type": "MensagemRecebida",
  "event_id": "evt-001",
  "occurred_at": "2026-12-23T15:00:00Z",
  "tenant_id": "cliente-01",
  "channel": "teams",
  "connection_id": "conexao-01",
  "conversation_id": "conversa-01",
  "conversation_context": {
    "type": "private",
    "workspace_id": null,
    "thread_id": null
  },
  "provider_event_id": "atividade-001",
  "sender": {"external_id": "usuario-canal-01"},
  "content": {"type": "text", "text": "Olá"},
  "correlation_id": "correlacao-01"
}
```

O destinatário da mensagem recebida é a **conversa** na conexão indicada. Identificadores externos têm escopo do canal e da conexão; o consumidor não deve tratá-los como identidade empresarial autenticada. O evento não contém tokens, credenciais nem segredos.

`conversation_context.type` é `private`, `group`, `channel` ou `unknown`. `workspace_id` e `thread_id` são identificadores opacos opcionais, preenchidos apenas quando disponíveis. A combinação de cliente, conexão e conversa delimita o contexto; quando há thread, ela identifica um recorte adicional separado por padrão. Para memória privada, o consumidor também vincula a pessoa autenticada à conversa. A aplicação não deve tratar esses campos como comprovação de identidade, associação atual ao grupo ou autorização.

A aplicação pode definir memória para conversa, grupo, canal, thread ou workspace segundo as capacidades efetivas do provedor. Cada escopo é separado por padrão; compartilhar conteúdo entre eles exige política explícita e autorização. A memória do workspace contém apenas informações autorizadas para sua audiência; mensagens privadas não são incluídas automaticamente. O workspace é um agrupador e não concede acesso automático ao histórico. Se o escopo estiver ausente ou ambíguo, a aplicação não compartilha nem consulta memória privilegiada até validá-lo. Leituras e escritas em memória compartilhada requerem validar a pessoa, a audiência atual e a permissão sobre o conteúdo e seu histórico, inclusive após mudanças de membros. O armazenamento durável da memória depende de política configurada e, quando aplicável, consentimento. O hub não precisa implementar memória.

O serviço valida e registra duravelmente o evento antes de confirmar seu recebimento ao provedor, conforme o protocolo aplicável. Verificações iniciais e desafios de webhook seguem regras próprias do provedor.

## Envio

Uma opção de API é **POST /v1/messages**. A aplicação envia uma solicitação para uma conversa cadastrada e autorizada:

```json
{
  "schema_version": "1.0",
  "command_id": "cmd-001",
  "tenant_id": "cliente-01",
  "channel": "teams",
  "connection_id": "conexao-01",
  "conversation_id": "conversa-01",
  "thread_id": null,
  "content": {"type": "text", "text": "Olá!"},
  "correlation_id": "correlacao-01"
}
```

O serviço autentica o chamador e verifica se ele pode operar no cliente informado. Em seguida, valida se canal, conexão e conversa pertencem ao mesmo cliente e resolve o destinatário pelo endereço confiável associado à conversa. Quando a resposta for destinada a uma thread suportada, o comando informa o `thread_id` recebido; o serviço valida sua associação com a conversa antes de enviar. Para iniciar uma conversa, o endereço precisa ser previamente cadastrado e autorizado segundo as regras do canal.

O aceite da API significa que a solicitação foi registrada, não que o provedor aceitou ou entregou a mensagem. Uma resposta proposta para `POST /v1/messages` é `202 Accepted`, com o identificador da **Entrega**:

```json
{
  "delivery_id": "entrega-01",
  "command_id": "cmd-001",
  "status": "enfileirada"
}
```

A entrega pode ser consultada pela aplicação autorizada; mudanças podem ser comunicadas por **EntregaAtualizada**. Uma repetição idempotente retorna a mesma entrega. A confirmação de entrega depende do que cada provedor informa.

## Confiabilidade e segurança

- O inbox deduplica eventos usando a identidade nativa e o escopo apropriado de conexão, canal e tipo de evento; quando a origem não fornecer um identificador estável, a estratégia específica deve ser definida e testada.
- O processamento é **pelo menos uma vez**: o hub mantém e reprocessa falhas de entrega ao consumidor, e a aplicação deduplica por cliente e ID do evento. Falhas esgotadas permanecem visíveis para recuperação; o sistema não promete entrega exatamente uma vez.
- O outbox persiste solicitações antes do envio. O comando usa ID de idempotência por cliente; repetir o mesmo ID com conteúdo diferente deve ser rejeitado.
- Uma falha após a tentativa de envio pode deixar o resultado **desconhecido**. Consultar estado ou reconciliar quando possível; não reenviar cegamente, pois isso pode duplicar a mensagem.
- Credenciais do provedor são associadas à conexão por referência segura, sem segredos nos eventos, exemplos ou logs. O serviço valida cada integração conforme as regras oficiais do canal e autentica as chamadas entre aplicações.

## Acordos e testes de aceitação

Antes da implementação, as equipes fecham os schemas, regras de compatibilidade de versão, autenticação, timeouts, tratamento de erro e retenção de dados. O contrato mínimo deve ser testado com:

1. Dois clientes e conexões com tentativas de acesso cruzado negadas.
2. Eventos repetidos, retomada após falha e consumidor indisponível.
3. Envio duplicado com a mesma chave e resultado desconhecido do provedor.
4. Identidade externa sem vínculo autenticado e recurso não autorizado.
5. Escopos privado, grupo, canal, thread e workspace quando suportados: isolamento, campo desconhecido e mudança de membros sem acesso indevido ao histórico.
6. Um consumidor simulado que recebe, responde e acompanha entrega; depois, homologação nos canais reais.

[Plano do repositório](./plano-repositorio-canais-teams-whatsapp.md) · [Vocabulário](./CONTEXT.md)
