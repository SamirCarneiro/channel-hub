# Linguagem e domínio do hub de canais

**Estado:** modelo proposto para orientar o desenvolvimento; os termos e regras serão validados pelas equipes.

## Contextos delimitados

- **Canais e Conversas:** configura conexões, recebe mensagens, organiza conversas e acompanha entregas. É o contexto da equipe deste repositório.
- **Aplicação consumidora:** recebe eventos, decide o que fazer e solicita envios. Pode ser um sistema comum ou uma plataforma de agentes.
- **Identidade e Autorização:** identifica pessoas e decide seus acessos aos recursos da aplicação. Pode pertencer à própria aplicação consumidora ou a outro serviço.

Teams e WhatsApp são sistemas externos conectados por adaptadores do contexto de Canais e Conversas. MCP, agentes e dados de negócio ficam fora desse contexto.

## Linguagem comum

### Canais e Conversas

- **Cliente (tenant)** — organização cuja configuração e conversas devem permanecer isoladas.
- **Canal** — meio de comunicação, como Microsoft Teams ou WhatsApp oficial.
- **Conexão** — configuração de um canal vinculada a um único cliente, com referência segura às credenciais.
- **Conversa** — contexto de troca de mensagens em uma conexão, identificado também pelo endereço usado pelo canal.
- **Mensagem** — conteúdo recebido ou solicitado para envio, associado a uma conversa e a identificadores de rastreamento.
- **Entrega** — acompanhamento de uma solicitação de envio e de seu estado conhecido.
- **Identidade externa** — identificadores e evidências de origem recebidos do canal, necessários para vincular uma pessoa à identidade da aplicação.
- **Escopo de conversa** — classificação e identificadores da conversa e, quando disponíveis, da thread e do workspace no canal.
- **Aplicação consumidora** — sistema autorizado a receber eventos e solicitar envios para os clientes associados.

### Identidade e Autorização

- **Identidade da pessoa** — conta reconhecida pela aplicação consumidora ou pelo serviço de identidade.
- **Permissão** — decisão sobre o que a pessoa pode fazer e acessar em um recurso específico.
- **Contexto de memória** — recorte de informações que a aplicação pode guardar e recuperar para uma conversa ou outro escopo, segundo sua política e permissões.

## Modelo tático inicial

| Elemento | Papel e regra principal |
|---|---|
| **Conexão** | Raiz que vincula canal e credenciais a um único cliente. Um cliente pode ter várias conexões. |
| **Conversa** | Raiz que vincula o endereço do canal à conexão e ao cliente. A conversa não muda de cliente ao receber uma mensagem. |
| **Mensagem** | Valor com conteúdo e identificadores; o histórico não precisa ser carregado inteiro com a conversa. |
| **Entrega** | Raiz que acompanha a solicitação e os estados conhecidos do envio; um resultado desconhecido exige reconciliação antes de reenvio. |
| **Identidade externa** | Valor contendo os identificadores disponíveis e sua origem; não equivale a uma permissão. |

São limites iniciais, não uma exigência de criar um serviço ou uma tabela por elemento. A equipe pode refiná-los ao validar os casos de uso e as garantias de persistência.

## Eventos e invariantes

- **MensagemRecebida:** informa uma mensagem normalizada e seu contexto de conexão e conversa à aplicação consumidora.
- **EntregaAtualizada:** informa uma mudança conhecida no estado de um envio, quando o canal fornecer essa informação.
- A conexão e o cliente são resolvidos a partir de configuração confiável e da origem validada; um identificador de cliente no conteúdo da mensagem não é prova de vínculo.
- Validar o webhook ou uma credencial do provedor não autentica automaticamente a pessoa. A aplicação resolve o vínculo e aplica a autorização por recurso.
- Eventos podem ser repetidos. A deduplicação precisa considerar a conexão, o canal e a identidade do evento; eventos distintos da mesma mensagem não devem ser descartados.
- O aceite de uma solicitação de envio não comprova a entrega ao destinatário. Os estados disponíveis dependem do canal.
- O escopo pode indicar conversa privada, grupo, canal ou tipo desconhecido; thread e workspace são opcionais e dependem do provedor. A existência de um workspace não concede acesso ao seu conteúdo.
- A aplicação mantém memória privada separada da memória de grupos, canais e workspaces; não reúne conversas entre clientes ou canais automaticamente. A memória de workspace contém apenas informações autorizadas para sua audiência; o conteúdo privado não é incluído automaticamente. Quando o escopo é desconhecido ou ambíguo, não compartilha nem consulta memória privilegiada até validá-lo.
- Memória compartilhada exige validação da identidade, da audiência atual e da permissão sobre o conteúdo e seu histórico em cada leitura ou escrita. Mudanças de membros exigem nova avaliação, inclusive sobre o acesso de novos membros ao histórico.

Os eventos de integração, suas versões e regras de transporte são detalhados no [contrato de integração](./contrato-integracao-canais.md). Consulte este glossário ao evoluir os demais documentos e o futuro repositório.
