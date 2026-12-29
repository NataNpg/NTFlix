# CLAUDE.md — NTFlix

Contexto do repositório para assistentes (Claude Code). Sem credenciais: a senha da keystore de build não é versionada.

## Sobre o projeto

- **NTFlix** — aplicativo de streaming IPTV para Android, Android TV, Fire TV e TV Box.
- Package `com.ntflix.tv`, launcher `com.turboflix.tv.MainActivity`, label "NTFlix".
- App nativo (sem WebView para o catálogo), com player próprio e interface para controle remoto.
- Base decodificada com apktool 2.11.1; o código original é ofuscado por R8, então ajustes no app são feitos direto no smali, com um dex custom (`com/ntflix/tv/pairing`) injetado no APK final.
- **Versão atual:** 1.0.36 (versionCode 37).

## Este repositório

```
README.md          apresentação do app (banner, prints, funcionalidades)
docs/banner.png    banner do topo
docs/home.png      print — Início
docs/em-alta.png   print — Em alta
docs/series.png    print — Séries
docs/filmes.png    print — Filmes
docs/ordenacao.png print — diálogo de ordenação
```

Aqui ficam apenas documentação e imagens. O projeto de engenharia (apktool/smali/keystore) fica no workspace local de desenvolvimento e **não** é versionado neste repositório.

## Funcionalidades documentadas

- Em alta com ranking real misturando filmes e séries.
- Catálogos completos de Séries e Filmes, com categorias do provedor.
- Busca, Minha lista e Continuar assistindo.
- Ordenação por Recentes ou Título (persistida).
- Player nativo, HD/4K conforme o provedor, controle dos pais.
- Suporte via WhatsApp com QR Code.
- Login único com playlist persistida.

## Pipeline de build (workspace local, não versionado)

JDK 21, build-tools 36.0.0, Git Bash com `MSYS_NO_PATHCONV=1`:

```bash
java -jar tools/apktool.jar b apktool -o build/NTFlix-unsigned-<v>.apk
cp build/NTFlix-unsigned-<v>.apk build/tmp.apk
jar uf build/tmp.apk -C build classes3.dex
"$BT/zipalign.exe" -f -p 4 build/tmp.apk build/aligned.apk
"$BT/apksigner.bat" sign --ks build/ntflix.keystore \
  --ks-pass env:NTFLIX_KS_PASS --key-pass env:NTFLIX_KS_PASS \
  --ks-key-alias ntflix --out build/NTFlix-<v>.apk build/aligned.apk
```

- A senha da keystore vem de variável de ambiente local (`NTFLIX_KS_PASS`); nunca commitar nem documentar o valor.
- Usar sempre a mesma keystore, para permitir atualização por cima sem desinstalar.
- Conferir antes de entregar: `aapt2 dump badging` (versão) e `apksigner verify --print-certs` (assinatura).

## Mapa do código (referência para o workspace local)

| Arquivo | Papel |
|---|---|
| `smali/t8.smali` | Catálogo base; `m` = modo (`launches` = Em alta), `f` = RecyclerView de chips |
| `smali/d20.smali` | Página Em alta; monta título, subtítulo e heading |
| `smali/y10.smali` | Monta os chips; guard de `launches` limita Em alta a Todos/Favoritos/Continuar assistindo |
| `smali/qs0.smali` | Clique nos chips; redireciona `launches` para `MainActivity.f("trending", false)` |
| `smali/b20.smali` | Lambda do chip selecionado |
| `pairing-src/.../Playback.java` | Limite do ranking (120 itens) |

Strings de versão a atualizar a cada release: `apktool.yml`, `smali/x0.smali` e `smali/iu.smali` ("Sobre · NTFLIX 1.0.x").

## Invariantes

- Player nativo (sem player externo), Em alta com ranking, chips de Em alta reduzidos.
- Abas Séries/Filmes com catálogo completo e todos os chips.
- Ordenação Recentes/Título persistida.
- Suporte WhatsApp com QR e telefone na tela Conta e Suporte.
- Playlist persistente entre aberturas.

## Segurança — regras invioláveis

- Nunca extrair, logar ou compartilhar credenciais da playlist (usuário/senha Xtream), `encrypted`, `session_key`, `signature` ou `support_account`.
- Nunca publicar conteúdo de `preferences.xml` do aparelho.
- Nunca publicar prints da tela **Configurações → Conta** (expõe usuário, servidor e ID do dispositivo). Prints de catálogo são seguros.
- Não manter credenciais pré-preenchidas após redirecionamento no login.
- Publicação apenas com o login do próprio mantenedor; nunca extrair tokens.

## Testes e evidência

- Instalar e abrir no emulador/aparelho antes de afirmar que algo funciona.
- Prova real: screenshot + logcat sem `FATAL`/`AndroidRuntime`.
- No logcat, linhas `Filter kind=... items=N` comprovam a contagem de cada catálogo.

## Estilo

- PT-BR, respostas curtas e diretas, com evidência concreta.
- Mudanças mínimas e cirúrgicas; não refatorar além do necessário.
- Design intencional, sem aparência de template genérico.
