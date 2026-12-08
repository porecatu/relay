# ADR-0008 — Provedor criptográfico do TLS: `aws-lc-rs` no lugar de `ring`

**Status:** Proposto (rascunho, não decidido)
**Data:** 2026-12-08
**Supersedes:** [ADR-0004](0004-tls-embutido-ou-atras-de-proxy.md), só no ponto do provedor criptográfico; o resto do ADR-0004 (os dois modos, recarga, regra de subida) continua valendo.
**Relacionados:** [ADR-0001](0001-rust-tokio-e-axum.md), [ADR-0005](0005-empacotamento-binario-e-docker.md), [ADR-0007](0007-toolchain-pinada.md)

> Este ADR é um rascunho para discussão. Enquanto o status for `Proposto`, o ADR-0004 continua em vigor, o relay continua com `ring`, e nada na lista "Stack travada" do [CLAUDE.md](../../CLAUDE.md) muda. Ao aceitar: marcar o ADR-0004 como `Superseded by ADR-0008`, ajustar a linha do `rustls` no [ADR-0001](0001-rust-tokio-e-axum.md) com um blockquote de revisão e atualizar a lista de stack.

## Contexto

O `rustls` 0.23.48 depreciou `rustls::crypto::ring::default_provider` com a nota "no support for post-quantum algorithms". O `ring` não implementa troca de chaves pós-quântica e não há substituta dentro do `ring`. O CI do relay trata warning como erro (`-D warnings`), então a depreciação quebrou o build. Foi contornada com `#[allow(deprecated)]` em um único ponto, `ring_provider()` em `src/tls.rs`, porque o ADR-0004 fixa o `ring` e mudar de provedor exige ADR novo.

O que está em jogo:

- **O que o TLS protege aqui.** O token do operador no cabeçalho `Authorization` e o caminho `/v0/client/<host_id>` ([ADR-0004](0004-tls-embutido-ou-atras-de-proxy.md)). O conteúdo da sessão vai cifrado pelo Noise, acima do relay ([ADR-0002](0002-relay-cego-e-sem-estado-persistente.md)).
- **Quem se beneficia.** O híbrido X25519+ML-KEM-768 só é negociado se as duas pontas o suportam. Uma ponta é o relay; a outra é o Porecatu desktop (host) ou o app Remote (cliente), cujas pilhas TLS este repositório não controla. Verificar o que cada um negocia antes de decidir.
- **Limite do ganho.** Se a troca de chaves do Noise na especificação do protocolo não for pós-quântica, a sessão continua exposta a "colher agora, decifrar depois" e o PQ no TLS externo só protege o token e o caminho. Essa decisão é do [protocolo](https://github.com/porecatu/protocol), não deste repositório; verificar a especificação antes de aceitar este ADR.
- **Consistência com o Porecatu.** O [ADR-0001](0001-rust-tokio-e-axum.md) escolheu o `ring` por ser o mesmo do `russh` no Porecatu. Trocar aqui desfaz essa coincidência.
- **Se nada for feito.** O `#[allow(deprecated)]` segura o build. O risco é o `rustls` remover a função numa versão futura, e a dependência de versão exata (`=x.y.z`, [ADR-0007](0007-toolchain-pinada.md)) torna isso uma decisão consciente a cada bump.

## Decisão

**Proposta: o relay passa a usar `aws-lc-rs` como provedor criptográfico do `rustls`, com a feature `prefer-post-quantum`, e deixa de usar `ring`.**

Se aceita, o trabalho é:

1. `Cargo.toml`: no `rustls`, trocar a feature `ring` por `aws_lc_rs` (mais `prefer-post-quantum`), mantendo `default-features = false` e a versão exata. Conferir o que o `axum-server` com `tls-rustls-no-provider` exige.
2. `src/tls.rs`: `ring_provider()` vira o provedor do `aws-lc-rs`, e o `#[allow(deprecated)]` some. `tests/tls_reload.rs` acompanha.
3. `deny.toml`: confirmar que as licenças de `aws-lc-rs` e `aws-lc-sys` continuam dentro do `allow` (na 0.47.0 do `aws-lc-sys`: ISC, Apache-2.0, MIT, BSD-3-Clause, todas já permitidas e compatíveis com GPLv3). Versões antigas do `aws-lc-sys` traziam a licença OpenSSL, incompatível com GPLv3, então o `cargo deny` precisa checar a versão exata adotada.
4. Empacotamento ([ADR-0005](0005-empacotamento-binario-e-docker.md)): o `aws-lc-sys` compila bem mais C que o `ring`. O `Dockerfile` instala só `musl-dev` e o `release.yml` instala só `musl-tools`; provavelmente faltarão `cmake` e/ou `clang`, e o NASM no Windows (o `rustls` tem a feature `prebuilt-nasm`). **Não verificado** para a versão adotada.
5. Documentação: ADR-0004 `Superseded`, ADR-0001 com blockquote de revisão, `CLAUDE.md` (stack e a menção ao `ring`), `docs/arquitetura.md` e o `CHANGELOG.md`.

## Alternativas consideradas

- **Manter o `ring` com `#[allow(deprecated)]` (o estado atual).** Custo zero hoje, sem mudança de empacotamento, e mantém a coincidência com o `russh` do Porecatu. Não vira "decisão" só porque funciona: o relay fica sem PQ e dependente de a função depreciada continuar existindo. É a alternativa a bater se o ganho de PQ não justificar o custo de empacotamento.
- **`aws-lc-rs` (esta proposta).** É o provedor que o `rustls` agora recomenda e o único com PQ nas features atuais. Custo: toolchain de build maior, binário maior (não medido) e a primeira compilação do `aws-lc-sys` nos alvos musl só roda numa tag.
- **Provedor próprio (`CryptoProvider` montado à mão, com `ring` e um KEM PQ de outro crate).** Rejeitada de saída: implica manter código criptográfico de integração por conta própria, sem ganho sobre usar o provedor mantido pelo `rustls`.
- **TLS só no proxy reverso.** Tira o `rustls` do relay, mas o [ADR-0004](0004-tls-embutido-ou-atras-de-proxy.md) já rejeitou isso: o VPS limpo passaria a exigir um proxy.

## Consequências

### Positivas

- O relay negocia troca de chaves híbrida pós-quântica com quem a suporta.
- Sai o `#[allow(deprecated)]` e a dependência de uma função com prazo de validade.
- Acompanha a direção do `rustls`.

### Negativas

- Build mais pesado e toolchain de C maior no CI, no Docker e na release.
- Perde-se a coincidência de provedor com o Porecatu (ver Contexto).
- Mais um ADR e mais documentação para atualizar.

### Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Compilação do `aws-lc-sys` falha nos alvos musl na primeira tag | média (empacotamento nunca rodou) | médio | Exercitar o build musl e o `Dockerfile` antes de aceitar este ADR; não depender de descobrir na tag |
| Licença de uma versão do `aws-lc-sys` incompatível com GPLv3 | baixa | alto | `cargo deny` no CI com versão exata; conferir o texto da licença na versão adotada |
| Ganho de PQ nulo na prática (pontas não negociam, ou Noise não é PQ) | média | baixo | Verificar as duas pontas e a especificação do protocolo antes de aceitar |
| Binário e tempo de build crescem além do tolerável | média | baixo | Medir na R3 e registrar no ADR ao aceitar |

## O que falta para decidir

1. O Noise da [especificação do protocolo](https://github.com/porecatu/protocol) usa troca de chaves pós-quântica? Se não, qual é o plano do protocolo?
2. O host (Porecatu desktop) e o app Remote negociam o híbrido no TLS deles?
3. Medir: tamanho do binário e tempo de build com `aws-lc-rs` nos três SO e nos dois alvos musl.
4. Exercitar o empacotamento musl e o `Dockerfile` com o provedor novo.
