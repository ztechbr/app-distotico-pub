# Implementation Plan: Offline BLE Mesh
**Branch**: `001-offline-mesh` | **Spec**: spec.md
## Summary
BLE GATT como transporte e malha na aplicação, sem interoperabilidade Bluetooth Mesh SIG. Genesis e monitores controlam grupos mediante eventos assinados.
## Technical Context
Kotlin, Jetpack Compose Material 3, Coroutines/Flow, Hilt, Room, DataStore, CBOR, Gradle Kotlin DSL, JUnit/MockK/Turbine. minSdk 31; fixar versões compatíveis no version catalog após verificar SDK e dependências. Android Keystore e biblioteca criptográfica auditada. Testes JVM, instrumentados e físicos. Meta: cinco saltos, validade 24h, texto máximo 1024 bytes UTF-8.
## Constitution Check
Offline: gate manifesto mesclado. Arquitetura: domínio Kotlin puro. Segurança: ADR criptográfico antes de implementação privada. Governança: testes de autorização e partições. Testes físicos: pendentes até evidência real.
## Project Structure
```
app/
core/{domain,protocol,crypto,transport,ble,database}/
feature/{discovery,chat,governance,topology,settings,diagnostics}/
docs/adr/
.github/workflows/
```
## Phases
0. Scaffold, CI, fake transport e ADRs.
1. BLE scanner/advertiser, GATT, permissões, framing.
2. Identidade, Genesis, ingresso, chat e persistência.
3. Delegação administrativa, grupos e replicação.
4. Relay, inventário, deduplicação e store-and-forward.
5. UI completa, serviço, hardening, testes físicos e APK.
## Design Artifacts
research.md, data-model.md, contracts/mesh-protocol.md, quickstart.md. SDD integral em docs/SDD_MeshTalk.md.
## Complexity Tracking
Multi-módulos justificados pelo isolamento de transporte e testes JVM. Não adicionar servidor, consenso global ou bibliotecas sem necessidade.
