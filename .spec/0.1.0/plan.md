# lockmesh-app 0.1.0 — Plano técnico

> **Como.** Requisitos em [spec.md](spec.md); tarefas em [tasks.md](tasks.md).

## 1. Estrutura

```text
lockmesh-app/
├─ pubspec.yaml                # lockmesh_tokens por git (path design/dart, ref = tag do core)
├─ rust/
│  ├─ Cargo.toml               # workspace local da ponte
│  ├─ .cargo/config.toml       # NÃO commitado: [patch] → ../../lockmesh-core (ADR-010)
│  ├─ vault-ffi/               # flutter_rust_bridge: API ~20 funções; vault-engine por tag
│  └─ vault-native/            # UniFFI (Kotlin/Swift): slot biométrico (autofill entra aqui na F6)
├─ lib/
│  ├─ main.dart
│  ├─ app/                     # router, providers raiz, tema (lockmesh_tokens)
│  ├─ core/
│  │  ├─ bridge/               # código gerado pelo FRB (NUNCA importado por features)
│  │  ├─ vault_repository.dart # única porta para o Rust; fácil de mockar
│  │  ├─ design/               # componentes do design system
│  │  └─ platform/             # biometria, clipboard seguro, file picker, proteção de tela (method channels finos)
│  ├─ features/
│  │  ├─ onboarding/  unlock/  vault_list/  item_detail/  item_edit/
│  │  ├─ generator/   sync/    conflicts/   import_export/  settings/
│  │  └─ (cada feature: data/ + presentation/ com viewmodel + widgets)
│  └─ l10n/                    # textos pt-BR
├─ android/                    # Kotlin: BiometricPrompt + Keystore, FLAG_SECURE, clipboard sensível, SAF
├─ ios/                        # Swift: LocalAuthentication + Keychain/Secure Enclave, overlay, document picker
└─ test/  integration_test/
```

⚠️ A localização `rust/vault-ffi` segue a ADR-010 e precisa ser confirmada contra o layout esperado pelo flutter_rust_bridge 2.12 (tarefa A-004).

## 2. Dependências e versões

| Função | Escolha | Observação |
|---|---|---|
| Ponte Dart ↔ Rust | `flutter_rust_bridge` `^2.12.0` | ADR-007; 2.13 só depois de testada |
| Ponte nativa ↔ Rust | UniFFI (Kotlin + Swift) | ADR-007; só o slot biométrico na 0.1.0 |
| Estado / DI | **Riverpod** (`Notifier`/`AsyncNotifier`) | 🟡 recomendação ainda **não validada** (ADR-002) — tarefa A-002 |
| Navegação | `go_router` | a confirmar na A-002 |
| Tema | `lockmesh_tokens` (git, `path: design/dart`, `ref: v0.1.0-alpha.N`) | ADR-010 |
| Core | `vault-engine` por git/tag dentro de `rust/vault-ffi` | ADR-010 |

Toda dependência nova (pub ou crate) passa pela Segurança.

## 3. Fronteira (resumo de `vault-ffi`)

`profiles_list`, `profile_upsert`, `vault_create`, `vault_open(profile, Unlock)`, `vault_lock`, `change_password`, `items_query` (sem segredos), `item_get` (protegidos = placeholder), `field_reveal` → `ZeroizingBytes`, `item_save`, `item_trash`, `item_restore`, `item_delete`, `conflicts_list`, `conflict_resolve`, `sync_now`, `events` (stream), `generate_password`, `totp_now`, `kdbx_import`, `kdbx_export`.
- `Unlock::RawKey` só é construído do lado Rust a partir do `vault-native` (biometria); o Dart recebe apenas um token opaco de "desbloqueio biométrico pronto".
- Erros: `VaultError` fechado e estável, mapeado para mensagens em `l10n`.

### Fluxo do slot biométrico
1. Usuário desbloqueia com senha → Rust tem a VK.
2. Ativar biometria: Dart chama `platform/biometric.enable()` → nativo gera chave no Keystore/Secure Enclave (exige biometria, invalidada se a biometria mudar) → nativo pede ao Rust (via `vault-native`) a VK embrulhada para essa chave → guarda o blob localmente.
3. Desbloqueio: Dart chama `biometric.unlock(profile)` → nativo autentica, desembrulha e entrega a VK ao Rust via `vault-native` → Rust abre o handle e devolve um `VaultHandle` ao Dart. A VK nunca passa pelo Dart.

## 4. Interface (mockup v1)

- Mesmo design system do desktop: cores, raios, tipografia (Inter + JetBrains Mono embutidas), ícones de traço.
- Abas: Cofre, Gerador, Sync, Ajustes. Seletor de cofres no título. Botão flutuante "+".
- Ícone de item: inicial colorida (sem favicons da internet).

## 5. Marcos

| Marco | Depende do core | Entrega |
|---|---|---|
| M0 | `alpha.0` | esqueleto Flutter, CI, tema via `lockmesh_tokens`, telas com dados falsos, decisão de estado |
| M1 | `alpha.1` | ponte FRB, onboarding, desbloqueio, lista, detalhe, editor, gerador, clipboard, auto-lock, proteção de tela, biometria, vários cofres |
| M2 | `alpha.2` | importar/exportar KDBX |
| M3 | `alpha.3` | endpoints, sync em primeiro plano, offline, conflitos |
| Release | `v0.1.0` | gates + builds de loja (internos) |

## 6. Testes e CI

- Unitários de viewmodels com `vault_repository` mockado (overrides do Riverpod).
- Widget tests das telas principais nos dois temas.
- Integração (`integration_test`) com a ponte real e cofre temporário.
- Testes nativos: invalidação do slot biométrico; `FLAG_SECURE` ativo; clipboard limpo.
- Teste "segredo não fica em estado": após bloquear, nenhum provider retém dados do cofre.
- CI: `dart format`, `flutter analyze`, `flutter test`, `cargo clippy`/`test` do `rust/`, build Android (apk/aab) e iOS (sem assinatura).
- CI (RNF-07): jobs de cobertura e docs para Dart e para `rust/` (§6.1 e §6.2).

### 6.1 Cobertura (RNF-07)

**Dart (`lib/`)**
- `flutter test --coverage` gera `coverage/lcov.info` (testes de unidade e widget; `integration_test` roda em dispositivo/emulador e não entra no gate).
- Script próprio `tool/check_coverage.dart` (Dart puro, **sem pacote pub novo**) lê o lcov (`SF:`/`DA:`/`LF:`/`LH:`), aplica as exclusões abaixo e falha se o total de `lib/` ou qualquer módulo (`lib/app/`, `lib/core/` e cada `lib/features/<feature>/`) ficar < 90% de linhas.
- ⚠️ O lcov do Flutter só lista arquivos **carregados por algum teste**. Para não inflar o número, o script varre `lib/**/*.dart` e **falha** se um arquivo não excluído estiver ausente do lcov (arquivo nunca testado). Alternativa equivalente: um teste que importa todos os arquivos de `lib/`.
- Alternativa aceitável ao script: `lcov --remove` + `lcov --summary` do sistema; preferimos o script em Dart para não depender de pacote do SO no runner e porque o `lcov` não faz o agrupamento por módulo.

**Rust (`rust/`)**
- Igual ao core (`lockmesh-core/.spec/0.1.0/plan.md` §5.1): `cargo-llvm-cov` em **versão fixa** (`cargo install --locked`) + `llvm-tools-preview`; `--fail-under-lines 90` no total do workspace `rust/` e script por crate (`vault-ffi`, `vault-native`). Ferramenta nova de CI: passa pela Segurança na A-008.

**Exclusões permitidas** (lista fechada; outro tipo de código gerado só entra alterando esta lista com aprovação do usuário):

| Caminho | Justificativa |
|---|---|
| `lib/core/bridge/**` (inclui `frb_generated*.dart`) | Código gerado pelo flutter_rust_bridge; a pasta só pode conter arquivos gerados (o CI confere o cabeçalho de geração). O comportamento é coberto pelos testes de `vault_repository.dart` e pelos testes Rust de `vault-ffi`. |
| `**/*.g.dart` | Código gerado por `build_runner` (ex.: geradores do Riverpod/go_router, se adotados na A-002). |
| `rust/vault-ffi/src/frb_generated.rs` | Código gerado pelo flutter_rust_bridge (lado Rust). Também isento dos lints de doc: `#[allow(missing_docs, clippy::missing_docs_in_private_items)]` **só** na declaração `mod frb_generated;`. |
| `lib/main.dart` **somente se trivial** | "Trivial" = `main()` que só chama uma função coberta por testes (ex.: `runApp(const ProviderScope(child: LockmeshApp()))` ou `bootstrap()`), sem lógica nem ramificação. Inicializações (ponte, providers raiz) ficam em `lib/app/`, que conta. |

Código nativo Kotlin/Swift (`android/`, `ios/`) e os bindings gerados pelo UniFFI **não** estão cobertos por esta regra até decisão do usuário (ver §8).

### 6.2 Documentação (RNF-07)

**Dart**
- `///` (dartdoc) em toda classe, enum, extension, mixin, typedef, construtor, método, getter/setter, campo e função de nível superior, públicos e privados relevantes, com: frase de resumo; parágrafos para parâmetros (citados como `[nome]`), retorno e exceções lançadas (`Throws [VaultFailure] ...`); referências cruzadas com `[Tipo]`/`[Tipo.membro]`; nota de segurança quando lidar com segredo (`Uint8List` zerável, clipboard, biometria).
- `library` doc (`/// ...` antes de `library;`) nos arquivos que são porta de módulo (ex.: `vault_repository.dart`).
- `analysis_options.yaml`:
  ```yaml
  linter:
    rules:
      public_member_api_docs: true
      comment_references: true
  analyzer:
    errors:
      public_member_api_docs: error
      comment_references: error
  ```
  Com `flutter analyze --fatal-infos` no CI. ⚠️ Não existe lint do Dart para membros **privados**: a doc dos privados relevantes é verificada pelo Validador na revisão.
- `dart doc` roda no CI e falha em warning (configuração exata via `dartdoc_options.yaml`/flags confirmada na A-008, incluindo se o dartdoc aceita o pacote de app sem `lib/src/`).

**Rust (`rust/`)**: mesma regra e mesmos lints do core (§5.2 do plan do core), aplicados ao workspace `rust/`, mais `cargo doc -D warnings`.

## 7. Riscos

| Risco | Mitigação |
|---|---|
| `String` do Dart imutável ao exibir segredo | revelar só sob toque; descartar widget ao sair; documentar limitação |
| Build Rust cross (NDK, Xcode) complexo | scripts e cache no CI desde o M0 |
| Escrita condicional e listagem via SAF lentas | réplica local + sync incremental; testar com provedores comuns |
| Sync só em primeiro plano | sincronizar ao abrir e ao voltar do segundo plano; background na 0.2.0 |

## 8. Decisões pendentes

| Pendência | Bloqueia | Tarefa |
|---|---|---|
| Validar Riverpod (+ go_router) | M0 | A-002 |
| Versões mínimas Android/iOS | M0 | A-003 |
| Layout `rust/` exigido pelo FRB 2.12 | M1 | A-004 |
| Licença (ADR-009) | M0 | C-002 (core) |
| Cobertura e doc do código nativo Kotlin/Swift (KDoc/DocC; Kover/JaCoCo/xccov) — a regra RNF-07 hoje só define Rust e Dart | M1 | usuário |
| Outros geradores Dart (`flutter gen-l10n`, `*.freezed.dart`) entram na lista de exclusões? | M0 | A-002 / usuário |
| Títulos `# Errors`/`# Panics` em inglês (exigidos pelo clippy) vs. tudo em português | M0 | C-00C (core) / usuário |
