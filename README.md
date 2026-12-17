# Poco Debloat — POCO C75 / HyperOS 3

![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)
![Release](https://img.shields.io/github/v/release/vaminc/poco_c75_Debloat?label=release)
![Android 16](https://img.shields.io/badge/Android-16%20(HyperOS%203.0)-3DDC84.svg)
![Sem root](https://img.shields.io/badge/root-n%C3%A3o%20necess%C3%A1rio-blue.svg)

Remove anúncios/telemetria da Xiaomi e apps pré-instalados da HyperOS no **POCO C75** — e restaura tudo em 1 toque — **sem PC e sem root**. Para outros usuários basta baixar e instalar os **dois APKs** desta pasta.

<p align="center">
  <img src="screenshot.png" alt="Poco Debloat conectado ao Shizuku" width="320" />
  &nbsp;&nbsp;
  <img src="screenshot_guide.png" alt="Guia: iniciar o Shizuku sem PC" width="320" />
</p>
<p align="center"><sub><b>Esquerda:</b> Poco Debloat conectado (27 removidos, 1 desativado). <b>Direita:</b> guia "Iniciar o Shizuku sem PC" exibido quando o Shizuku está parado.</sub></p>

## Download (Release v1.1.0)

- Página da release: **https://github.com/vaminc/poco_c75_Debloat/releases/tag/v1.1.0**
- Download direto:
  - [PocoDebloat-1.1.0.apk](https://github.com/vaminc/poco_c75_Debloat/releases/download/v1.1.0/PocoDebloat-1.1.0.apk)
  - [Shizuku-v13.6.0.apk](https://github.com/vaminc/poco_c75_Debloat/releases/download/v1.1.0/Shizuku-v13.6.0.apk)

## Aparelho para o qual foi criado

| Item | Valor |
|---|---|
| Modelo | **POCO C75 4G global** — `2410FPCC5G` |
| Codename / região | `lake_global` / **BR** |
| Sistema | **HyperOS 3.0** — `OS3.0.307.0.WGTMIXM`, **Android 16** |
| Interface | Smart Launcher 6 (usado nos testes); funciona em qualquer launcher |
| Observação | Lista de 28 pacotes montada e testada **neste modelo e ROM**. Outros POCO/Redmi/Xiaomi com HyperOS podem usar, mas nomes de pacotes variam por modelo/região/versão — confira com `Status` e use por sua conta e risco. |

## Conteúdo da pasta

```
debloat_poco/
├─ README.md                    # este arquivo
├─ LICENSE                      # licença MIT do PocoDebloat
├─ THIRD_PARTY_NOTICES.md       # avisos de Shizuku (Apache-2.0) e Shizuku-API (MIT)
├─ licenses/                    # textos completos das licenças de terceiros
├─ PocoDebloat-1.1.0.apk        # app com botões Remover tudo / Restaurar tudo / individual + guia sem PC
├─ Shizuku-v13.6.0.apk          # Shizuku (necessário para o app executar os comandos sem root)
├─ screenshot.png               # Poco Debloat conectado ao Shizuku
└─ screenshot_guide.png         # guia "Iniciar o Shizuku sem PC" exibido pelo app
```

Hash SHA-256:
- `PocoDebloat-1.1.0.apk`: `290E62955B1E6FABAA70825EBF20DEE9BF6F5854C070B2DD8325FC885FF7BFA4`
- `Shizuku-v13.6.0.apk`: `6E273AB0E991C4E79BC8B1BBB9B9DD739CCAC1A8712A541A214078886B7B790F`

---

## Como usar SEM PC (2 APKs, tudo pelo celular)

> É necessário ter o **Shizuku** porque um app comum não pode desinstalar/restaurar pacotes de sistema. O Shizuku pode ser iniciado **pelo próprio celular** com a Depuração sem fio do Android 11+ — sem computador. O **Poco Debloat 1.1.0** mostra esse passo a passo dentro do app quando o Shizuku não está rodando.

### 1. Instalar os dois APKs
Copie `Shizuku-v13.6.0.apk` e `PocoDebloat-1.1.0.apk` para o celular e instale (permita "instalar apps desconhecidos" no gerenciador de arquivos).

### 2. Ativar as Opções do desenvolvedor e a Depuração sem fio
1. Configurações → **Sobre o telefone** → toque **7×** em **Versão do HyperOS** (digite o PIN se pedir).
2. Configurações → **Configurações adicionais** → **Opções do desenvolvedor**.
3. Ative **Depuração sem fio** (o celular precisa estar no Wi-Fi; não precisa de PC na rede).
   - Dica: no Poco Debloat, o botão **"Opções do desenvolvedor"** abre essa tela direto.

### 3. Iniciar o Shizuku pelo celular
1. Abra o app **Shizuku**.
2. Em "Começar pela Depuração via Wireless", toque em **Pareamento**.
3. No Android, abra **Depuração sem fio** → **Emparelhar dispositivo com código de emparelhamento** (mostra um código de 6 dígitos).
4. Digite esse código na notificação do **Shizuku** (ou na janela do app).
5. Volte ao Shizuku e toque em **Começar**.
6. Se o HyperOS matar o Shizuku em segundo plano, coloque o Shizuku em "Sem restrições" de bateria e ative **Autostart** (Configurações do app Shizuku).

### 4. Autorizar e usar o Poco Debloat
1. Abra o **Poco Debloat**. Se o Shizuku ainda não estiver rodando, o app exibe o cartão **"Iniciar o Shizuku sem PC"** com os passos acima e o botão **"Abrir Shizuku"**.
2. Com o Shizuku rodando, toque em **"Autorizar Shizuku"** → **"Permitir o tempo todo"**.
3. Use:
   - **Remover tudo** → `pm uninstall -k --user 0` nos 28 pacotes ativos (se algum firmware recusar, tenta `pm disable-user --user 0`).
   - **Restaurar tudo** → `cmd package install-existing --user 0` + `pm enable --user 0`.
   - **Botão individual de cada linha** → remove/restaura só aquele app.
4. Depois de **reiniciar o celular**, o Shizuku para. Repita só o passo 3 (Depuração sem fio → Shizuku → Começar) e abra o Poco Debloat: ele reconecta sozinho.

Estado atual do POCO de teste: **Ativos: 0 • Removidos: 27 • Desativados: 1 (`com.xiaomi.scanner`)**.

---

## O que é removido (28 pacotes)

### Nível seguro — anúncios, telemetria e feedback (11)
| Pacote | Nome | Efeito |
|---|---|---|
| `com.miui.msa.global` | MSA Ads | remove os anúncios do sistema Xiaomi |
| `com.miui.analytics` | MIUI Analytics | para a coleta de uso/telemetria |
| `com.miui.daemon` | MIUI Daemon | para a coleta de estatísticas em segundo plano |
| `com.miui.bugreport` | Bug Report | não envia mais logs/relatos |
| `com.miui.miservice` | Serviços e Feedback | remove o app de suporte/feedback |
| `com.miui.android.fashiongallery` | Wallpaper Carousel | remove papéis de parede patrocinados |
| `com.miui.thirdappassistant` | Assistente de apps de terceiros | para recomendações |
| `com.facebook.appmanager` | Facebook App Manager | stub pré-instalado |
| `com.facebook.services` | Facebook Services | stub pré-instalado |
| `com.facebook.system` | Facebook System | stub pré-instalado |
| `com.google.android.feedback` | Google Feedback | telemetria Google |

### Opcionais — pré-instalados (17)
`com.xiaomi.glgm` (Centro de Jogos), `com.mi.global.shop` (Xiaomi Store), `com.xiaomi.mipicks` (GetApps), `com.mi.globalbrowser` (Mi Browser), `com.miui.videoplayer` (Mi Video), `com.miui.player` (Mi Music), `com.miui.cleaner` (Cleaner), `com.mi.globalminusscreen` (App Vault), `com.miui.backup`, `com.miui.qr` (Scanner QR), `com.xiaomi.scanner` (Scanner Xiaomi — desativado), `com.miui.yellowpage` (Yellow Pages / Caller ID), `com.google.android.apps.tachyon` (Google Meet), `com.google.android.videos` (Google TV), `com.google.android.apps.subscriptions.red` (Google One), `com.google.android.projection.gearhead` (Android Auto), `com.android.stk` (SIM Toolkit).

**Não são tocados:** Segurança (`securitycenter`, `securityadd`, `securitycore`, `guardprovider`), `com.miui.powerkeeper`, `com.xiaomi.account`, `com.xiaomi.xmsf` (Mi Push), `com.xiaomi.finddevice`, `com.xiaomi.discover`, AOD, câmera, galeria, relógio, calculadora, calendário, notas, Play Services, launcher etc.

## Restauração e limitações

- Tudo é reversível: os APKs continuam no sistema e são apenas "desinstalados para o usuário 0" (`pm uninstall -k --user 0`) ou desativados (`pm disable-user --user 0`).
- **Restaurar tudo** recupera **26 dos 28**. `com.miui.android.fashiongallery` (Wallpaper Carousel) e `com.mi.global.shop` (Xiaomi Store) eram data-apps e **não voltam** com `install-existing` (só reinstalando o APK original ou reset de fábrica).
- Se você usa Android Auto, Google One, Meet, Google TV ou Mi Browser, toque em **Restaurar** na linha do pacote correspondente.
- Atualizações da HyperOS (OTA) podem trazer apps removidos de volta: basta abrir o **Poco Debloat** e tocar em **Remover tudo** de novo.
- O app **não precisa de PC**; o Shizuku é a única dependência e é iniciado pelo próprio celular via Depuração sem fio.

## Licença e créditos

- **PocoDebloat** (APK, scripts e documentação próprios): **MIT License** — Copyright (c) 2026 vaminc. Veja [`LICENSE`](LICENSE).
- **Shizuku** (APK redistribuído sem alterações nos Releases): **Apache License 2.0** — RikkaApps. Veja [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) e [`licenses/Shizuku-Apache-2.0.txt`](licenses/Shizuku-Apache-2.0.txt).
- **Shizuku-API** (biblioteca compilada no PocoDebloat): **MIT License** — Copyright (c) 2021 RikkaW. Veja [`licenses/Shizuku-API-MIT.txt`](licenses/Shizuku-API-MIT.txt).
- **Lista de pacotes:** curada com referência em [Prune Debloater](https://github.com/cyb3rl00m/prune-debloater) (GPL-3.0), [XiaomiUtilityTool](https://github.com/Bortokox/XiaomiUtilityTool), [MiDebloat-Remover](https://github.com/myruldev/MiDebloat-Remover) (MIT) e [hyperos-debloater](https://github.com/ovsky/hyperos-debloater) (MIT), cruzada com os pacotes instalados neste POCO C75.

Uso pessoal; não afiliado à Xiaomi/POCO. Use por sua conta e risco.
