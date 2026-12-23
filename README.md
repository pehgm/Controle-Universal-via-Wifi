# Controle Universal (Android)

Aplicativo Android nativo de **controle remoto universal via Wi-Fi**, construído com foco em **zero propaganda**, baixa latência e interface escura minimalista inspirada em um controle físico.

Desenvolvido em **Kotlin + Jetpack Compose**, o app descobre Smart TVs automaticamente na rede local (SSDP/UPnP e mDNS) e também permite adicionar dispositivos manualmente por IP.

## Download e instalação

O APK pronto para instalar está disponível na aba **Releases** deste repositório:

1. Acesse a aba **[Releases](https://github.com/SEU-USUARIO/SEU-REPOSITORIO/releases)** no GitHub.
2. Na versão mais recente, baixe o arquivo **`Controle Universal.apk`**.
3. No celular Android, abra o arquivo baixado e permita a instalação de fontes desconhecidas (se solicitado).
4. Conecte o celular e a TV na **mesma rede Wi-Fi** e abra o app.

## Principais recursos

- **Sem anúncios, sem rastreamento e sem cadastro** — comunicação 100% direta na rede local (LAN).
- **Descoberta automática** via **SSDP/UPnP** e **mDNS/DNS-SD**, além de **adição manual por IP**.
- **Design escuro minimalista** com feedback tátil (haptic feedback), D-Pad circular, botões de Volume/Canal, barra de mídia e teclado numérico.
- **Persistência local** das TVs salvas e tokens de pareamento usando DataStore.
- **Arquitetura modular de drivers**, facilitando o suporte a novos protocolos e marcas.

## TVs e protocolos suportados

| Marca / Plataforma | Protocolo | Porta padrão | Pareamento |
| --- | --- | --- | --- |
| **Roku / Roku TV** (TCL, AOC, Philco, Semp, Express) | HTTP ECP | `8060` | Não requer* |
| **Samsung (Tizen 2016+)** | WebSocket (WSS/WS) | `8002` / `8001` | Confirmação na TV |
| **LG (webOS)** | SSAP WebSocket + Pointer | `3001` / `3000` | Confirmação na TV |
| **Android TV / Google TV** (TCL, Sony, Philips, Xiaomi, Chromecast) | Remote Protocol v2 | `6466` | PIN na tela *(estrutura base)* |
| **Sony Bravia** | IRCC-IP (SOAP HTTP) | `80` | PSK opcional |
| **Philips** | JointSpace (JSON HTTP/HTTPS) | `1925` / `1926` | Não requer (v1) |

> *Em TVs com **Roku OS 14.1+**, se os comandos retornarem `HTTP 403`, ative na TV: **Configurações → Sistema → Configurações avançadas do sistema → Controle por aplicativos móveis → Acesso à rede → Ativado** (ou **Permissivo**, caso esteja em sub-redes diferentes).

## Stack e arquitetura

- **Linguagem:** Kotlin
- **UI:** Jetpack Compose + Material 3
- **Rede:** OkHttp (HTTP/WebSocket) + `NsdManager` (mDNS) + `DatagramSocket` (SSDP)
- **Estado e persistência:** ViewModel, StateFlow, Coroutines e DataStore Preferences
- **SDK:** Android `minSdk 26` / `targetSdk 35`

## Como compilar

```powershell
# No Windows
.\gradlew.bat assembleDebug
```

O APK de debug é gerado em `app/build/outputs/apk/debug/`.

## Próximos passos (roadmap)

- Finalizar handshake TLS mútuo completo (certificado cliente X.509) para Android TV / Google TV.
- Teclado do celular para digitar diretamente na TV.
- Modo touchpad / cursor para navegação.
- Atalhos rápidos para apps (YouTube, Netflix, Prime Video, etc.).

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

