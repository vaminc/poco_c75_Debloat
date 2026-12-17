# Avisos de terceiros / Third-Party Notices

Este repositório distribui o APK **PocoDebloat** (código próprio, licenciado sob MIT — veja `LICENSE`) e redistribui, sem modificações, o APK oficial do **Shizuku** nos Releases.

## Shizuku (APK) — Apache License 2.0

- Projeto: **RikkaApps/Shizuku** — https://github.com/RikkaApps/Shizuku
- Versão redistribuída: **v13.6.0** (`Shizuku-v13.6.0.apk`, arquivo original sem alterações)
- Licença: **Apache License, Version 2.0**
- Copyright: RikkaApps / RikkaW e contribuidores.
- Cópia integral da licença: [`licenses/Shizuku-Apache-2.0.txt`](licenses/Shizuku-Apache-2.0.txt)
- O APK do Shizuku **não** é relicenciado sob MIT; continua sob Apache-2.0.

## Shizuku-API — MIT License

- Projeto: **RikkaApps/Shizuku-API** — https://github.com/RikkaApps/Shizuku-API
- Versão usada na compilação: **13.1.5** (artefatos `api`, `provider`, `aidl`, `shared` empacotados dentro de `PocoDebloat-1.1.0.apk`)
- Licença: **MIT License** — Copyright (c) 2021 RikkaW
- Cópia integral da licença: [`licenses/Shizuku-API-MIT.txt`](licenses/Shizuku-API-MIT.txt)

## Referências para a lista de pacotes

A lista de 28 pacotes foi curada a partir dos projetos abaixo, cruzada com os pacotes instalados no aparelho de teste. Apenas nomes de pacotes/dados factuais foram usados como referência; nenhum código-fonte desses projetos foi copiado para o PocoDebloat.

- **Prune Debloater** (cyb3rl00m/prune-debloater) — GPL-3.0 — regras Xiaomi (`rules/xiaomi.json`)
- **XiaomiUtilityTool** (Bortokox/XiaomiUtilityTool) — lista de bloat/ADS
- **MiDebloat-Remover** (myruldev/MiDebloat-Remover) — MIT — listas `DEBLOAT_PKGS` / `OPTIONAL_PKGS`
- **hyperos-debloater** (ovsky/hyperos-debloater) — MIT — `services.json` / Fase 1
