# Muse — Crypto Radar (Android + Windows)

App do painel **Muse — Crypto Radar**, um diário público de varredura do mercado spot: setups em observação, vetos com motivos, breadth/regime e track record honesto. O app só exibe o painel — não calcula score, não dá sinais e não é recomendação de investimento. Painel ao vivo: https://musedevelopermit.github.io/muse-crypto-radar/

## Arquivos

| Arquivo | Versão | Tamanho | SHA-256 |
|---|---|---|---|
| `MuseCryptoRadar.apk` | 1.1 (versionCode 2) | 312.894 bytes | `770ee32e87d448bc19f9992c448c3d8b53a448d33691cd44729d4650bb303967` |
| `MuseCryptoRadar.exe` | 1.0 (Windows x86-64) | 7.279.104 bytes | `ca71d5151f601f7ae95ef2c7992563df35523f2b033bdf35c5b3cdda836306ab` |

- **Package Android:** `com.muse.cryptoradar` · Android mínimo 8.0 (API 26), alvo API 34
- **Permissões Android:** INTERNET, ACCESS_NETWORK_STATE (só isso)
- **Windows:** executável GUI x86-64 que abre o painel em janela própria usando o Microsoft Edge do sistema.

## Como funciona

- **Remoto primeiro:** com internet, carrega o painel ao vivo do site.
- **Fallback offline:** sem rede, carrega a cópia do painel embutida, com banner "Offline copy — data may be stale". Preços da cópia offline podem estar velhos; não trate como atuais.
- Botão de atualizar, diagnóstico simples (versão/última conexão) e ponte de exportação no Android.

## Windows (.exe)

Baixe `MuseCryptoRadar.exe` e execute. Não tem assinatura comercial, então o **SmartScreen do Windows vai avisar** na primeira abertura ("O Windows protegeu o computador") — clique em **Mais informações → Executar assim mesmo** se quiser prosseguir. Requer o Microsoft Edge instalado (padrão no Windows 10/11).

## Limitações honestas

- APK compilado/assinado/verificado (badging, assinatura, permissões) fora de aparelho físico; o primeiro teste real é a instalação.
- EXE verificado por inspeção do binário, sem teste em Windows real.
- Conteúdo do painel é diário de monitoramento, **não é recomendação de investimento**.

## Como instalar (Android)

1. Baixe o arquivo `.apk` desta pasta.
2. Toque no arquivo e permita "instalar apps desconhecidos" apenas para o app que abriu o download (navegador/gerenciador de arquivos).
3. Toque em **Instalar**. Como o app é assinado com chave própria e não vem da Play Store, o Play Protect pode avisar que é um app não reconhecido — esperado para APK fora da loja; use **Instalar mesmo assim** se quiser prosseguir.
4. Confira o SHA-256 acima antes de instalar, se quiser verificar a integridade do download.

Atualizações precisam ser assinadas com a mesma chave para instalar por cima sem desinstalar.
