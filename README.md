# Kabul Spy — Edição Estendida (ZX Spectrum)

![Kabul Spy — Edição Estendida](telas/capa.png)

**Afeganistão, anos 1980.** O professor Paul Eisenstadt foi capturado pela KGB e está preso em algum lugar do país. Você é o agente encarregado de encontrá-lo e trazê-lo de volta.

Tudo começa na porta de um pequeno aeroporto no Paquistão, com uma pistola e algum dinheiro no bolso. Até Cabul você vai cruzar cidades, desertos, florestas, cavernas e postos militares, falar com quem cruzar o seu caminho e encontrar o seu contato, Hisrin. Examine tudo: quase nada está ali por acaso.

Versão de fã, feita do zero para o ZX Spectrum, da aventura gráfica de 1982 de Tim Wilson para o Apple II (Sirius Software).

- 115 locais, cada um com a sua tela desenhada para o Spectrum
- Todo o texto em português, com acentos, e um analisador de frases (EXAMINAR PLACA, DAR DINHEIRO AO GUARDA)
- Cenas e quebra-cabeças novos, 470 pontos e três finais
- Música AY para cada região, com efeitos sonoros
- Gravação da partida no próprio disco
- ZX Spectrum 48K e 128K, com interface de disco Beta (Beta 128, Beta 48 ou CBI-95)

| | |
|---|---|
| ![Terminal](telas/04_sala_001_terminal.png) | ![Bar Inferno](telas/07_sala_025_bar_inferno.png) |
| ![Igreja](telas/08_sala_031_igreja.png) | ![MiG](telas/10_sala_055_mig.png) |

## Download

Baixe o `kabulspy-zx-1.2.1.zip` em **[Releases](../../releases/latest)** ou na página do jogo no **[itch.io](https://asapreta.itch.io/kabul-spy-zx-spectrum)**. O pacote traz:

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

Depois do título, cada tecla mostra a missão, o resumo dos comandos e o jogo. Escreva VERBO + OBJETO (`EXAMINAR PLACA`, `COMPRAR PASSAGEM`); bastam as 5 primeiras letras de cada palavra, sem acentos. `SALVAR` e `CARREGAR` gravam e recuperam a partida no disco; `MUSICA` liga e desliga a música. No 128K as salas visitadas ficam na memória; a música toca no chip AY (128K, ou 48K com interface AY). Testado em emulação; ainda não em hardware real.

**Travou?** Digite DICA no jogo: em muitos lugares ele dá uma pista. Se ainda assim não sair do lugar, deixe um comentário na [página do itch.io](https://asapreta.itch.io/kabul-spy-zx-spectrum) pedindo a dica, ou a solução completa se preferir.

Também para Commodore 64: [kabul-spy-c64](https://github.com/asapreta/kabul-spy-c64).

## Créditos

Direção de arte e roteiro da edição estendida: asapreta. Telas desenhadas com o ChatGPT. Programação, música e efeitos: Claude (Anthropic).
Descompressor ZX0 (dzx0) © Einar Saukas (BSD-3). Avisos completos em [LICENCAS.txt](LICENCAS.txt).

Kabul Spy © 1982 Sirius Software, Inc. (jogo original de Tim Wilson). Esta é uma versão de fã, não oficial e sem fins lucrativos.

---

### English

A fan-made, from-scratch ZX Spectrum version of Tim Wilson's 1982 Apple II graphic adventure *Kabul Spy*: 115 locations with new screens, new scenes and puzzles, three endings, AY music and save games on disk. **The game text is in Portuguese.** Download the ZIP from [Releases](../../releases/latest) or [itch.io](https://asapreta.itch.io/kabul-spy-zx-spectrum). It runs on 48K and 128K Spectrums with a Beta disk interface; in emulators, use `kabulspy_beta128.trd` on a Pentagon or a Spectrum 128K with Beta 128 (`RANDOMIZE USR 15616`, then `RUN`). Non-profit fan project.
