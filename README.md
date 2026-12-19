# Home Deck

**Português** · [English](#english)

Tema de **tela cheia** para o [Playnite](https://playnite.link), inspirado no menu inicial de consoles modernos: capas quadradas grandes, relógio e atalhos no topo, e uma barra de consoles com ícones que acendem quando você escolhe um.

Vem em duas versões: **Home Deck (Escuro)** e **Home Deck (Claro)**.

[![Apoie no Ko-fi / Support on Ko-fi](https://img.shields.io/badge/Ko--fi-apoiar%20%2F%20support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/darkdragonal)

| Escuro | Claro |
|---|---|
| ![Escuro, todos os consoles](screenshots/escuro_todos.jpg) | ![Claro, todos os consoles](screenshots/claro_todos.jpg) |
| ![Escuro, console escolhido](screenshots/escuro_snes.jpg) | ![Claro, console escolhido](screenshots/claro_snes.jpg) |

> Projeto de fã, sem ligação com nenhuma fabricante de consoles. Os nomes de consoles aparecem só para identificar as plataformas.

## O que ele tem

- Barra de consoles no meio da tela. Com **Todos** selecionado, todos os ícones ficam coloridos. Quando você escolhe um console, ele vira o **controle** daquele console (colorido) e os outros ficam cinza. Enquanto você anda pela barra, todos acendem de novo e, parado, voltam pro cinza.
- As setas param no primeiro e no último console da barra, sem pular para outro lugar da tela.
- Relógio e atalhos no topo (Favoritos, Buscar, Filtros, Avisos, Menu), com o botão do controle escrito embaixo de cada um.
- Capas quadradas com cantos arredondados.
- Ícone do controle no canto de baixo que muda entre Xbox e PlayStation.
- Sons padrão do Playnite.

## Instalar

1. Instale pelo próprio Playnite: no modo desktop, **Add-ons → Procurar → Temas de tela cheia** e procure **Home Deck** (quando ele estiver no banco de add-ons). Ou baixe o arquivo `.pthm` da versão que quiser na pasta [`release`](release) (ou na aba **Releases** do GitHub).
2. Com o Playnite **fechado**, dê dois cliques no `.pthm`. O Playnite abre e pergunta se quer instalar. Confirme.
3. Abra o Playnite em **modo tela cheia** → **Menu** (engrenagem) → **Configurações** → **Aparência** → **Tema** → escolha **Home Deck (Escuro)** ou **Home Deck (Claro)**.
4. Reinicie o Playnite.

Instalar na mão também funciona: copie a pasta `HomeDeck_Escuro_...` ou `HomeDeck_Claro_...` (de dentro de [`src`](src)) para `Playnite\Themes\Fullscreen\`.

## A barra de consoles (importante)

A barra mostra os seus **filtros salvos** (presets) do Playnite. O tema reconhece cada um **pelo nome**. Para um ícone aparecer, crie no Playnite um filtro salvo com exatamente um destes nomes, na ordem em que eles ficam na barra:

`Todos` · `PC` · `Ports` · `NES` · `GB` · `SNES` · `N64` · `GBC` · `GBA` · `GameCube` · `DS` · `Wii` · `3DS` · `Wii U` · `Switch` · `Switch 2` · `PS1` · `PS2` · `PSP` · `PS3` · `PS Vita` · `PS4` · `Xbox 360` · `Mega Drive` · `Java`

- Para criar um filtro salvo: no modo **desktop** do Playnite, monte o filtro (por exemplo, Plataforma = Super Nintendo) e salve como preset com o nome `SNES`. Marque a opção para ele aparecer na tela cheia.
- `Todos` é um filtro salvo sem nenhum filtro ligado. O nome `All` também funciona.
- Um filtro com nome fora da lista aparece no fim da barra, com um ícone genérico.
- A trava das setas usa os nomes `Todos`/`All` (primeiro) e `Java` (último). Se o seu último console for outro, troque `Java` pelo nome dele no fim do arquivo `CustomControls/FilterPresetSelector.xaml` (procure `Children[2]`).

## Personalizar

Todos os arquivos ficam dentro da pasta do tema: `Playnite\Themes\Fullscreen\HomeDeck_Escuro_...` (ou `HomeDeck_Claro_...`). Depois de mudar qualquer coisa, reinicie o Playnite.

### Trocar os ícones dos consoles

- `Images/consoles/` tem um PNG por console, com o mesmo nome do filtro (ex.: `SNES.png`, `Wii U.png`). Esse é o ícone que aparece na barra.
- `Images/controles/` tem o controle que aparece quando o console é escolhido. Só estes consoles trocam para o controle: NES, SNES, N64, GameCube, Wii, Wii U, Switch, Switch 2, PS1, PS2, PS3, PS4, Xbox 360 e Mega Drive. Os outros (portáteis, PC, Ports, Java) continuam mostrando o próprio console.
- Para trocar um ícone, basta substituir o PNG mantendo **o mesmo nome**. Use fundo transparente e imagem quadrada (512×512 fica ótimo).
- A versão cinza é feita sozinha a partir do formato do ícone. Não precisa fazer uma imagem cinza.
- `Images/consoles/Generico.png` é o ícone usado para filtros com nome fora da lista.

### Trocar o controle do canto de baixo

- `Images/pads/Xbox.png` e `Images/pads/PlayStation.png`.
- Essas imagens funcionam como **silhueta**: o tema pinta o formato com a cor do texto. Use um desenho branco (ou de qualquer cor sólida) com fundo transparente.

### Trocar a foto de perfil

- Substitua `Images/perfil.png` por uma imagem quadrada sua.

### Trocar a fonte do relógio

Abra `Constants.xaml` num editor de texto (o Bloco de Notas serve) e procure **FONTE DO RELOGIO**. Deixe só **uma** linha ativa e as outras dentro de `<!--` e `-->`:

```xml
<FontFamily x:Key="DDFonteRelogio">./Fonts/#Rounded Mplus 1c Medium</FontFamily>
<!-- <FontFamily x:Key="DDFonteRelogio">./Fonts/#Nunito SemiBold</FontFamily> -->
<!-- <FontFamily x:Key="DDFonteRelogio">./Fonts/#Varela Round</FontFamily> -->
<!-- <FontFamily x:Key="DDFonteRelogio">Segoe UI</FontFamily> -->
```

As três fontes já vêm na pasta `Fonts`. Para usar outra, coloque o `.ttf` em `Fonts` e escreva `./Fonts/#Nome da Fonte` (o nome que aparece quando você abre o `.ttf` no Windows).

### Trocar os sons

Os sons ficam em `audio/`: `navigation.wav` (andar pelo menu) e `activation.wav` (confirmar). Substitua mantendo os mesmos nomes.

## Capas quadradas (recomendado)

O tema foi feito para capas **quadradas**. Capas em pé (formato de caixa) também funcionam, mas ficam cortadas. Para baixar capas quadradas:

1. Instale a extensão **SteamGridDB Metadata** pelo menu de complementos do Playnite e coloque a sua chave de API do [SteamGridDB](https://www.steamgriddb.com) nas configurações dela.
2. Nas configurações da extensão, em **Cover Dimension** (tamanho da capa), escolha **512x512**.
3. Em **Configurações → Metadados**, no campo **Capa**, deixe a ordem das fontes assim: **SteamGridDB** → IGN → PlayStation Store → Nintendo → IGDB. (Use só as que você tiver instaladas.)
4. Para baixar só o que falta: selecione os jogos, aperte **Ctrl+D** (baixar metadados) e marque para baixar **só campos vazios**.
5. Para trocar a capa de um jogo só: selecione o jogo, aperte **F3** (editar), vá em **Capa** e escolha outra.

## Créditos e licença

- Feito por **DarkDragonal**. Licença [MIT](LICENSE).
- Gostou? Se quiser apoiar, tem o meu Ko-fi: [ko-fi.com/darkdragonal](https://ko-fi.com/darkdragonal) ☕
- Baseado no tema padrão de tela cheia do Playnite (MIT). Fontes sob a licença SIL Open Font License. Detalhes em [CREDITS.md](CREDITS.md).

---

<a id="english"></a>

# Home Deck (English)

A **fullscreen** theme for [Playnite](https://playnite.link), inspired by modern console home menus: big square covers, a clock and shortcuts at the top, and a console bar whose icons light up when you pick one.

Two versions: **Home Deck (Escuro)** = dark and **Home Deck (Claro)** = light.

> Fan project, not affiliated with any console maker. Console names are only used to identify platforms.

## Features

- Console bar in the middle of the screen. With **Todos** ("All") selected, every icon is colored. When you pick a console, its icon turns into that console's **controller** (in color) and the others go gray. While you move along the bar they all light up again, and fade back to gray when you stop.
- The arrow keys stop at the first and last console of the bar instead of jumping somewhere else on the screen.
- Clock and shortcuts at the top (Favorites, Search, Filters, Notifications, Menu), each showing its controller button.
- Square covers with rounded corners.
- Bottom-corner controller icon that switches between Xbox and PlayStation.
- Default Playnite sounds.

## Install

1. Install it from Playnite itself: in desktop mode, **Add-ons → Browse → Fullscreen themes** and search for **Home Deck** (once it is listed in the add-on database). Or download the `.pthm` file for the version you want from the [`release`](release) folder (or the GitHub **Releases** tab).
2. With Playnite **closed**, double-click the `.pthm`. Playnite opens and asks to install it. Confirm.
3. In **fullscreen mode**, open **Menu** (gear) → **Settings** → **Appearance** → **Theme** → pick **Home Deck (Escuro)** or **Home Deck (Claro)**.
4. Restart Playnite.

Manual install also works: copy the `HomeDeck_Escuro_...` or `HomeDeck_Claro_...` folder (from [`src`](src)) into `Playnite\Themes\Fullscreen\`.

## The console bar (important)

The bar shows your saved Playnite **filter presets**. The theme recognizes each one **by name**, so create presets with exactly these names (this is the order they appear in):

`Todos` · `PC` · `Ports` · `NES` · `GB` · `SNES` · `N64` · `GBC` · `GBA` · `GameCube` · `DS` · `Wii` · `3DS` · `Wii U` · `Switch` · `Switch 2` · `PS1` · `PS2` · `PSP` · `PS3` · `PS Vita` · `PS4` · `Xbox 360` · `Mega Drive` · `Java`

- To create a preset: in Playnite's **desktop** mode, set up the filter (e.g. Platform = Super Nintendo) and save it as a preset named `SNES`, with the option to show it in fullscreen mode turned on.
- `Todos` is a preset with no filters on. You can also name it `All`.
- A preset with any other name shows up at the end of the bar with a generic icon.
- The arrow-key stop uses the names `Todos`/`All` (first) and `Java` (last). If your last console is a different one, replace `Java` with its name near the end of `CustomControls/FilterPresetSelector.xaml` (search for `Children[2]`).

## Customizing

Everything is inside the theme folder: `Playnite\Themes\Fullscreen\HomeDeck_Escuro_...` (or `HomeDeck_Claro_...`). Restart Playnite after any change.

### Console icons

- `Images/consoles/` has one PNG per console, named like the preset (e.g. `SNES.png`, `Wii U.png`). This is the icon shown on the bar.
- `Images/controles/` has the controller shown when that console is selected. Only these consoles swap to a controller: NES, SNES, N64, GameCube, Wii, Wii U, Switch, Switch 2, PS1, PS2, PS3, PS4, Xbox 360 and Mega Drive. The others (handhelds, PC, Ports, Java) keep showing the console itself.
- To change an icon, replace the PNG and keep **the same name**. Use a transparent background and a square image (512×512 works well).
- The gray version is generated from the icon's shape, so you don't need a gray image.
- `Images/consoles/Generico.png` is used for presets with any other name.

### Bottom-corner controller

- `Images/pads/Xbox.png` and `Images/pads/PlayStation.png`.
- These work as a **silhouette**: the theme paints the shape with the text color. Use a white (or any solid color) drawing on a transparent background.

### Profile picture

- Replace `Images/perfil.png` with a square image of your own.

### Clock font

Open `Constants.xaml` in a text editor (Notepad is fine) and search for **FONTE DO RELOGIO**. Keep only **one** line active and the others wrapped in `<!--` and `-->` (see the Portuguese section above for the snippet). The three fonts are already in the `Fonts` folder. To use another one, put its `.ttf` in `Fonts` and write `./Fonts/#Font Name` (the name Windows shows when you open the `.ttf`).

### Sounds

Sounds live in `audio/`: `navigation.wav` (moving around) and `activation.wav` (confirming). Replace them with files that have the same names.

## Square covers (recommended)

The theme is designed for **square** covers. Portrait box art works too, but gets cropped. To download square covers:

1. Install the **SteamGridDB Metadata** extension from Playnite's add-ons menu and enter your [SteamGridDB](https://www.steamgriddb.com) API key in its settings.
2. In the extension settings, set **Cover Dimension** to **512x512**.
3. In **Settings → Metadata**, set the **Cover** source order to **SteamGridDB** → IGN → PlayStation Store → Nintendo → IGDB (only the ones you have installed).
4. To download only what's missing: select your games, press **Ctrl+D** (download metadata) and choose to download **only missing fields**.
5. To change a single cover: select the game, press **F3** (edit), go to **Cover** and pick another one.

## Credits and license

- Made by **DarkDragonal**. [MIT](LICENSE) license.
- Enjoying it? You can support me on Ko-fi: [ko-fi.com/darkdragonal](https://ko-fi.com/darkdragonal) ☕
- Based on Playnite's default fullscreen theme (MIT). Fonts under the SIL Open Font License. See [CREDITS.md](CREDITS.md).
