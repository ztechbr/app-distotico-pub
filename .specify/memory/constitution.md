# MeshTalk Constitution
## I. Offline by design (NON-NEGOTIABLE)
A aplicação funciona sem internet, Wi-Fi, conta, backend ou serviços Google. Manifesto mesclado não pode conter INTERNET. Build pode baixar dependências.
## II. Arquitetura e testabilidade
Kotlin, Compose, Clean Architecture, MVVM/UDF. Domínio e protocolo independentes do Android. Transporte simulado determinístico. Dependências apontam para o domínio.
## III. Segurança e autonomia (NON-NEGOTIABLE)
Criptografia autenticada e assinaturas por biblioteca consolidada, chaves protegidas por Keystore. Senhas administrativas individuais nunca trafegam. Autoridade deriva de delegação assinada, não de senha. Relay não lê conteúdo privado. Consentimento para descoberta e relay.
## IV. Governança distribuída
Genesis cria rede e nome do primeiro grupo. Monitor autorizado cria grupos adicionais offline, após desbloqueio administrativo. Member não cria grupos. Revogação eventual, sem prometer consenso instantâneo. Isolamento por networkId.
## V. Testes antes de aceite
Toda história exige testes independentes; testes físicos são registrados separadamente. Não inventar resultados. Alterações de protocolo exigem versão, testes de compatibilidade e ADR.
## Governance
Constituição prevalece sobre planos e tarefas. Mudanças requerem justificativa, revisão e atualização dos artefatos afetados.
**Version**: 1.0.0 | **Ratified**: Proposta, pendente de aprovação | **Last Amended**: 2026-11-28
