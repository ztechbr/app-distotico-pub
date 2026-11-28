# Research
- BLE GATT: interoperabilidade Android nativa; validar advertising e conexões concorrentes por aparelho. Não usar advertising como canal principal de mensagens.
- Fragmentação: respeitar MTU efetivamente negociado e overhead ATT; serializar operações GATT e limitar buffers.
- Routing: flooding controlado + inventário; evitar tabelas estáticas em rede móvel.
- Criptografia: avaliar Tink ou equivalente; Ed25519, X25519, HKDF e AEAD conforme suporte real. Não implementar primitivas. ADR deve definir transcript, autenticação, proteção de chave, nonce, armazenamento e testes vetoriais.
- Admin: certificado de capacidade assinado, senha local com KDF resistente e rate limiting; sem senha mestra compartilhada. Convites autenticados em vez de PAKE improvisado.
- Governança: eventos causais, revogação eventual e política determinística de conflito. Transferência/recuperação da raiz exige ADR antes de habilitar.
- Background: foreground service connectedDevice iniciado pelo usuário; fabricante pode interromper. Radar não infere direção.
- Pendências: benchmarks físicos, seleção/versionamento de dependências, perfil de consumo, compatibilidade Keystore. Não tratadas como pesquisa experimental concluída.
Referências: https://developer.android.com/develop/connectivity/bluetooth/ble/background ; https://developers.google.com/tink ; https://www.rfc-editor.org/rfc/rfc9171.html
