# Controle Universal (Android)

*by pehgm*

Aplicativo Android nativo de **controle remoto universal via Wi-Fi**, construído com foco em **zero propaganda**, baixa latência, segurança na rede local e interface escura minimalista inspirada em um controle físico.

Desenvolvido em **Kotlin + Jetpack Compose**, o app descobre Smart TVs automaticamente na rede Wi-Fi (SSDP/UPnP e mDNS), também permite adicionar dispositivos manualmente por IP e mantém a TV pareada mesmo quando a tela do celular é bloqueada.

## Download e instalação

O APK **Release assinado** (~1,7 MB, otimizado e ofuscado com R8) está disponível na aba **Releases** deste repositório:

1. Acesse a aba **[Releases](https://github.com/SEU-USUARIO/SEU-REPOSITORIO/releases)** no GitHub.
2. Na versão mais recente, baixe o arquivo **`Controle Universal.apk`**.
3. No celular Android, abra o arquivo baixado e permita a instalação de fontes desconhecidas (se solicitado).
4. Conecte o celular e a TV na **mesma rede Wi-Fi** e abra o app.

## Principais recursos

- **Sem anúncios, sem rastreamento e sem cadastro** — comunicação 100% direta na rede local (LAN).
- **Tela inicial animada (Splash Screen)** com identidade visual própria (*by pehgm*) enquanto a busca de TVs já inicia em segundo plano.
- **Descoberta automática** via **SSDP/UPnP** (com decodificação de nomes XML) e **mDNS/DNS-SD**, além de **adição manual por IP**.
- **Pareamento por código (PIN):**
  - **LG (webOS):** código de **8 dígitos** exibido na TV (`ssap://pairing/setPin`), com fallback automático para confirmação na tela (`PROMPT`).
  - **Android TV / Google TV:** handshake **TLS mútuo completo (certificado cliente X.509 no Android Keystore)**, código de **6 caracteres hexadecimais** e keepalive/ping contínuo.
- **Reconexão automática ao bloquear/desbloquear a tela** — o app preserva os tokens salvos (`authToken` / `client-key`), não despareia quando o celular entra em espera e reconecta silenciosamente ao voltar.
- **Pop-up flutuante e notificação silenciosa de status** — exibe o **modelo da TV** e a condição em tempo real (com botão de sino no topo para **ativar/desativar** quando quiser):
  - 🟢 **Conectado**
  - 🟡 **Ausente** *(tela bloqueada / segundo plano / reconectando)*
  - 🔴 **Desconectado**
- **Controle de volume pelos botões físicos do celular** — enquanto a tela do controle está aberta, os botões `VOL +` e `VOL -` do aparelho aumentam e diminuem o volume da TV diretamente (com feedback tátil e suporte a manter pressionado).
- **Teclado do celular para digitar na TV** — envio direto de texto para campos de busca e login (Roku, Android TV / Google TV, LG webOS e Samsung Tizen).
- **Atalhos rápidos para apps** — barra horizontal com **YouTube**, **Netflix**, **Prime Video**, **Disney+**, **Max**, **Spotify** e **Globoplay**.
- **Design escuro minimalista** com feedback tátil (haptic feedback), D-Pad circular, botões de Volume/Canal, barra de mídia e teclado numérico.
- **Persistência local** das TVs salvas e tokens de pareamento usando DataStore Preferences.

## TVs e protocolos suportados

| Marca / Plataforma | Protocolo | Porta padrão | Pareamento |
| --- | --- | --- | --- |
| **Roku / Roku TV** (TCL, AOC, Philco, Semp, Express) | HTTP ECP | `8060` | Não requer* |
| **Samsung (Tizen 2016+)** | WebSocket (WSS/WS) | `8002` / `8001` | Confirmação na TV |
| **LG (webOS)** | SSAP WebSocket + Pointer | `3001` / `3000` | Código PIN (8 dígitos) ou confirmação na TV |
| **Android TV / Google TV** (TCL, Sony, Philips, Xiaomi, Chromecast) | Remote Protocol v2 | `6466` / `6467` | Código PIN (6 caracteres, TLS mútuo X.509) |
| **Sony Bravia** | IRCC-IP (SOAP HTTP) | `80` | PSK opcional |
| **Philips** | JointSpace (JSON HTTP/HTTPS) | `1925` / `1926` | Não requer (v1) |

> *Em TVs com **Roku OS 14.1+**, se os comandos retornarem `HTTP 403`, ative na TV: **Configurações → Sistema → Configurações avançadas do sistema → Controle por aplicativos móveis → Acesso à rede → Ativado** (ou **Permissivo**, caso esteja em sub-redes diferentes).

## Segurança e privacidade

- **Escopo estrito de rede local (`NetworkGuard`):** aplicado em todos os drivers, no mDNS e no SSDP — bloqueia conexões HTTP/WS, portas inválidas e certificados autoassinados fora de faixas privadas RFC 1918 / link-local (proteção contra SSRF).
- **Sanitização e limites anti-abuso:** codificação de token na URL WebSocket (Samsung), proteção contra injeção de header CRLF no `X-Auth-PSK` (Sony), limite de tamanho no `sendText`, no nome mDNS e de **256 KB** no XML UPnP.
- **Redirecionamentos HTTP/SSL desativados** no `OkHttp`.
- **Backups desativados** (`allowBackup="false"` e `data_extraction_rules.xml`) para proteger tokens de pareamento e PSK salvos localmente.
- **Android Keystore:** chave privada RSA-2048 do cliente Android TV armazenada diretamente no cofre do sistema.
- **Ofuscação e redução com R8/ProGuard:** builds `release` assinadas, minificadas, sem logs de debug (`Log.v/d/i`) e com classes ofuscadas.

## Stack e arquitetura

- **Linguagem:** Kotlin
- **UI:** Jetpack Compose + Material 3
- **Rede:** OkHttp (HTTP/WebSocket) + `NsdManager` (mDNS) + `DatagramSocket` (SSDP) + `SSLSocket` (mTLS)
- **Estado e persistência:** ViewModel, StateFlow, Coroutines, Lifecycle e DataStore Preferences
- **SDK:** Android `minSdk 26` / `targetSdk 35`

## Próximos passos (roadmap)

- Modo touchpad / cursor para navegação.

## Apoie o projeto (Donate via Pix)

Este app é gratuito e **100% sem propagandas**. Se ele te ajudou e quiser apoiar o desenvolvimento, você pode fazer um Pix de qualquer valor:

<p align="center">
  <img src="assets/pix-qrcode.png" alt="QR Code Pix" width="220" />
</p>

**Pix Copia e Cola:**

```text
00020126580014br.gov.bcb.pix0136fb5a1a47-9592-4ab8-9f10-7c837d4aa9a25204000053039865802BR5913Pedro Giudice6009Sao Paulo62240520daqr10085274141651906304BB01
```

Obrigado pelo apoio! ❤️
