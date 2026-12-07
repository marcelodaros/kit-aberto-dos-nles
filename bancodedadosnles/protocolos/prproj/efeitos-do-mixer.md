# PRPROJ — Os efeitos do Track Mixer (ler sem abrir o Premiere)

Medido no Premiere Pro **26.0.2**, macOS, 2026-11-25, num projeto real (episódio de podcast com 3 vozes, submix e
master). Lido de uma cópia do `.prproj`; nada foi escrito.

## Onde está

```
Sequence › TrackGroups › AudioTrackGroup
  ├─ Tracks › AudioClipTrack › AudioTrack
  │     ├─ ComponentOwner › Components → AudioComponentChain
  │     │      └─ [AudioFilterComponent…] + AudioFader + AudioMeter     (efeitos na ordem do insert, depois o fader)
  │     ├─ Panner → StereoToStereoPanProcessor (param "Balance", 0,5 = centro)
  │     └─ Assign  = ID da submix para onde a track sai (ausente = master)
  ├─ MasterTrack   → AudioMixTrack
  └─ SubMixTracks  → AudioMixTrack (o ID dela é o que aparece no Assign das tracks)
```

`confirmado`: o efeito é identificado por `FilterMatchName` (um GUID, não o nome):

| FilterMatchName | efeito (deduzido pelos nomes dos parâmetros) |
|---|---|
| `8edcd326-33de-4a4d-985b-f1bf48ed1427` | Parametric Equalizer |
| `1eee85a7-3087-439e-906d-dc6204330e25` | Dynamics (AutoGate, Compressor, Expander, Limiter) |
| `43f746b7-b34e-402b-8fb4-479cf3466264` | Loudness Meter |
| `f14fee7d-…` (no clipe) | volume por canal (params `Left`/`Right`, `Link Sliders`) |

## Os valores dos parâmetros são NORMALIZADOS (0–1)

`AudioComponentParam.CurrentValue` (ou o 2º campo de `StartKeyframe`) guarda o valor de 0 a 1, não em dB/ms.
**Param sem valor nenhum = valor padrão** (não é "desligado"). O `UnitsString` diz a unidade de exibição.

### Dynamics: os valores reais estão no `OpaqueData` — `confirmado` (6 tracks conferidas na janela do efeito)

O `OpaqueData` do Dynamics é um struct binário little-endian de 60 bytes, sem alinhamento:

```
<I ? ffff ? fffff ? ff ? ff
 hdr(0x12)
 AutoGate:   ligado, limiar dB, ataque ms, release ms, hold ms
 Compressor: ligado, limiar dB, razão (x:1), ataque ms, release ms, make-up dB
 Expander:   ligado, limiar dB, razão
 Limiter:    ligado, limiar dB, release ms
```

As duas codificações batem em 6 tracks de faixas diferentes, com as faixas de normalização:
AutoGate limiar −60…0 · ataque 0,1…10 ms · release 50…500 ms · Compressor razão 1…8 · ataque 0,1…10 ms ·
release 10…500 ms · make-up 0…24 dB · Limiter limiar −60…0. (Ex.: make-up 0,4583 × 24 = 11,0 no binário.)
O que teria refutado: um único par binário × normalizado, ou um valor da janela do efeito, que não batesse — não
houve (6 janelas, todos os campos: AutoGate/Compressor/Expander/Limiter ligados ou não, limiares, tempos, make-up).

### Parametric Equalizer: `confirmado` (conferido na janela do efeito, 2 tracks, 14 valores)

O `OpaqueData` da EQ é um XML com a mesma lista NORMALIZADA (`ParamList`), sem valor em Hz/dB. A conversão:

| parâmetro | fórmula |
|---|---|
| frequências (bandas, shelves, HP/LP) | `f = 20 + v × (Nyquist − 20)` Hz, linear: **22030** numa sequência de 44,1 kHz, **23980** numa de 48 kHz (🆕 2026-12-07, 26.0.2 Mac: 200/350/1800/6000/16000 Hz exatos com 23980; com 22030 saíam 8 % baixos) |
| ganho das bandas e shelves | `dB = (v − 0,5) × 96` (±48 dB) |
| largura (`EQ Band n Bandwidth`, modo Width) | `v × 10000` Hz |
| ganho de saída (`Gain`) | 0,6667 = 0 dB (conferido no slider; a faixa inteira não foi medida) |

Na tela: 390 Hz −3,3 dB w195,2 · 2951 Hz −4,7 dB w1735,8 · 8830 Hz −3,9 dB w4414,8 · 1532 Hz −7,4 dB w1276,9 ·
800 / 12800 / 18000 / 40 Hz — tudo igual à fórmula. O que teria refutado: qualquer um desses fora por mais que o
arredondamento da tela — nenhum ficou. `High-Pass Filter Enable` SEM valor = **ligado** (conferido na tela: HP 80 Hz, 24 dB/oit); `0` = desligado.

### Loudness Meter: `confirmado` (alvo e pico na aba Settings)

`OpaqueData` binário começando por `03 20 'nafetS' 05000000`, seguido dos valores normalizados. Alvo 0,4333 =
**−23 LUFS** (faixa −36…−6) e pico real máximo 0,7333 = **−1 dBTP** (faixa −12…+3) — o preset (Default). Só mede.

### Na tela do Premiere 26.0.2 (Mac): como abrir sem arriscar valor

Window › Audio Track Mixer pelo NOME do menu (System Events) abre o mixer da sequência ativa. Duplo clique no NOME
do efeito no slot de insert abre a janela "Track Fx Editor - <efeito>: <track>, Slot n" (flutuante, camada 3; nasceu
ora no monitor do notebook, ora no externo). NUNCA o knob embaixo dos slots: ele mostra e MUDA o parâmetro escolhido.
Fechar pelo botão vermelho da janela. ⛔ A janela do efeito pode nascer FORA da tela (x = −719 num Mac com o
externo à direita): o clique no botão vermelho cai no vazio e a acessibilidade do Premiere não enxerga a janela (nem
mover nem fechar). Trazer arrastando pela parte da barra de título que aparece. `screencapture -o -l <CGWindowID>`
fotografa a janela inteira mesmo fora da tela. Conferência de que nada mudou: o 1º item do menu Edit continua "Undo" (sem nome).
- 🆕 ✅ **Mudar um valor sem knob (2026-12-07, 26.0.2 Mac, idioma en, sistema pt-BR):** um clique no NÚMERO azul (ex.: o
  MakeUp) abre um campo de texto com o valor selecionado; digitar + Enter grava. Decimal com VÍRGULA ("13,5", como a
  janela mostra). Conferido no `OpaqueData` depois de salvar: MakeUp 17,00 / 1,00 / 13,50 exatos, o resto intacto.
- 🆕 ✅ **Campos da Parametric EQ (2026-12-07, 26.0.2 Mac):** clique EM CIMA do número (ao lado não abre). ⛔ Depois de
  um Enter o campo anterior continua com foco (sublinhado) e o PRÓXIMO clique só tira o foco: digitar em seguida grava
  no campo ANTERIOR (−3 virou 20 Hz na frequência; numa rodada às cegas, um ganho foi a +48 dB). ⇒ Enter, clique no
  rótulo "Frequency" (fora dos campos), clique no campo, FOTO confirmando a caixa aberta, só então digite.
  ⚠️ O Enter também trocou o "Constant" de Width para Q (3 vezes, sempre no 1º Enter depois de abrir a janela); o clique
  no Width só pega o foco. Não muda a curva (Q = f/largura, as larguras ficam gravadas: conferido no OpaqueData).
  Inserir efeito num slot vazio: setinha do slot → categoria → efeito (mover o mouse na horizontal até o submenu antes
  de descer, senão o submenu fecha). Larguras no OpaqueData: índices 32–36 (bandas 1–5) × 10000.
- 🆕 ✅ **Tirar um efeito do slot (2026-12-07, 26.0.2 Mac):** clique na SETINHA à direita do nome no slot → menu de
  categorias com **"None"** no topo → None. O slot fica vazio (os outros não sobem); no `.prproj` o efeito some da trilha.
  O menu é janela à parte: `fotografar(hwnd)` da principal NÃO o mostra — use `screencapture -R` da região.
- 🆕 ✅ **Trocar a mídia sem refazer nada:** selecione o item no Project (clique no ÍCONE, não no nome) → Clip › Replace
  Footage... → diálogo "Open" já na pasta da mídia → escolher → Open. Multicam, sequência e efeitos de trilha seguem; no
  `.prproj` todos os `ActualMediaFilePath` passam ao arquivo novo (5 de 5). Mesma duração e nº de canais (medido).
- 🆕 `inferido` **Vazamento alto entre microfones de mesa: o AutoGate não resolve.** Medido num mic com ganho alto: a voz
  vizinha chega com envelope no nível da fala baixa do dono (p50 −31 vs p10 −35 dBFS) — limiar de −49 a −24 dB tirou
  ≤ 1 dB do vazamento. O que funcionou: "automix" fora do NLE (abaixa 12 dB o mic quando outro mic, já nivelado, está
  mais forte; janela 30 ms, antecipa 30 ms, segura 150 ms, solta 250 ms) gravado num WAV novo e posto por Replace Footage:
  vazamento típico −35 → −47 dB, a fala do dono intacta (−15,2 = −15,2). Medida de vazamento: energia média, NÃO LUFS
  integrado (o gate relativo da norma joga fora os trechos que ficaram baixos e esconde o ganho).

## Outras leituras úteis do mesmo projeto (`confirmado` no 26.0.2)

- Clipe mutado (Habilitar desmarcado): `<IsMuted>true</IsMuted>` no `ClipTrackItem` (mesmo que o vídeo, ver
  [relink-e-geometria.md](relink-e-geometria.md)).
- Ganho de clipe: `AudioClip … <Gain>` linear (2,5905 = +8,3 dB). Volume do clipe: o param `Level` do
  componente de volume, linear (dB = 20·log10).
- Etiqueta do Essential Sound do clipe: `TrackItem › Properties › ESP.Tag` (`dialog`, `music`, `ambience`…).
- Ângulo escolhido de um clipe multicâmera na timeline: `IsMulticam=true` + `SelectedTrackIndex` (0-based, a
  track de vídeo da sequência-fonte).
- Canal da multicâmera que uma track toca: `SecondaryContentItem → ChannelIndex`; o par de saída na fonte vem
  do `Matrix` do `StereoTo16ChannelPanProcessor` de cada track (`[[0,[2]],[1,[3]]]` = canais 3–4). Ver
  [audio-adaptativo.md](audio-adaptativo.md).
