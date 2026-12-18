# Releases

Downloads oficiais dos aplicativos Android TV de Renan Luiz.

Cada aplicativo tem suas versões publicadas na aba [Releases](../../releases), com o APK e as notas de cada versão.

## Aplicativos

| Aplicativo | Descrição | Pacote |
| --- | --- | --- |
| Connect TV | Player de IPTV para Android TV: TV ao vivo, guia de programação (EPG), filmes e séries, perfis e favoritos. | `app.iptv.player` |
| Free My TV | Launcher para Android TV com prateleira de apps, timers da Alexa, Liquid Glass e screensaver com Google Fotos. | `io.freemytv` |

## Como instalar

1. Abra a aba [Releases](../../releases) e escolha a versão mais recente do aplicativo (as tags seguem o formato `<app>-v<versão>`, por exemplo `connecttv-v1.0.0`).
2. Baixe o arquivo `.apk` da seção Assets.
3. Instale no dispositivo:
   - **Pelo próprio aparelho:** use um app instalador de APK (como o Downloader) apontando para o link do arquivo e permita a instalação de fontes desconhecidas quando solicitado.
   - **Pelo computador, via adb:**
     ```
     adb connect <ip-da-tv>:5555
     adb install -r <arquivo>.apk
     ```

Atualizações são instaladas por cima da versão anterior (`adb install -r`), mantendo seus dados.

## Verificação

Cada release informa o hash SHA-256 do APK nas notas. Para conferir:

```
shasum -a 256 <arquivo>.apk
```

## Requisitos

- Android TV ou Google TV com Android 7.0 (API 24) ou superior (confira as notas de cada release).
- Permissão para instalar apps de fontes desconhecidas.

## Suporte

Encontrou um problema ou quer sugerir algo? Abra uma [issue](../../issues) informando o aplicativo, a versão e o modelo do dispositivo.

## Licença

Os aplicativos são distribuídos como estão, sem garantias. Consulte as notas de cada release para detalhes de licenciamento.
