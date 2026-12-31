<div align="center">

# 🎮 PS2 PRO

**Um mod de interface para o ARMSX2, o emulador de PlayStation 2 para Android**

`Projeto pessoal` · `Realme C61` · `Baseado no ARMSX2` · `GPL-3.0`

</div>

---

## 👋 Sobre o projeto

O **PS2 PRO** é uma versão modificada do [ARMSX2](https://github.com/ARMSX2/ARMSX2) que fiz para uso no meu celular, um Realme C61.

A emulação é a do ARMSX2. O meu mod muda a **aparência e a forma de navegar**, com um menu inspirado nos consoles da época do PS3.

> Este repositório mostra o meu projeto e o código das mudanças. **Não distribuo o aplicativo, BIOS nem jogos.**

## ✨ O que mudou

| Recurso | Descrição |
|---|---|
| 🌊 Menu novo | Categorias na horizontal e jogos na vertical, sobre ondas |
| 🎬 Abertura própria | Animação em tela cheia com o logo PS2 PRO |
| 👤 Usuários | Perfis com nome, avatar (ou foto) e cor de fundo |
| 🎨 Cores | Escolha da cor do tema |
| 🏆 Troféus | Atalho para o RetroAchievements |
| 📱 Tela deitada | Menu e jogos em modo paisagem |

## 📱 E em celulares mais fracos?

Meu aparelho é de entrada, então uso estes recursos **que já são do ARMSX2**:

- Ajuste automático de desempenho por jogo
- Driver **MaliSX2** para GPUs Mali, instalado à parte
- Resolução nativa nos jogos mais pesados

Este mod **não altera o núcleo de emulação** e não promete FPS maior que o app original.

## 🛠️ Como foi feito

1. Parti do código aberto do ARMSX2, em uma versão fixa.
2. As mudanças ficam no arquivo [`c61-menu.patch`](c61-menu.patch).
3. O [GitHub Actions](.github/workflows/build.yml) aplica o patch e compila.
4. Fiz tudo pelo celular, com a ajuda da IA **Claude**: eu dava as ideias e testava, ela escrevia o código.

## 🙏 Créditos

- [ARMSX2](https://github.com/ARMSX2/ARMSX2): o emulador que serve de base
- [PCSX2](https://github.com/PCSX2/pcsx2): o projeto que deu origem ao ARMSX2
- [linkev/PlayStation-3-XMB](https://github.com/linkev/PlayStation-3-XMB): fundo de ondas
- [bmdhacks/malisx2](https://github.com/bmdhacks/malisx2): driver para GPUs Mali

## 📄 Licença e aviso

As modificações seguem a licença [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html), a mesma do projeto original.

Projeto independente e sem fins lucrativos, **sem vínculo com a Sony**, o ARMSX2 ou o PCSX2. PlayStation, PS2 e PS3 são marcas da Sony Interactive Entertainment.
