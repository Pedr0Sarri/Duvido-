# Duvido!

Jogo de cartas de trivia e blefe para jogar cara a cara com amigos e família, num só celular.

- 200 cartas, cada uma com um tópico e 6 perguntas cuja resposta é um número (1.200 perguntas).
- O leitor da rodada escolhe uma pergunta e lê em voz alta. Cada jogador fala um palpite maior que o anterior.
- Quem achar que o último palpite passou da resposta aperta **Duvido!**. A resposta aparece e o grupo escolhe quem fica com a carta.
- No fim das rodadas, ganha quem tiver menos cartas.

## Instalar no celular

Abra o site do GitHub Pages no celular:

- **Android (Chrome):** menu ⋮ > *Instalar app* ou *Adicionar à tela inicial*.
- **iPhone (Safari):** botão Compartilhar > *Adicionar à Tela de Início*.

Depois da primeira abertura, o jogo funciona offline.

## Estrutura

- `index.html`: o jogo inteiro (HTML, CSS, JS e as cartas embutidas).
- `cards.txt`: fonte das cartas, uma por linha: `Tópico|Pergunta?;resposta;curiosidade|...` (6 perguntas).
- `manifest.webmanifest`, `sw.js`, `icons/`: arquivos da PWA.

Ao mudar as cartas ou o código, troque o nome do cache em `sw.js` (`duvido-v4` → `duvido-v5`) para os celulares baixarem a versão nova.
