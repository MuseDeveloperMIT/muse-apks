# Muse — Crypto Radar (app Android)

App Android do painel Muse — Crypto Radar (híbrido remoto-primeiro com
fallback embutido). O app só exibe o painel — não calcula score nem veto
por conta própria; o painel é a única fonte da verdade.

- **Arquivo:** `MuseCryptoRadar.apk` (321.086 bytes)
- **SHA-256:** `60f706e94e43d513143044b8201db532fb3666a5f3f9a1054a5865e9fb939089`
- **Package:** `com.muse.cryptoradar` · **Versão:** 1.4.0 (versionCode 6)
- **Android:** mínimo 8.0 (API 26), alvo API 34
- **Site ao vivo:** https://musedevelopermit.github.io/muse-crypto-radar/

> **v1.4.0 (2026-12-20):** novo Bubble Map com **todas as criptos**
> do grupo/fonte ativo (contador “X de Y”, agrupado por quote em All
> quotes). Dá para **arrastar qualquer bolha para qualquer lugar** do
> mapa (mouse ou toque), fixar onde soltar e salvar o layout só no
> aparelho, por fonte/quote; bolha movida mantém marcador fantasma e o
> mapa avisa “Custom layout — bubble placement is not data”.
> **Clique duplo / toque duplo** numa cripto abre o **heatmap de todas**
> junto dos dados completos da selecionada (drawer no desktop, folha
> inferior no celular), com tiles clicáveis, métrica de cor 24h ou score,
> mini-heatmap de métricas, sparkline e níveis de referência quando
> pontuada. Pan, zoom com roda/pinch, física de colisão opcional,
> reset de layout e teclado incluídos. Instala por cima da anterior.
>
> **v1.3.0 (2026-12-20):** redundância real de fontes no painel e nos
> apps, com **seletor de fonte** visível (Auto / Binance / Kraken /
> Coinbase). No **Auto** (padrão), Binance é a fonte primária e só sai de
> cena se ficar indisponível (timeout, rede/CORS, HTTP 403/418/429/5xx,
> dado inválido ou velho) — aí Kraken, depois Coinbase, assumem o scan
> inteiro, rotulados como fallback/degradado, sem misturar universos nem
> metodologias de breadth. Se você fixar uma fonte manual, a escolha fica
> salva no app e é respeitada: se ela cair, o painel avisa, mostra a idade
> do último dado bom e oferece voltar ao Auto — sem troca silenciosa
> (fallback em modo manual só com o toggle ligado por você). Instala por
> cima da versão anterior (mesmo pacote e mesma chave).

## Instalação no seu celular

1. Baixe o `MuseCryptoRadar.apk` para o celular (ou abra o arquivo direto
   do app onde você o recebeu).
2. Toque no arquivo. O Android vai pedir permissão para "instalar apps
   desconhecidos" a partir daquele app (navegador/gerenciador de arquivos):
   permita só para essa instalação.
3. Toque em **Instalar**. Como o app é assinado com chave própria (não é
   da Play Store), o Play Protect pode mostrar um aviso de app não
   reconhecido — é esperado para APK fora da loja; toque em
   **Instalar mesmo assim** se quiser prosseguir.
4. Abra **Muse Crypto Radar** na gaveta de apps. Com internet, ele carrega
   o painel ao vivo do site.

Atualizações futuras precisam ser assinadas com a mesma chave para
instalar por cima desta versão sem desinstalar.

## Como funciona

- **Remoto primeiro:** ao abrir, o app carrega o painel ao vivo de
  `musedevelopermit.github.io`. Links para fora desse domínio abrem no
  navegador do celular; páginas do painel ficam dentro do app.
- **Fallback offline:** sem rede, ou se o site falhar (erro de conexão,
  HTTP 4xx/5xx, erro de certificado), o app carrega a cópia do painel
  embutida no APK, com a mesma origem do site — então o `localStorage`
  (ex.: watchlist) é o mesmo nos dois modos. Nesse modo aparece um banner
  fixo no rodapé: **"Offline copy — data may be stale"**. Preços/stats da
  cópia offline podem estar velhos; não trate como atuais.
- **Barra no topo:** barra nativa compacta (48dp) no fluxo da tela, com
  título, botão **Refresh** e menu **⋮** (Diagnostics / Open in browser).
  Nada flutua sobre o painel — nenhum botão esconde preço ou dado.
- **Atualizar:** botão **Refresh** na barra do topo recarrega o
  site ao vivo ignorando o cache HTTP. Também dá para **puxar para baixo
  a partir do topo da página** (pull-to-refresh próprio, sem biblioteca
  externa): o gesto só engaja com a página rolada até o topo e começando
  na faixa superior da tela, para não conflitar com arrastar o bubble
  map. Se estiver sem rede, o Refresh avisa e mantém a cópia offline.
- **Diagnóstico:** menu **⋮ → Diagnostics** mostra versão, package, origem
  atual (remoto ou cópia offline + motivo), URL atual, estado da rede e
  data/hora da última conexão bem-sucedida com o site.
- **Voltar:** o botão voltar navega no histórico do painel antes de sair
  do app.
- **Exportar CSV/JSON:** os botões Export do painel funcionam no app: o
  arquivo é salvo no cache interno e aberto na folha de compartilhamento
  (share sheet) do Android — dá para salvar no Drive/Arquivos ou enviar.
  Por baixo, é a ponte `window.MuseRadarBridge.exportFile(name, mime, data)`
  (aceita base64, data URL ou texto; há também `exportText`/`exportBase64`).

## Permissões (só duas)

| Permissão | Para quê |
|---|---|
| `INTERNET` | Carregar o painel ao vivo e os dados de mercado |
| `ACCESS_NETWORK_STATE` | Saber se há rede para escolher entre site ao vivo e cópia offline |

Nenhuma outra permissão: sem localização, contatos, armazenamento,
notificações ou câmera. O export usa o cache interno + share sheet, sem
permissão de armazenamento.

## Verificação feita neste computador

- `aapt dump badging`: package `com.muse.cryptoradar`, versionCode 6,
  versionName 1.4.0, `sdkVersion 26`, `targetSdkVersion 34`, label
  "Muse Crypto Radar", atividade inicial `MainActivity`, ícone adaptativo.
- `aapt dump permissions`: exatamente `INTERNET` +
  `ACCESS_NETWORK_STATE`.
- `apksigner verify`: assinatura válida (esquemas v2 e v3, 1 signatário).
- `zipalign -c 4`: OK.
- Conteúdo do APK: `classes.dex`, ícones (legado quadrado/redondo em 5
  densidades + adaptativo) e `assets/panel.html` (178.565 bytes, idêntico
  ao `index.html` atual do site na hora do build).
- Tamanho final: 321.086 bytes; SHA-256 acima. Assinatura com a mesma
  chave das versões anteriores (certificado SHA-256
  `5eed9ec3580fd1018516c87c6382c28a5d9f102ef8d6a9ad59c35fb4dc23200d`),
  então instala por cima da versão anterior.

Não verificado nesta versão: instalação e teste físico do Bubble Map
(arrastar/double-tap) no seu celular; a lógica foi testada em Chromium
headless com fixture de 1.400 pares, drag/persistência/reset, clique
simples/duplo, double-tap mobile 390px, busca, troca de quote/fonte e
teclado (19/19 PASS), além do QA do painel (203 PASS / 0 FAIL).

## Reconstruir (fontes)

Fontes e script reproduzível em `~/workspace/android/muse-crypto-radar/`
(Java puro, build manual com aapt2/d8/apksigner, sem Gradle e sem
bibliotecas externas):

```bash
cd ~/workspace/android/muse-crypto-radar
./build.sh                     # embute o index.html atual do site
./build.sh caminho/index.html  # embute um painel específico
```

A chave de assinatura própria e a senha ficam só na pasta de fontes,
fora do APK — não publique nem compartilhe esses arquivos; sem a mesma
chave, uma versão nova não instala por cima desta.

---

# Muse — Crypto Radar (app Windows)

Launcher Windows do mesmo painel (launcher Go + Edge `--app`). Sem cálculo
local de score e sem dados pessoais — o painel é a única
fonte da verdade. Educacional apenas, não é recomendação de investimento.

- **Arquivo:** `MuseCryptoRadar.exe` (7.318.528 bytes), também em
  `MuseCryptoRadar-windows.zip` (exe + README)
- **SHA-256:** `7f0bfd27f8b52b623dea5194a4007fa45f9930b6bb4e35ae4b8a564ecfa3290c`
- **Versão:** 1.4.0 (ProductName "Muse Crypto Radar", ícone da marca)
- **Requisitos:** Windows 10/11 64-bit + Microsoft Edge (vem com o
  Windows). Sem instalar nada: é só executar o `.exe` (dá para fixar na
  barra de tarefas ou criar atalho). Perfil e log de diagnóstico em
  `%LOCALAPPDATA%\MuseCryptoRadar`.

## Como funciona (Windows)

- **Remoto primeiro:** se o site do painel responder, o app abre o painel
  ao vivo em janela própria do Edge (`--app`, 1280×860), com perfil
  dedicado em `%LOCALAPPDATA%\MuseCryptoRadar`, separado da sua navegação
  normal no Edge.
- **Fallback offline:** sem rede, ou sem Edge instalado, o app sobe um
  servidor HTTP local (`127.0.0.1`, porta estável 17341 quando livre —
  assim a escolha do seletor de fonte e a watchlist persistem no perfil
  do app — com porta efêmera de reserva) servindo a cópia
  do painel embutida no `.exe`, com banner fixo no topo:
  **"Offline copy — data may be stale"**. Abre no Edge `--app` ou, sem
  Edge, no navegador padrão. A cópia offline não tem stats de track
  record (números velhos nunca aparecem como atuais). Voltou a internet?
  Feche e reabra o app para pegar o painel ao vivo.
- **Erro claro:** se nenhum navegador abrir, aparece uma mensagem
  explicando o problema e o endereço do painel — nunca tela branca
  silenciosa. O log em `%LOCALAPPDATA%\MuseCryptoRadar\launcher.log`
  registra qual caminho foi tomado.

## Aviso do SmartScreen (sem assinatura comercial)

O `.exe` **não tem assinatura digital comercial**, então o Windows
SmartScreen provavelmente mostra "O Windows protegeu o seu PC" na
primeira execução. Isso acontece com qualquer programa sem assinatura de
editor conhecido; não significa por si só que o arquivo é malicioso, mas
só continue se baixou de fonte confiável e o SHA-256 acima conferir.
Para executar: **Mais informações → Executar assim mesmo**.

Conferir o hash no PowerShell, na pasta do arquivo:

```powershell
Get-FileHash .\MuseCryptoRadar.exe -Algorithm SHA256
```

O resultado tem que ser idêntico ao SHA-256 acima; se não for, não
execute e baixe de novo da fonte original.

> **Sem teste em Windows real:** este `.exe` foi compilado neste Linux
> (cross-compile Go) e verificado por inspeção do executável (formato PE,
> ícone/versão embutidos, strings) + testes da lógica do launcher com
> navegador falso. **Ainda não rodou num Windows de verdade** — o primeiro
> uso é o teste real. No fallback sem Edge, o servidor local desliga após
> 30 min de página ociosa (a página já carregada continua funcionando; só
> recarregar exigiria reabrir o app).

## Reconstruir (fontes Windows)

Fontes e build reproduzível em `~/workspace/windows/muse-crypto-radar/`:

```bash
cd ~/workspace/windows/muse-crypto-radar
./build.sh                     # embute o index.html atual do site
./build.sh caminho/index.html  # re-embute um painel específico
```
