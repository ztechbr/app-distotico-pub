# Tasks: Offline BLE Mesh

All tasks are initially pending. [P] means parallelizable after prerequisites. Tests precede associated implementation.

## Setup
- [ ] T001 Create Android Gradle scaffold, modules and version catalog in `settings.gradle.kts`
- [ ] T002 [P] Configure CI build, lint and unit tests in `.github/workflows/android.yml`
- [ ] T003 [P] Create security and protocol ADRs in `docs/adr/`

## Foundational
- [ ] T004 Implement domain entities and repository interfaces in `core/domain/`
- [ ] T005 [P] Create deterministic fake transport and virtual clock in `core/transport/`
- [ ] T006 Implement Room schema, migrations and bounded queues in `core/database/`
- [ ] T007 Implement packet codec, framing and validation tests in `core/protocol/`
- [ ] T008 Implement audited crypto adapter and key storage tests in `core/crypto/`
- [ ] T009 Implement permissions, scanner, advertiser and GATT lifecycle in `core/ble/`

## US1 Genesis and discovery
- [ ] T010 [US1] Write Genesis and network isolation tests in `core/domain/`
- [ ] T011 [US1] Implement CreateNetwork and JoinNetwork (FR-001–003) in `core/domain/`
- [ ] T012 [US1] Build discovery and network creation screens in `feature/discovery/`

## US2 Chat
- [ ] T013 [US2] Write private/public chat, replay and ACK tests in `core/protocol/`
- [ ] T014 [US2] Implement send/receive and authenticated receipts (FR-004–005) in `core/domain/`
- [ ] T015 [US2] Build conversation and history UI in `feature/chat/`

## US3 Governance
- [ ] T016 [US3] Write delegation, wrong password, revocation and partition tests in `core/domain/`
- [ ] T017 [US3] Implement signed credentials, unlock and reconciliation (FR-006–008) in `core/domain/`
- [ ] T018 [US3] Implement group access and key rotation (FR-013) in `core/crypto/`
- [ ] T019 [US3] Build Genesis and monitor management screens in `feature/governance/`

## US4 Mesh relay
- [ ] T020 [US4] Write A-B-C, restart and non-simultaneous contact tests in `core/protocol/`
- [ ] T021 [US4] Implement inventory, TTL, flooding and persistent relay (FR-009) in `core/protocol/`
- [ ] T022 [US4] Implement quotas and blocking (FR-010) in `core/domain/`

## US5 Diagnostics
- [ ] T023 [US5] Write UI and lifecycle tests in `app/`
- [ ] T024 [US5] Implement topology, radar and redacted logs (FR-011) in `feature/topology/`
- [ ] T025 [US5] Implement opt-in foreground service (FR-012) in `app/`

## Polish and validation
- [ ] T026 Verify merged manifest has no INTERNET (FR-014) in `app/`
- [ ] T027 Execute physical acceptance matrix and record actual outcomes in `docs/`
- [ ] T028 Build debug APK, update README and release notes in `app/`

## Dependencies
Setup -> Foundational -> US1 -> US2/US3 -> US4 -> US5 -> Polish. US3 security review blocks release. Each story independently testable using fake transport. Physical gates cannot be marked complete without devices.
