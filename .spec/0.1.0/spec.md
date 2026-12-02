# lockmesh-app 0.1.0 — Especificação

> **O quê e por quê.** O *como* está em [plan.md](plan.md); as tarefas, em [tasks.md](tasks.md).
> Fonte: vault `Lockmesh/` (documento principal, ADR-002 a ADR-007, ADR-010) e o mockup aprovado. Em caso de divergência, a ADR aceita vence.

| Campo | Valor |
|---|---|
| Versão | 0.1.0 |
| Status | aprovado em 2026-12-01 (premissas confirmadas pelo usuário) |
| Fases do roadmap | F0 (esqueleto) · Mobile MVP com KDBX e sync (conteúdo da F5 sobre o core F1–F4) |
| Depende de | `lockmesh-core` `v0.1.0` (tags intermediárias `alpha.0` a `alpha.3`) |
| Plataformas | Android e iOS |
| Criado em | 2026-12-01 |

---

## 1. Contexto

App mobile do Lockmesh em **Flutter** (ADR-002), com o núcleo Rust acessado pela ponte **flutter_rust_bridge** (`vault-ffi`, ADR-007) e recursos sensíveis (biometria, arquivos, clipboard, proteção de tela) em código nativo. Visual **igual ao desktop** (mockup v1: mesmas telas em pilha, abas Cofre / Gerador / Sync / Ajustes, temas claro e escuro).

## 2. Objetivo da 0.1.0

Ter no celular o mesmo cofre do desktop: desbloquear com biometria, encontrar e copiar credenciais com segurança, editar itens, gerar senhas, importar/exportar `.kdbx` e sincronizar por pasta (via provedor de arquivos do SO) ou WebDAV, com modo offline e resolução de conflitos.

## 3. Escopo

### Dentro
- Desbloqueio por senha mestra (e key file) e por **biometria** (slot biométrico local).
- Criação de cofre com recovery key exibida uma vez; troca de senha.
- Vários cofres, com seletor no título.
- Lista com busca e chips de categoria, detalhe, editor, lixeira, anexos, histórico.
- Copiar com limpeza agendada e marcação de conteúdo sensível; revelar sob demanda; TOTP.
- Gerador de senha e frase-senha.
- Auto-lock (inatividade e ao ir para segundo plano após tempo configurável).
- Proteção de tela (`FLAG_SECURE` no Android; ocultar conteúdo no app switcher do iOS).
- Importar/exportar `.kdbx` via seletor de arquivos do SO.
- Endpoints (pasta via SAF/Files e WebDAV), sync em primeiro plano (ao abrir, periódico e manual), status, offline e tela de conflitos.
- Temas claro/escuro a partir de `lockmesh_tokens`.

### Fora
- **Autofill** (Android AutofillService e iOS Credential Provider) — F6.
- Sync em segundo plano com o app fechado (avaliar na 0.2.0 junto com o autofill).
- S3, SFTP, servidor próprio; KDBX "abrir direto"; passkeys; compartilhamento entre pessoas.
- Tablets com layout dedicado (o layout de celular deve funcionar, sem otimização).

## 4. Histórias e critérios de aceitação

**A1 — Primeiro uso.** Sem cofres, o app oferece "Criar cofre", "Importar .kdbx" e "Conectar a um cofre existente" (pasta ou WebDAV).
- "Conectar" baixa o cofre remoto para a réplica local e pede a senha.

**A2 — Desbloquear com senha.** Digito a senha mestra; o KDF roda sem travar a UI; o buffer é zerado depois.

**A3 — Ativar e usar biometria.** Depois do primeiro desbloqueio por senha, posso ativar a biometria.
- O nativo cria uma cópia local da Vault Key protegida pelo Keystore (Android, BiometricPrompt) ou Keychain/Secure Enclave (iOS) e a entrega ao Rust via `Unlock::RawKey` após a autenticação.
- **Material de chave nunca passa pela VM do Dart.**
- Mudança nas biometrias cadastradas no aparelho invalida o slot e exige a senha.

**A4 — Lista e busca.** A aba Cofre mostra título do cofre (seletor), status de sync, busca, chips (Todos, Favoritos, Logins, Cartões, Notas), aviso de conflitos e a lista; nada de segredo na lista.

**A5 — Detalhe, copiar e revelar.** Copio usuário, senha ou 2FA; segredos copiados são marcados como sensíveis (Android 13+) e limpos após o tempo configurado (padrão 30 s) e ao bloquear. A senha só é revelada ao tocar em "revelar".

**A6 — Editar.** Crio e edito itens (tipos, campos custom protegidos, tags, pasta, favorito, anexos); edição gera histórico.

**A7 — Gerador.** Aba Gerador: senha ou frase-senha, tamanho, conjuntos, evitar ambíguos, força, gerar outra, copiar.

**A8 — Auto-lock e proteção de tela.** O cofre bloqueia após inatividade e após N segundos em segundo plano (configurável; padrão: imediato). Capturas de tela ficam bloqueadas nas telas do cofre e o conteúdo não aparece no app switcher.

**A9 — Importar/exportar KDBX.** Pelo seletor de arquivos do SO, importo um `.kdbx` (com relatório) e exporto um snapshot com aviso de que ele não sincroniza.

**A10 — Sync.** Na aba Sync, configuro endpoints (pasta escolhida via provedor de arquivos ou WebDAV), testo a conexão e vejo o status; o app sincroniza ao abrir, periodicamente em primeiro plano e quando peço; offline, as alterações ficam pendentes.
- Credenciais WebDAV ficam no Keystore/Keychain.

**A11 — Conflitos.** Vejo os itens em conflito e escolho a versão por campo.

**A12 — Tema.** Segue o tema do sistema; posso forçar claro ou escuro em Ajustes.

## 5. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF-01 | Telas: onboarding, desbloqueio, lista, detalhe, editor, gerador, sync/endpoints, conflitos, importar/exportar, ajustes |
| RF-02 | Só `core/vault_repository.dart` importa o código gerado do FRB; features usam o repositório |
| RF-03 | `vault-ffi` com ~20 funções, handles opacos, DTOs sem segredo, segredos como `Uint8List` zeráveis, eventos por stream, `VaultError` fechado |
| RF-04 | Slot biométrico pela fronteira nativa Kotlin/Swift ↔ Rust (UniFFI), fora do Dart |
| RF-05 | Arquivos: SAF no Android (descritor via `detachFd`) e document picker no iOS (acesso security-scoped) |
| RF-06 | Clipboard nativo com flag sensível e limpeza agendada |
| RF-07 | Vários cofres e seletor |
| RF-08 | Sync em primeiro plano: ao abrir, periódico e manual; status por eventos |
| RF-09 | Tema a partir de `lockmesh_tokens` (mesmo design system do desktop, sem Material/Cupertino "puros") |

## 6. Requisitos de segurança

| ID | Requisito |
|---|---|
| RS-01 | Segredos chegam ao Dart só sob demanda, como `Uint8List`, e são zerados (`fillRange`) após o uso; nunca guardados em estado do Riverpod, cache ou `String` de longa duração |
| RS-02 | Chave do slot biométrico nunca transita pelo Dart; protegida por Keystore/Secure Enclave e invalidada ao mudar a biometria |
| RS-03 | `FLAG_SECURE` / ocultar no app switcher em todas as telas com dados do cofre |
| RS-04 | Nenhum segredo em log, analytics, crash report ou notificação; sem telemetria |
| RS-05 | Credenciais de endpoint só no Keystore/Keychain |
| RS-06 | Nenhuma função da ponte entra em pânico atravessando a fronteira; entrada validada |
| RS-07 | Backup automático do SO não leva segredos em claro (réplica local é cifrada; credenciais excluídas do backup) |
| RS-08 | Dependências Dart e Rust novas passam pela Segurança |

## 7. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-01 | Lista fluida com 5.000 itens |
| RNF-02 | Desbloqueio por biometria < 1 s após a autenticação |
| RNF-03 | Acessibilidade: contraste AA, alvos ≥ 48 px, leitor de tela (TalkBack/VoiceOver) |
| RNF-04 | Interface em pt-BR, textos centralizados para tradução futura |
| RNF-05 | Visual fiel ao mockup v1 e aos tokens v0 |
| RNF-06 | Versões mínimas de Android e iOS definidas na tarefa A-003 |
| RNF-07 | **Cobertura e documentação (regra transversal, igual ao RNF-08 do core).** (a) Cobertura de **linhas** ≥ **90%**: no **Dart**, medida por `flutter test --coverage` (lcov) no total de `lib/` e **por módulo** (`lib/app/`, `lib/core/` e cada `lib/features/<feature>/`); no **Rust** (`rust/`), por `cargo llvm-cov` no total e **por crate** (`vault-ffi`, `vault-native`). Exclusões só as listadas em plan.md §6.1, com justificativa. (b) Todo item público **e** privado relevante tem doc: Dart com `///` (dartdoc) contendo resumo, parâmetros, retorno, exceções e referências `[Tipo]`; Rust com `//!`/`///` como no core. **Verificação automática:** script de cobertura sobre o lcov, lint `public_member_api_docs` como erro no `flutter analyze`, `dart doc` sem warnings, e no `rust/` os mesmos lints e jobs do core. **Verificação manual (Validador):** docs de membros privados Dart (sem lint disponível), relevância e completude das seções |

## 8. Critérios de pronto da 0.1.0

- [ ] Paridade funcional com o desktop 0.1.0 (exceto o que é exclusivo de desktop), mais biometria.
- [ ] Sync com um desktop pela mesma pasta/WebDAV, com conflito resolvido no celular.
- [ ] Import/export KDBX pelo seletor de arquivos nas duas plataformas.
- [ ] Testes de unidade, widget e integração verdes; build Android e iOS no CI.
- [ ] F0 (RNF-07): CI com gate de cobertura (≥ 90% no total e por módulo/crate, Dart e Rust) e de documentação desde o esqueleto.
- [ ] RNF-07 cumprido em cada tarefa entregue (ver "Definição de pronto" em tasks.md).
- [ ] Pareceres APROVADO da Segurança (ponte, biometria, clipboard, proteção de tela, arquivos) e do Validador.
- [ ] Depende de `lockmesh-core` `v0.1.0`; tag `v0.1.0` do app.

## 9. Referências

- `Lockmesh/00 - Documento Principal.md`: Fronteira Flutter-Rust; Integrações nativas mobile; Arquitetura dos apps → Mobile; Design system.
- ADR-002 (Flutter + núcleo Rust), ADR-005 (slot biométrico, iOS sem Argon2 em extensão), ADR-007 (fronteira), ADR-010 (`vault-ffi` neste repo; tokens por git).
- Mockup v1 e tokens v0: https://claude.ai/artifact/1xmeqykLViresvoNAcaScV
- Spec do core: `lockmesh-core/.spec/0.1.0/spec.md`.
