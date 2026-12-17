# Duvido!

Jogo de cartas de trivia e blefe para jogar cara a cara com amigos e família, num só celular.

- 200 cartas, cada uma com um tópico e 6 perguntas cuja resposta é um número (1.200 perguntas).
- O leitor da rodada escolhe uma pergunta e lê em voz alta. Cada jogador fala um palpite maior que o anterior.
- Quem achar que o último palpite passou da resposta aperta **Duvido!**. A resposta aparece e o grupo escolhe quem fica com a carta.
- Fim por rodadas (ganha quem tiver menos cartas) ou por limite de cartas (perde quem chegar a X cartas).
- Filtros de tema e dificuldade, modo família, sons opcionais e estatísticas no fim da partida.
- O celular lembra as cartas que já saíram e só repete quando o baralho acabar (dá para zerar).

## Instalar no celular

Abra o site do GitHub Pages no celular:

- **Android (Chrome):** menu ⋮ > *Instalar app* ou *Adicionar à tela inicial*.
- **iPhone (Safari):** botão Compartilhar > *Adicionar à Tela de Início*.

Depois da primeira abertura, o jogo funciona offline.

## Estrutura

- `index.html`: o jogo inteiro (HTML, CSS, JS e as cartas embutidas).
- `cards.txt`: fonte das cartas, uma por linha: `T~Tópico|Pergunta?;resposta;curiosidade;dificuldade|...` (6 perguntas). `T` é o código do tema (B Brasil, E Esportes, C Ciência e natureza, S Corpo e saúde, H História e geografia, U Cultura e TV, F Comida, T Tecnologia, D Dia a dia). A dificuldade é `f`, `m` ou `d`; um `x` no fim (ex.: `fx`) esconde a pergunta no modo família.
- `manifest.webmanifest`, `sw.js`, `icons/`: arquivos da PWA.

Ao mudar as cartas ou o código, troque o nome do cache em `sw.js` (`duvido-v6` → `duvido-v7`) para os celulares baixarem a versão nova.
