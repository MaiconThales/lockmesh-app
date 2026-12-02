# lockmesh-app 0.1.0 — Tarefas

> Requisitos em [spec.md](spec.md); desenho em [plan.md](plan.md).
> Executadas via `/orquestrador`. **Validador** revisa toda tarefa; **Seg** = passa também pela Segurança. `[P]` = pode rodar em paralelo.
> Formato: `- [ ] ID · descrição — agente · depende de · gate`. Dependências `C-xxx` são do `lockmesh-core`.
>
> **Definição de pronto (RNF-07, vale para toda tarefa com código, em qualquer gate):** a tarefa só recebe **APROVADO** se, no escopo tocado, (1) cada módulo Dart (`lib/app/`, `lib/core/`, `lib/features/<feature>/`) e cada crate Rust (`vault-ffi`, `vault-native`) alterado tem cobertura de linhas **≥ 90%** (e os totais de `lib/` e de `rust/` continuam ≥ 90%), com exclusões apenas as de plan.md §6.1; e (2) todo item público e privado relevante criado ou alterado tem doc (dartdoc `///` no Dart; `//!`/`///` no Rust, plan.md §6.2), com `flutter analyze --fatal-infos`, `dart doc`, lints Rust e `cargo doc -D warnings` verdes. Antes de A-008 existir no CI, a tarefa anexa ao relatório a saída dessas ferramentas rodadas localmente. Tarefas só de documento ou de decisão não têm gate de cobertura. Os testes que levam aos 90% entram **na própria tarefa de implementação**; as tarefas de teste já previstas (A-01D, A-035) são complementares (integração com a ponte real, "segredo não fica em estado", sync).

## M0 — Esqueleto (F0), com core `v0.1.0-alpha.0`

- [ ] A-001 · Projeto Flutter (Android + iOS), estrutura Feature-First, `.gitignore` (incluindo `rust/.cargo/config.toml`), README com o fluxo de `[patch]` local — `flutter-app` · C-00A · Validador
- [ ] A-002 · Validar com o usuário Riverpod como base do MVVM (+ go_router) e atualizar ADR-002 — `arquiteto` + usuário · — · usuário
- [ ] A-003 · Definir versões mínimas de Android e iOS (biometria forte, flag sensível no clipboard, Secure Enclave) — `flutter-ponte` + usuário · — · usuário
- [ ] A-004 · Confirmar o layout `rust/` exigido pelo flutter_rust_bridge 2.12 e criar `rust/vault-ffi` e `rust/vault-native` vazios. Verificar se os dois precisam virar **uma única biblioteca nativa compartilhando o mesmo `Engine`** (senão um handle aberto pelo caminho biométrico não vale do lado FRB) — `flutter-ponte` · A-001 · Seg
- [ ] A-005 [P] · CI: format, analyze, test, clippy/test do `rust/`, build Android e iOS — `flutter-ponte` · A-004 · Seg
- [ ] A-006 [P] · Tema a partir de `lockmesh_tokens` (claro/escuro, seguir o SO, forçar) + fontes embutidas — `flutter-app` · A-001, C-009 · Validador
- [ ] A-007 · Telas com dados falsos fiéis ao mockup v1 (desbloqueio, lista, detalhe, gerador, abas) e componentes do design system — `flutter-app` · A-002, A-006 · Validador
- [ ] A-008 · CI de cobertura e docs (RNF-07): Dart — `flutter test --coverage` + `tool/check_coverage.dart` (total e por módulo, arquivos ausentes do lcov falham, exclusões de plan.md §6.1), `public_member_api_docs`/`comment_references` como erro, `dart doc` sem warnings; Rust (`rust/`) — `cargo-llvm-cov` em versão fixa (`--locked`) com `--fail-under-lines 90` e script por crate, lints de doc em `deny`, `cargo doc -D warnings`; `main.dart` trivial — `flutter-ponte` · A-005 · Seg

## M1 — MVP local, com core `v0.1.0-alpha.1`

- [ ] A-010 · `vault-ffi`: API da fronteira (handles, DTOs sem segredo, `ZeroizingBytes`, eventos, `VaultError`) sobre `vault-engine` — `flutter-ponte` · C-03A, A-004 · **Seg**
- [ ] A-011 · `core/vault_repository.dart` (única porta para o código gerado) + mocks para testes — `flutter-app` · A-010 · Seg
- [ ] A-012 · Onboarding: criar cofre (recovery key uma vez), importar, conectar a cofre existente (placeholder até o M3) — `flutter-app` · A-011 · **Seg**
- [ ] A-013 · Desbloqueio por senha/key file, KDF sem travar UI, zerar buffer — `flutter-app` · A-011 · **Seg**
- [ ] A-014 · Lista (busca, chips, seletor de cofres, status), detalhe sem segredos — `flutter-app` · A-013 · Seg
- [ ] A-015 · `platform/`: clipboard sensível + limpeza agendada; `FLAG_SECURE` e overlay do app switcher — `flutter-ponte` · A-014 · **Seg**
- [ ] A-016 · Revelar/copiar segredo sob demanda com zeragem de `Uint8List`; TOTP — `flutter-app` · A-015 · **Seg**
- [ ] A-017 · Editor (tipos, custom protegidos, tags, pasta, favorito, anexos, histórico, lixeira) — `flutter-app` · A-014 · Seg
- [ ] A-018 [P] · Aba Gerador — `flutter-app` · A-011 · Seg
- [ ] A-019 · Auto-lock (inatividade e segundo plano) e descarte de estado dos providers — `flutter-app` · A-013 · **Seg**
- [ ] A-01A · Slot biométrico: `vault-native` (UniFFI) + Kotlin (BiometricPrompt/Keystore) + Swift (LocalAuthentication/Secure Enclave); invalidação ao mudar biometria — `flutter-ponte` · A-010, A-003, C-038 · **Seg**
- [ ] A-01B · Vários cofres: seletor, auto-lock independente — `flutter-app` · A-014 · Seg
- [ ] A-01C [P] · Ajustes: tema, auto-lock, clipboard, biometria on/off, trocar senha — `flutter-app` · A-019, A-01A · Seg
- [ ] A-01D [P] · Testes: viewmodels, widgets (2 temas), integração com ponte real, "segredo não fica em estado" — `testador-flutter` · A-016, A-019 · Validador

## M2 — KDBX, com core `v0.1.0-alpha.2`

- [ ] A-020 · Seletor de arquivos nativo: SAF (`detachFd`) e document picker (security-scoped) expostos como `FileRef` — `flutter-ponte` · C-04A · **Seg**
- [ ] A-021 · Telas de importar (relatório) e exportar (aviso "não sincroniza") — `flutter-app` · A-020 · Seg

## M3 — Sync, com core `v0.1.0-alpha.3`

- [ ] A-030 · Credenciais de endpoint no Keystore/Keychain, excluídas do backup do SO — `flutter-ponte` · C-05A · **Seg**
- [ ] A-031 · Aba Sync: endpoints (pasta via SAF/Files, WebDAV), prioridade, escopo, modo, testar conexão — `flutter-app` · A-030, A-020 · Seg
- [ ] A-032 · Sync em primeiro plano (ao abrir, ao voltar do segundo plano, periódico, manual), status e offline — `flutter-app` · A-031 · Seg
- [ ] A-033 · "Conectar a cofre existente" no onboarding (usa `vault_join`; baixa para a réplica local) — `flutter-app` · A-032, C-059 · **Seg**
- [ ] A-034 · Tela de conflitos com resolução por campo + aviso na lista — `flutter-app` · A-032 · Seg
- [ ] A-035 [P] · Testes de integração de sync (pasta e WebDAV de teste) — `testador-flutter` · A-034 · Validador
- [ ] A-036 · Aceite manual: celular + desktop na mesma pasta/WebDAV, offline, conflito resolvido no celular. O `validador` escreve o roteiro; **o usuário executa** — usuário · A-035, D-035 · usuário

## Release 0.1.0

- [ ] A-090 · Atualizar para core `v0.1.0` (crate e `lockmesh_tokens`) e rodar toda a suíte — `flutter-ponte` · C-093 · Validador
- [ ] A-091 · Revisão de segurança: ponte, biometria, clipboard, proteção de tela, arquivos, backup — `seguranca` · A-090 · **Seg**
- [ ] A-092 · Builds internos (Android aab/apk, iOS TestFlight sem publicação) — `flutter-ponte` · A-091 · Validador
- [ ] A-093 · README, CHANGELOG, vault (Roadmap F5 parcial) — `documentador` · A-092 · Validador
- [ ] A-094 · Tag `v0.1.0` (com OK do usuário) — orquestrador · A-093 · usuário
