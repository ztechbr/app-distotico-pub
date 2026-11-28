# MeshTalk | Software Design Document / Spec-Driven Development

## 1. Mandato para Claude Code
Implementar um aplicativo Android nativo, Kotlin e Jetpack Compose, que funcione sem internet, Wi-Fi, servidor, conta ou serviços Google. Usar BLE GATT para comunicação P2P e uma malha oportunista na camada de aplicação. Não declarar INTERNET no manifesto final. Não confundir com interoperabilidade Bluetooth Mesh SIG. Entregar código compilável, testes, documentação, APK debug quando o ambiente permitir. Não simular sucesso de hardware.

## 2. Escopo
P0: identidade local pseudônima, descoberta opt-in, chat privado, sala pública local, histórico, relay opt-in, deduplicação, bloqueio, log técnico e status BLE. P1: store-and-forward persistente, topologia lógica, execução com tela desligada quando permitida, inventário de mensagens. P2: salas privadas, anexos pequenos. Fora do MVP: iOS, áudio ao vivo, internet, geolocalização e promessa de comunicação de emergência garantida.

## 3. Stack e arquitetura
Kotlin, Compose Material 3, MVVM/UDF, Coroutines/Flow, Hilt, Room, DataStore, Kotlinx Serialization CBOR, Gradle Kotlin DSL, JUnit, MockK, Turbine. minSdk 31 por decisão inicial; escolher compileSdk/targetSdk estáveis instalados e versões compatíveis, fixar no version catalog. Clean Architecture: domain Kotlin puro; data implementa repositórios; presentation depende de use cases; transport Android isolado; mesh engine independente de rádio.

```mermaid
flowchart TD
 UI[Compose] --> VM[ViewModel]
 VM --> UC[Use Cases]
 UC --> R[Repository Interfaces]
 R --> D[Data Implementations]
 D --> DB[Room]
 D --> M[Mesh Engine]
 M --> C[Crypto]
 M --> T[Transport Interface]
 T --> B[BLE GATT Scanner Advertiser Client Server]
```

## 4. Estrutura
```text
app/                 # DI, activity, service, navigation
core/domain/         # modelos e interfaces Kotlin puro
core/protocol/       # codecs, framing, routing, validation
core/crypto/         # adaptador de biblioteca consolidada
core/transport/      # interfaces e transporte fake para testes
core/ble/            # Android BLE APIs
core/database/       # Room, DAO, migrations
feature/discovery/   # radar e lista
feature/chat/        # privado e público
feature/topology/    # grafo lógico
feature/settings/    # privacidade, identidade, relay
feature/diagnostics/ # log local
```

## 5. Transporte BLE
Anunciar UUID de serviço fixo e descobrir por ScanFilter. Não anunciar nome, endereço permanente ou conteúdo de mensagem. No advertising legado, caber em 31 bytes incluindo overhead; usar somente UUID se necessário. Verificar suporte BLE, advertiser e capacidade de central/peripheral; informar degradação. Abrir GATT server com RX (write with response), TX (notify/indicate com CCCD) e control; UUIDs próprios fixos documentados. Cliente descobre serviços, habilita CCCD, negocia MTU quando possível e usa MTU efetivamente reportado. Serializar operações GATT por conexão com timeout; não assumir simultaneidade. Gerenciar colisões de conexão por seleção determinística de papel após handshake e backoff. Limitar conexões simultâneas inicialmente a 2, configurável. Scans filtrados com janelas adaptativas; evitar start/stop excessivo. Fechar GATT e liberar recursos ao parar.

Frame binário: version u8, flags u8, transferId u32, fragmentIndex u16, fragmentCount u16, totalLength u32, payload. Big endian. Cabeçalho 14 bytes; payload <= negotiated ATT_MTU - 3 - 14; suportar MTU 23, rejeitar limites inválidos. Reassemblar por peer e transferId, validar consistência, prazo de 30s e tamanho máximo de pacote 8192 bytes. Limitar buffers por peer e globalmente. Texto máximo inicial 1024 bytes UTF-8. ACK de transporte após persistência da mensagem completa; ACK final assinado pelo destinatário. Retry idempotente. Nunca registrar conteúdo privado ou chaves em logs.

## 6. Protocolo MTP/1
Tipos: HELLO, HELLO_ACK, PEER_INFO, DIRECT_MESSAGE, BROADCAST_MESSAGE, DELIVERY_ACK, INVENTORY, MESSAGE_REQUEST, HEARTBEAT, TOPOLOGY_UPDATE, ROOM_ANNOUNCEMENT, TRANSPORT_ACK. Negociar versão e capacidades. Envelope imutável: version, messageId UUID aleatório, type, senderId, recipientId?, roomId?, createdAt, expiresAt, maxHops, ciphertext/payload, nonce?, cryptoSuite, signature. Header de relay separado: remainingHops. Assinar representação binária determinística dos campos imutáveis; validar antes de persistir. Não confiar no relógio remoto; limitar retenção local a partir da primeira recepção e tolerar pequeno desvio de relógio.

Controlled flooding: validar schema e assinatura; inserir dedup e pacote em transação; se destinatário, entregar uma vez e emitir ACK; se broadcast, apresentar se sala aceita; se relay habilitado e orçamento de saltos/validade permitir, encaminhar a peers elegíveis excluindo remetente imediato. Limite inicial 5 saltos, expiração 24h, jitter 100-500ms, retry exponencial com limite. TTL mutável não impede relay malicioso de resetá-lo; quotas e dedup mitigam, não garantem limite contra adversário. ACKs também têm dedup e TTL. Inventário paginado e limitado de IDs pendentes, seguido de solicitações dos IDs ausentes; não expor plaintext nem histórico completo. Store-and-forward: A entrega a B; B desloca-se e entrega a C posteriormente. Não requer caminho simultâneo.

## 7. Segurança
Identidade por chave de assinatura Ed25519 e fingerprint SHA-256; acordo de chaves X25519 e HKDF-SHA256, AEAD AES-GCM ou ChaCha20-Poly1305 via biblioteca consolidada compatível. Não implementar primitivas. Preferir protocolo/biblioteca de envelope auditado; documentar suite e vetores de teste. Autenticar vínculo entre chaves de assinatura e acordo; TOFU com alerta de mudança de chave e verificação QR/fingerprint opcional. Assinar metadados imutáveis e usar AAD vinculando destinatário e ID; nonce único segundo contrato da biblioteca. Proteger material de chave por Keystore ou chave de wrapping no Keystore quando algoritmo não suportado diretamente. Criptografar armazenamento sensível; Room sozinho não criptografa. Desativar backup de dados sensíveis. Não alegar forward secrecy sem protocolo que a implemente. Relay guarda ciphertext de terceiros. Mensagem pública é legível. Metadados e RSSI não garantem anonimato. Bloqueio, mute, aceitar conversas privadas, relay opt-in, quotas por peer, limites de parsing, cache de dedup persistente. Não incluir telemetria.

## 8. Android
Permissões runtime BLUETOOTH_SCAN, BLUETOOTH_CONNECT, BLUETOOTH_ADVERTISE; usar neverForLocation apenas se não derivar localização física, documentar filtragem possível. POST_NOTIFICATIONS API 33+ para experiência de notificação. FOREGROUND_SERVICE e FOREGROUND_SERVICE_CONNECTED_DEVICE; service type connectedDevice. Iniciar por ação explícita em tela visível; notificação persistente com parar. Não usar serviço oculto ou contornar restrições do SO. Modo avião com Bluetooth reativado manualmente. Lidar com permissão negada/revogada, Bluetooth desligado, encerramento pelo usuário, restrições OEM e falta de advertiser. Não prometer execução contínua. Verificar manifesto mesclado sem INTERNET.

## 9. Persistência
Room tabelas: identity (referências a chaves, alias); peers (id, publicKeys, trustState, lastSeen, rssi); conversations (id, kind, title); messages (id PK, conversationId, senderId, encryptedBody, createdAt, status); relay_queue (messageId PK, envelope, remainingHops, expiresAt, retryAt); peer_delivery (messageId, peerId PK composto, state); seen_packets (id PK, expiresAt); topology_edges (sourceId, targetId, reportedAt, confidence); blocked_peers; diagnostic_events. Índices em expiração, retry e conversa/data. Transações de dedup e entrega. Limpeza periódica, quotas de disco, retenção configurável. Estados QUEUED, SENDING, RELAYED, DELIVERED, EXPIRED, FAILED; RELAYED não implica entregue.

## 10. Contratos Kotlin
```kotlin
interface MeshTransport {
    val events: kotlinx.coroutines.flow.Flow<TransportEvent>
    suspend fun start()
    suspend fun stop()
    suspend fun send(peer: PeerHandle, bytes: ByteArray)
}
interface MeshRepository {
    fun observePeers(): kotlinx.coroutines.flow.Flow<List<Peer>>
    fun observeMessages(conversationId: String): kotlinx.coroutines.flow.Flow<List<Message>>
    suspend fun sendMessage(conversationId: String, text: String): String
    suspend fun setRelayEnabled(enabled: Boolean)
}
```
Definir tipos referenciados no domínio. Erros tipados; lifecycle estruturado; nenhuma operação de IO na main thread.

## 11. UX
Dark theme verde terminal, Material 3, tipografia legível, contraste acessível. Onboarding: pseudônimo, consentimento, permissões, botão ativar rede. Radar: nós próximos por faixas RSSI, lista, estado BLE; não representar direção real nem distância exata. Chat: salas públicas, mensagens privadas, indicadores de confiança, status e hops observados. Topologia: grafo conhecido parcial, arestas diretas e reportadas, idade dos dados; não inventar conexões. Settings: visibilidade, relay, retenção, bloqueios, fingerprint, apagar dados. Terminal: eventos, filtros, exportação manual de log redigido. Idiomas PT-BR e EN. Offline banner e status de rede.

## 12. Testes e critérios de aceite
- Dois aparelhos físicos em modo avião com BLE ligado: descoberta, conexão e chat bidirecional.
- Três aparelhos: A e C sem enlace direto comprovado, B relay; C recebe uma vez e A recebe ACK final.
- Store-and-forward com encontros separados e reinício de B.
- Ciclo A-B-C-A: dedup persistente impede loops honestos.
- Fragmentação MTU 23, fragmentos fora de ordem, duplicados, truncados, inválidos e timeout.
- Alteração de ciphertext ou assinatura rejeitada; relay não consegue ler DM; troca de chave sinalizada.
- Permissões negadas, Bluetooth off, app background, reinício, dispositivo sem advertising e concorrência GATT.
- Bloqueio, quotas, expiração e fila cheia; sem crash nem vazamento de plaintext em log.
- Manifesto mesclado sem INTERNET, dependências sem tráfego em runtime.
- UI tests e testes unitários de domínio/protocolo; fake transport para integração e rede simulada.
Metas experimentais, não garantias: descoberta p95 <= 15s, mensagem direta p95 <= 5s após conexão, entrega >= 95% em 100 mensagens com enlace estável, medir bateria em 1h e alcance em ambiente real. Registrar aparelhos, versões, condições e resultados. Não afirmar testes físicos sem execução.

## 13. Fases de implementação
F0: scaffold Gradle, version catalog, CI, modelos, contratos, ADRs, fake transport. F1: descoberta e GATT bidirecional entre dois aparelhos. F2: framing, chat, Room, segurança e ACK. F3: relay, dedup, store-and-forward, testes de 3 nós. F4: serviço, topologia, diagnóstico e hardening. F5: APK e validação física. Cada fase exige build/testes disponíveis, critérios de aceite e atualização de docs/STATUS.md. Se ambiente não tiver SDK/dispositivos, relatar bloqueios e comandos reproduzíveis. Não adiar criptografia para release público.

## 14. Entregáveis e instruções de execução
Criar README.md, SPEC.md, docs/ARCHITECTURE.md, docs/PROTOCOL.md, docs/SECURITY.md, docs/TEST_PLAN.md, docs/STATUS.md, docs/adr/, código, testes, Gradle wrapper, .gitignore, CI GitHub Actions. Comandos: ./gradlew assembleDebug testDebugUnitTest lintDebug; ./gradlew connectedDebugAndroidTest quando houver hardware. Incluir instruções adb install e roteiro de campo. Não adicionar backend, Firebase, Nearby Connections, Wi-Fi Direct ou biblioteca com dependência de serviço remoto. Não deixar TODOs nas funções P0. Priorizar execução real antes de polimento. Solicitar decisão apenas para bloqueio essencial; registrar defaults em ADRs. Entregar resumo de arquivos, resultados reais, riscos pendentes e localização do APK se gerado.

## 15. Referências
- https://developer.android.com/develop/connectivity/bluetooth/bt-permissions
- https://developer.android.com/develop/connectivity/bluetooth/ble/background
- https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview
- https://developer.android.com/about/versions/14/changes/fgs-types-required
- https://www.bluetooth.com/bluetooth-mesh-networking-primer/
- https://developer.android.com/privacy-and-security/keystore
- https://developers.google.com/tink

Decisões provisórias: nome MeshTalk, minSdk 31, limite de 5 saltos, retenção 24h, texto 1024 bytes e visual terminal. Limitações: sem validação física nesta especificação; alcance, capacidade simultânea, consumo e background variam por hardware e fabricante. Protocolo de aplicação não interoperável com Bluetooth Mesh SIG. Não usar como único meio de comunicação de emergência.

## 16. Governança de redes e grupos (revisão 1.1, normativa)
Esta seção prevalece sobre regras anteriores de criação de salas. O primeiro nó que cria uma rede é Genesis Admin e escolhe o nome do grupo inicial (por padrão também o nome da rede). O primeiro nó não é servidor nem precisa permanecer online. Cada rede possui networkId aleatório, chave pública raiz e manifesto Genesis assinado. Cada grupo tem groupId independente do nome. Redes com nomes iguais podem coexistir; não mesclar automaticamente. A ausência de anúncios não prova inexistência de uma rede.

### Papéis e autorização
- Genesis Admin: cria rede e grupo inicial, concede e revoga credenciais de Monitor Admin, gerencia todos os grupos e pode transferir administração mediante operação assinada e versionada.
- Monitor Admin: cria grupos adicionais após desbloquear sua credencial administrativa com senha própria; modera apenas grupos sob sua responsabilidade. Não pode nomear outros administradores nem alterar a raiz.
- Member: participa de grupos conforme políticas de acesso, envia mensagens; não cria grupos administrativos.
- Guest: participa somente de grupos que permitam visitantes.
- Relay: capacidade independente dos papéis; encaminha envelopes conforme política e sem precisar ler seu conteúdo privado.

### Senhas e delegação offline
Na criação, Genesis define senha administrativa local. Para nomear monitor, Genesis verifica fingerprint/QR do usuário e emite certificado de capacidade assinado, vinculado a networkId, chave pública do monitor, escopo CREATE_GROUP/MODERATE_OWN_GROUP, validade e serial. Monitor define senha administrativa individual para desbloquear sua chave ou autorização local, com derivação resistente a tentativas (Argon2id ou equivalente auditado), salt aleatório e limitação de tentativas. Usar Android Keystore para proteger material de chave. Senhas nunca trafegam em BLE, não são compartilhadas e não concedem autoridade por si sós. Não criar senha mestra universal. Senha de entrada em grupo é distinta da senha administrativa; para grupos protegidos preferir convite criptográfico por membro, podendo usar PAKE auditado para ingresso por senha, sem enviar a senha ou hash reutilizável. Se PAKE não estiver disponível, não improvisar: oferecer convite autenticado e registrar limitação.

### Protocolo de controle
Adicionar eventos assinados NETWORK_GENESIS, MONITOR_GRANT, MONITOR_REVOKE, GROUP_CREATE, GROUP_UPDATE, GROUP_CLOSE, MEMBER_GRANT, MEMBER_REVOKE e ADMIN_TRANSFER. Cada evento contém eventId, networkId, issuerId, subjectId, groupId quando aplicável, versão/contador por emissor, referência causal, payload e assinatura. Validar cadeia de delegação e escopo antes de aplicar. Eventos e revogações são sincronizados com inventário separado e persistidos. Priorizar revogações no transporte. Rejeitar eventos administrativos sem credencial válida; eventos com dependências desconhecidas ficam em quarentena limitada até sincronização. Revogação conhecida prevalece sobre operações concorrentes do monitor revogado; reconstruir projeções ao receber eventos atrasados. Não prometer revogação instantânea em rede particionada: aplicar após sincronização, limitar validade de credenciais e sinalizar estado desatualizado. Transferência de raiz e recuperação de chave exigem ADR específico; não permitir recuperação por simples senha em outro aparelho.

### Persistência e UI
Adicionar NetworkEntity, GroupEntity, MembershipEntity, AdminCredentialEntity, GovernanceEventEntity e RevocationEntity, com índices por networkId/groupId/eventId e migrações Room. Use cases: CreateNetwork, JoinNetwork, GrantMonitor, RevokeMonitor, UnlockAdmin, CreateGroup, UpdateGroup, JoinGroup, ReconcileGovernance. Tela inicial lista redes descobertas e opção explícita Criar rede. Genesis escolhe nome do grupo inicial; monitor autenticado visualiza botão Criar grupo e configura nome, descrição, acesso público ou por convite, retenção e política de membros. Usuário comum não vê controles administrativos; domínio também rejeita chamadas não autorizadas. Mostrar selo textual do papel e status de sincronização. Separar chaves e históricos por rede; grupos privados usam chaves próprias e rotação para membros futuros após revogação, sem prometer apagar mensagens antigas.

### Aceite adicional P0
1. A cria rede e grupo inicial offline; B entra como membro e não consegue criar grupo mesmo invocando diretamente o use case.
2. A delega a B credencial de monitor; B define senha, cria grupo após autenticação; senha incorreta impede operação local.
3. A sai da rede; B cria outro grupo com credencial válida e C recebe anúncio assinado via relay.
4. A revoga B; após sincronização, C rejeita novas operações de B e reconcilia eventos concorrentes conforme política.
5. Senha ou credencial copiada não permite agir sem chave privada vinculada; assinatura forjada e replay são rejeitados.
6. Duas redes homônimas coexistem sem misturar mensagens, chaves ou papéis.
7. Testar partições, reinício, eventos fora de ordem, ausência de Genesis e grupos com nomes iguais.

Implementação: incluir governança no scaffold F0 e concluir autorização, persistência, UI e testes antes da aceitação F3. Registrar decisões em ADR. Não simular resultados físicos.
