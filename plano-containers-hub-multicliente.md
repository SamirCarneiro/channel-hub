# Plano de containers — hub de canais

**Estado:** proposta para ambiente self-hosted; nada foi implantado.

O contexto **Canais e Conversas** pode ser usado diretamente como biblioteca Python. Quando a integração precisar de HTTP ou de execução independente, o serviço utiliza essa mesma biblioteca. Seus módulos DDD e adaptadores não precisam de containers individuais.

## Disposição proposta

```mermaid
flowchart LR
    T[Microsoft Teams] -->|Eventos| B[Borda HTTPS]
    WA[WhatsApp oficial] -->|Eventos| B
    B --> API[Serviço de canais]
    APP[Aplicação consumidora] -->|Solicitação de envio| API
    API --> P[Persistência durável]
    P <--> W[Processador de eventos]
    W -->|MensagemRecebida e EntregaAtualizada| APP
    W -->|Envio| T
    W -->|Envio| WA
```

O processador pode executar junto do serviço ou em outro processo a partir da mesma imagem, conforme a necessidade operacional. A aplicação consumidora pode ser um sistema comum ou uma plataforma de agentes; Teams e Meta continuam externos ao ambiente self-hosted.

## Componentes

| Componente | Papel | Necessidade |
|---|---|---|
| Serviço de canais | API HTTP, recepção dos canais e uso da biblioteca Python. | Imagem entregue pela equipe. |
| Processador de eventos | Encaminha eventos e realiza envios pendentes. | Pode compartilhar imagem e processo com a API ou ser separado para escala e recuperação. |
| Persistência durável | Mantém inbox, outbox e estado operacional dos clientes e conversas. | Obrigatória para a entrega durável; PostgreSQL é uma opção de referência ou pode ser fornecido pela infraestrutura existente. |
| Borda HTTPS | Publica os endpoints necessários e protege o tráfego. | Pode ser compartilhada com a infraestrutura existente. |
| Cache e broker | Otimizam acesso e distribuição de trabalho. | Opcionais; não substituem a persistência durável. |
| Painel | Configuração e acompanhamento operacional. | Opcional, integrado ao produto quando fizer sentido. |

A biblioteca define as portas de infraestrutura e não exige PostgreSQL, um cache ou um broker específico. Os dados de negócio, agentes e MCP pertencem à aplicação consumidora.

## Fluxo e segurança

1. O adaptador valida a origem segundo o canal e resolve a **Conexão** e seu **Cliente** por mapeamento confiável. Não usa um `tenant_id` arbitrário do payload como autorização.
2. O serviço registra o evento na inbox antes de confirmar seu recebimento ao canal. A publicação ao consumidor é pelo menos uma vez; ambos os lados devem tratar duplicações.
3. A aplicação consumidora recebe **MensagemRecebida** e a evidência de identidade externa. Quando necessário, ela autentica a pessoa e aplica permissões; sem identidade suficiente, não autoriza acesso protegido. Validar o webhook não comprova sozinho a identidade humana.
4. A solicitação de envio é registrada na outbox antes da tentativa no canal. O serviço informa a evolução por **EntregaAtualizada**; aceite pelo provedor não é confirmação de entrega, que depende do canal. Resultado desconhecido deve ser reconciliado quando possível antes da decisão de reenvio.

As integrações entre serviços são autenticadas. Segredos por conexão são mantidos em armazenamento apropriado e não devem aparecer nos eventos ou logs. Cache temporário não substitui histórico, deduplicação durável ou autorização.

## Caminho de entrega

1. Definir contratos de eventos, autenticação, identidade, cliente e persistência com a equipe consumidora.
2. Entregar biblioteca, adaptadores, imagem, documentação e demonstração com aplicação simulada.
3. Testar dois clientes, eventos repetidos, falhas e recuperação; em seguida homologar com contas reais autorizadas dos dois canais.
4. Definir a infraestrutura de produção e acompanhar saúde e processamento dos serviços.

[Briefing da equipe](./briefing-equipe-canais.md) · [Plano do repositório](./plano-repositorio-canais-teams-whatsapp.md) · [Contrato de integração](./contrato-integracao-canais.md)
