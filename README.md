# Kabul Spy — Edição Estendida (ZX Spectrum)

**Português** · [English](#kabul-spy--extended-edition-zx-spectrum)

![Kabul Spy — Edição Estendida](telas/capa.png)

**Afeganistão, anos 1980.** O professor Paul Eisenstadt foi capturado pela KGB e está preso em algum lugar do país. Você é o agente encarregado de encontrá-lo e trazê-lo de volta.

Tudo começa na porta de um pequeno aeroporto no Paquistão, com uma pistola e algum dinheiro no bolso. Até Cabul você vai cruzar cidades, desertos, florestas, cavernas e postos militares, falar com quem cruzar o seu caminho e encontrar o seu contato, Hisrin. Examine tudo: quase nada está ali por acaso.

Versão de fã, feita do zero para o ZX Spectrum, da aventura gráfica de 1982 de Tim Wilson para o Apple II (Sirius Software).

- 115 locais, cada um com a sua tela desenhada para o Spectrum
- Em português, com acentos, ou em inglês (pacotes separados), com um analisador de frases (EXAMINAR PLACA, DAR DINHEIRO AO GUARDA)
- Cenas e quebra-cabeças novos, 470 pontos e três finais
- Música AY para cada região, com efeitos sonoros
- Gravação da partida no próprio disco
- ZX Spectrum 48K e 128K, com interface de disco Beta (Beta 128, Beta 48 ou CBI-95)

| | |
|---|---|
| ![Terminal](telas/04_sala_001_terminal.png) | ![Bar Inferno](telas/07_sala_025_bar_inferno.png) |
| ![Igreja](telas/08_sala_031_igreja.png) | ![MiG](telas/10_sala_055_mig.png) |

## Download

Baixe em **[Releases](../../releases/latest)** ou na página do jogo no **[itch.io](https://asapreta.itch.io/kabul-spy-zx-spectrum)**:

- `kabulspy-zx-1.3.0-pt.zip`: em português
- `kabulspy-zx-1.3.0-en.zip`: em inglês

O pacote em português traz:

| Arquivo | Para quê |
|---|---|
| `discos/kabulspy_beta128.trd` | Interface Beta 128 (TR-DOS 5.x), Pentagon, Scorpion e emuladores |
| `discos/kabulspy_beta48.trd` | Interface Beta 48 com o TR-DOS 4.12, ou a interface brasileira CBI-95 |
| `Manual.pdf`, `Etiquetas.pdf` | Manual do jogo e etiquetas para os disquetes |

Os dois discos têm o mesmo jogo; use o da sua interface (um não roda na interface do outro).

## Como jogar

**Em emulador:** use uma máquina com a Beta 128 (o Pentagon 128K, ou um Spectrum 128K com a Beta 128 ligada, no Fuse, ZEsarUX, Spectaculator ou Unreal Speccy). Abra o `kabulspy_beta128.trd` no drive A, entre no TR-DOS e rode o `boot`:

    RANDOMIZE USR 15616
    RUN

**Beta 48 (TR-DOS 4.12) ou CBI-95:** ligue o Spectrum com o `kabulspy_beta48.trd` no drive A e o jogo carrega sozinho. Com a máquina já ligada: `RANDOMIZE USR 15360` e depois `RUN`.

Depois do título, cada tecla mostra a missão, o resumo dos comandos e o jogo. Escreva VERBO + OBJETO (`EXAMINAR PLACA`, `COMPRAR PASSAGEM`); bastam as 5 primeiras letras de cada palavra, sem acentos. `SALVAR` e `CARREGAR` gravam e recuperam a partida no disco; `MUSICA` liga e desliga a música. No 128K as salas visitadas ficam na memória; a música toca no chip AY (128K, ou 48K com interface AY). Testado em emulação e, em parte, em hardware real (ZX Spectrum 48K e 128).

**Travou?** Digite DICA no jogo: em muitos lugares ele dá uma pista. Se ainda assim não sair do lugar, deixe um comentário na [página do itch.io](https://asapreta.itch.io/kabul-spy-zx-spectrum) pedindo a dica, ou a solução completa se preferir.

Também para Commodore 64: [kabul-spy-c64](https://github.com/asapreta/kabul-spy-c64).

## Créditos

Direção de arte e roteiro da edição estendida: asapreta. Telas desenhadas com o ChatGPT. Programação, música e efeitos: Claude (Anthropic).
Descompressor ZX0 (dzx0) © Einar Saukas (BSD-3). Avisos completos em [LICENCAS.txt](LICENCAS.txt).

Kabul Spy © 1982 Sirius Software, Inc. (jogo original de Tim Wilson). Esta é uma versão de fã, não oficial e sem fins lucrativos.

---

# Kabul Spy — Extended Edition (ZX Spectrum)

[Português](#kabul-spy--edição-estendida-zx-spectrum) · **English**

![Kabul Spy — Extended Edition](telas/en_cover.png)

**Afghanistan, early 1980s.** Professor Paul Eisenstadt has been captured by the KGB and is being held somewhere in the country. You are the agent sent to find him and bring him home.

It all starts at the door of a small airport in Pakistan, with a pistol and some money in your pocket. On the way to Kabul you will cross cities, deserts, forests, caves and military posts, talk to whoever crosses your path and look for your contact, Hisrin. Examine everything: almost nothing is there by chance.

This is a fan-made version, built from scratch for the ZX Spectrum, of Tim Wilson's 1982 Apple II graphic adventure (Sirius Software).

- 115 locations, each with its own screen drawn for the Spectrum
- The original Apple II text, corrected, plus new text for the extended scenes
- In English or in Portuguese (separate packages), with a parser that understands sentences (EXAMINE SIGN, TALK TO THE PRIEST, TURN OFF THE LAMP)
- New scenes and puzzles, 470 points and three endings
- AY music for each region, with sound effects
- Save games on the game disk
- ZX Spectrum 48K and 128K, with a Beta disk interface (Beta 128, Beta 48 or CBI-95)

| | |
|---|---|
| ![Airport terminal](telas/en_04_terminal.png) | ![Inferno bar](telas/en_07_bar_inferno.png) |
| ![Church](telas/en_08_church.png) | ![MiG](telas/en_10_mig.png) |

## Download (English)

Get it from **[Releases](../../releases/latest)** or from the game's page on **[itch.io](https://asapreta.itch.io/kabul-spy-zx-spectrum)**: `kabulspy-zx-1.3.0-en.zip` is the English version. It contains:

| File | For |
|---|---|
| `disks/kabulspy_en_beta128.trd` | Beta 128 interface (TR-DOS 5.x), Pentagon, Scorpion and emulators |
| `disks/kabulspy_en_beta48.trd` | Beta 48 interface with TR-DOS 4.12, or the Brazilian CBI-95 interface |
| `Manual.pdf`, `Labels.pdf` | Game manual and printable disk labels |

Both disks hold the same game; use the one for your interface (one will not run on the other).

## How to play

**In an emulator:** use a machine with Beta 128 (a Pentagon 128K, or a Spectrum 128K with Beta 128 enabled, in Fuse, ZEsarUX, Spectaculator or Unreal Speccy). Put `kabulspy_en_beta128.trd` in drive A, enter TR-DOS and run the `boot` program:

    RANDOMIZE USR 15616
    RUN

**Beta 48 (TR-DOS 4.12) or CBI-95:** switch on the Spectrum with `kabulspy_en_beta48.trd` in drive A and the game loads by itself. If the machine is already on: `RANDOMIZE USR 15360`, then `RUN`.

After the title, each key press shows the mission, the command summary and then the game. Type VERB + OBJECT (`EXAMINE SIGN`, `BUY TICKET`); the first five letters of each word are enough. `SAVE` and `LOAD` store and recover the game on the disk, so leave it write-enabled; `MUSIC` turns the music on and off. On a 128K, places you have visited stay in memory. Music needs an AY chip (a 128K, or a 48K with an AY interface). Tested in emulation and partly on real hardware (ZX Spectrum 48K and 128).

**Stuck?** Type HINT: in many places the game gives you a clue. If that isn't enough, leave a comment on the [itch.io page](https://asapreta.itch.io/kabul-spy-zx-spectrum) asking for a hint, or for the full solution if you prefer.

Also for the Commodore 64: [kabul-spy-c64](https://github.com/asapreta/kabul-spy-c64).

## Credits

Art direction and extended script: asapreta. Screens drawn with ChatGPT. Code, music and sound effects: Claude (Anthropic).
ZX0 decompressor (dzx0) © Einar Saukas (BSD-3). Full notices in [LICENSES.txt](LICENSES.txt).

Kabul Spy © 1982 Sirius Software, Inc. (original game by Tim Wilson). This is an unofficial, non-profit fan version.
