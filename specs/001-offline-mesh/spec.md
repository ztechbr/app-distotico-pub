# Feature Specification: Offline BLE Mesh Messenger
**Feature Branch**: `001-offline-mesh` | **Created**: 2026-11-28 | **Status**: Draft
**Input**: docs/SDD_MeshTalk.md
## User Scenarios & Testing
### US1 - Criar rede e descobrir participantes (P1)
Como fundador, escolho o nome do grupo inicial, nome da rede e senha administrativa; como visitante, descubro redes e ingresso sem internet.
**Independent test**: dois aparelhos em modo avião com BLE reativado.
1. Given nenhuma rede conhecida, When crio rede, Then obtenho identificador único e papel Genesis.
2. Given duas redes homônimas, When ingresso em uma, Then seus dados permanecem isolados.
### US2 - Conversar diretamente (P1)
Como participante, envio mensagens privadas e públicas, consulto histórico e estado de entrega.
**Independent test**: A e B trocam mensagens e reiniciam o app.
1. Given destinatário conhecido, When envio mensagem privada, Then somente ele decifra e assina confirmação final.
2. Given retransmissão, When pacote repetido chega, Then aparece uma única vez.
### US3 - Delegar e criar grupos (P1)
Como Genesis, autorizo monitores; como monitor, crio grupos adicionais com minha senha administrativa, mesmo sem fundador presente.
**Independent test**: A delega B, sai, B cria grupo e C recebe evento.
1. Given membro comum, When invoca CreateGroup, Then domínio rejeita.
2. Given monitor válido, When senha incorreta, Then operação não é assinada.
3. Given monitor válido desbloqueado, When cria grupo, Then evento assinado é replicado.
4. Given revogação conhecida, When monitor tenta operar, Then operação é rejeitada e projeções reconciliadas.
### US4 - Relay e entrega oportunista (P1)
Como participante, recebo mensagens via intermediários que não conseguem ler conteúdo privado.
**Independent test**: transporte simulado A-B-C sem ligação A-C, seguido de teste físico.
1. Given A-B e B-C, When A envia para C, Then B encaminha e C confirma.
2. Given contatos não simultâneos, When B reencontra C antes da expiração, Then entrega pendente é tentada.
### US5 - Diagnóstico e privacidade (P2)
Como usuário, controlo visibilidade, relay, bloqueios e consulto topologia lógica e logs sem conteúdo sensível.
**Independent test**: desativar relay, negar permissões, bloquear peer, desligar tela.
## Requirements
- FR-001 Identidade pseudônima local e descoberta opt-in.
- FR-002 Genesis define nome do grupo inicial, rede e senha administrativa.
- FR-003 Ingresso e isolamento por networkId, inclusive nomes iguais.
- FR-004 Chat privado E2EE e chat público explicitamente identificado.
- FR-005 Histórico persistente, estados de envio e ACK final autenticado.
- FR-006 Delegação/revogação de monitor por Genesis, escopo e validade.
- FR-007 Monitor cria grupos após autenticação local; autorização verificada no domínio e nos receptores.
- FR-008 Eventos de governança assinados, replicados, deduplicados e reconciliados; revogação conhecida prevalece sobre operações concorrentes.
- FR-009 Relay opt-in, flooding controlado, TTL, expiração e filas persistentes.
- FR-010 Bloqueio, limites de recursos e proteção contra spam/replay.
- FR-011 Radar RSSI relativo, topologia lógica e logs redigidos.
- FR-012 Serviço em segundo plano iniciado pelo usuário, condicionado ao Android.
- FR-013 Grupos públicos ou por convite autenticado; senha de ingresso distinta da administrativa. Mensagens de grupo protegido só com chave de grupo; rotação após revogação.
- FR-014 Nenhum tráfego IP necessário em runtime.
## Edge Cases
Permissões negadas, BLE indisponível, hardware sem advertising, GATT interrompido, MTU pequeno, clock divergente, duplicação, partições, eventos fora de ordem, chave perdida, armazenamento cheio, revogação atrasada e redes homônimas.
## Key Entities
Network, Group, Peer, Membership, AdminCredential, GovernanceEvent, Revocation, Message, RelayQueue, DeliveryReceipt.
## Success Criteria
- SC-001 Descoberta p95 <=15s em cenário físico controlado.
- SC-002 Entrega direta p95 <=5s após conexão, >=95% de sucesso em conexão estável.
- SC-003 Zero duplicatas na UI e zero operações administrativas não autorizadas nos testes.
- SC-004 A-B-C e store-and-forward demonstrados em simulador e depois em hardware.
- SC-005 Manifesto mesclado sem INTERNET; execução offline demonstrada.
Metas experimentais, não resultados comprovados. Fora do MVP: iOS, anexos, voz e garantia de emergência.
