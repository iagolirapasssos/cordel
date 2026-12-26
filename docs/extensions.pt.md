# Criar extensões

Uma extensão é uma nova gaveta de blocos para o [Studio](studio.html). Ela viaja dentro do seu projeto, funciona nos jogos que você exporta e vira código VelloScript e volta a ser bloco, como os que já vêm com o Studio.

Há dois jeitos de fazer uma:

| Jeito | Quando escolher |
|---|---|
| [Criador de blocos](maker.html) | Poucos blocos, feitos na tela, que juntam coisas que o Studio já faz |
| Arquivos em VelloScript | Blocos que precisam de código próprio: desenhos, regras, algo que acontece o tempo todo |

Os dois dão a mesma coisa: um arquivo `.json` pequeno, chamado pacote.

## A menor extensão

Abra o [Criador de blocos](maker.html), aperte **Novo bloco** e preencha:

| Campo | O que escrever |
|---|---|
| A frase | `pular (alto) passos e voltar` |
| O que ele é | Um passo |
| Parte `alto` | Aceita número, começa com 60 |
| O código VelloScript | `await pulinho(me, $~alto)` |
| Código que precisa vir antes | A função abaixo |

```velo
async fn pulinho(me, alto) {
  let chao = me.y
  me.y = chao + alto
  await me.wait(0.3)
  me.y = chao
}
```

Aperte **Baixar**. No Studio, abra as extensões, vá até **Feitas por você** e escolha o arquivo. O bloco já está lá.

A área de teste do Criador de blocos não tem palco. Os blocos que usam `me` só funcionam depois que você leva para o Studio.

## Um exemplo completo: o clima

A extensão **Clima** faz cair chuva, neve e folhas sobre a cena, com vento. Ela tem um bloco de cada tipo:

| Bloco | O que ele ensina a fazer |
|---|---|
| clima: [chuva] com força (60) | Um passo, com um menu e um número |
| vento (80) | Um passo que muda um valor |
| o clima é [chuva]? | Um sim ou não |
| força do clima | Um número |
| com [neve] durante (3) segundos | Um bloco com outros blocos dentro, que espera |
| quando o clima virar [chuva] | Um bloco que começa um cordão |

Para ver funcionando, abra as extensões no Studio e aperte **Experimentar o exemplo completo**.

Os arquivos estão em [examples/weather](https://github.com/iagolirapasssos/cordel/tree/main/examples/weather): [weather.velo](extensions/weather.velo) é a parte que funciona no jogo, [make.velo](extensions/make.velo) descreve os blocos e [weather.json](extensions/weather.json) é o pacote que sai.

### 1. A parte que funciona no jogo

É VelloScript comum. Uma classe guarda as gotas, move e desenha:

[[file examples/weather/weather.velo]]

A linha importante é `game.extra("weather", () => Weather(game))`. Ela entrega o objeto ao jogo com um nome. O primeiro ator que pede cria o objeto, e os outros recebem o mesmo. Daí em diante, o próprio jogo chama estas funções, se elas existirem:

| Função | Quando é chamada |
|---|---|
| `step(dt)` | Antes de cada imagem. `dt` é o tempo que passou, em segundos. Para quando o jogo está em pausa |
| `back(c, scale, cam)` | Antes de desenhar os atores: fica atrás deles e segue a câmera |
| `front(c, scale, cam)` | Depois dos atores: fica na frente deles e segue a câmera |
| `screen(c, scale)` | Depois de tudo, sem seguir a câmera: bom para chuva, painéis e placares |

O jogo economiza bateria: só desenha de novo quando algo mudou. Quando o seu desenho se mexer, escreva `game.dirty = true` em `step`.

`c` é o [canvas 2D do navegador](https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D). O ponto 0, 0 é o meio do palco. No canvas, o `y` cresce para baixo. Nos blocos, cresce para cima.

### 2. Os blocos

Cada bloco é uma frase, as partes dela e o código que ele escreve:

[[file examples/weather/make.velo]]

| Na frase | O que vira |
|---|---|
| `(nome)` | Um lugar para um valor, onde também dá para digitar |
| `[nome]` | Um menu, uma cor, uma chave, um texto |
| `<nome>` | Um lugar para mais blocos |

| No código | O que entra ali |
|---|---|
| `$nome` | A parte. Um valor vai entre parênteses quando precisa |
| `$~nome` | O mesmo, sem parênteses: use quando o valor está sozinho, como entre vírgulas |
| `$do` | Os blocos de dentro de `<do>`, com as chaves |
| `$rest` | Num bloco que começa um cordão, tudo o que fica pendurado nele |

O código pode ter três coisas: `before` é o que precisa vir antes do programa, `uses` são os módulos da VelloScript de que ele precisa e `text` é o código do bloco. O `before` entra uma vez só, mesmo que vinte blocos peçam.

O guia para desenvolvedores explica [todos os tipos de parte e de visual](docs.html#pt-criar-um-bloco).

### 3. Faça o pacote e abra

Com a [VelloScript](https://iagolirapasssos.github.io/velo-lang/) instalada, dentro da pasta do Cordel:

```text
velo run examples/weather/make.velo
```

No Studio, abra as extensões e escolha o arquivo em **Feitas por você**. Mudou alguma coisa? Faça e abra de novo: um pacote com o mesmo `name` entra no lugar do antigo.

Você também pode escrever o `.json` à mão. A VelloScript só facilita juntar os arquivos.

## Blocos que começam um cordão

Use esta forma, e o bloco também volta do código:

```velo
{id: "weather.when", role: "start", say: "quando o clima virar [kind]",
  code: {velo: {text: "actor.on(\"weather:$kind\", async fn(me) $rest)"}}}
```

Quando acontecer, avise o jogo:

```velo
game.tell(nil, "weather:rain")
```

O primeiro valor é quem precisa saber: `nil` são todos os atores. Coloque o nome da sua extensão antes dos dois-pontos, para ela não se misturar com outras.

## Coisas que demoram

O código de um bloco que espera começa com `await`, e a função dele é `async`. Dentro de um laço, chame `await me.tick()` em cada volta. Isso dá a vez aos outros atores e deixa o botão vermelho parar o seu código. Um laço sem isso trava o jogo.

| Chamada | O que faz |
|---|---|
| `await me.wait(segundos)` | Espera sem parar os outros |
| `await me.tick()` | O fim de uma volta do laço |
| `me.now()` | O tempo do jogo, em segundos. Fica parado enquanto o jogo está em pausa |

## O que o seu código pode usar

| Nome | O que é |
|---|---|
| `me.x`, `me.y`, `me.dir`, `me.size` | O lugar, a direção e o tamanho do ator, para ler e mudar |
| `me.say(texto)`, `me.wear(fantasia)`, `me.play(som)` | O que os blocos fazem. Abra o código de qualquer programa para ver os outros |
| `me.touching("edge")`, `me.key("space")` | Perguntas sobre o palco e as teclas |
| `me.data.vidas`, `game.data.pontos` | As variáveis do ator e as de todos |
| `me.keep(nome, valor)`, `me.kept(nome)` | Valores para a próxima vez que alguém jogar |
| `game.w`, `game.h` | O tamanho do palco: 480 e 360, ou outro se o projeto for 16:9, 9:16 ou 4:5 |
| `game.mouse` | `x`, `y` e `down` |
| `game.actors` | Todos os que estão no palco, com as cópias |
| `game.tell(nil, "nome:o que")` | Acorda os blocos que começam um cordão |

O código roda dentro da caixa fechada do jogo. Ele não consegue ler o projeto do Studio, outras páginas, senhas nem arquivos.

## Antes de compartilhar

1. Escreva as frases nos idiomas que você sabe: `say: {en: "...", pt: "...", es: "..."}`. Vale também para os menus, a gaveta e o `tip`.
2. Teste nos quatro formatos do palco. Use `game.w` e `game.h` em vez de números fixos.
3. Aperte a bandeira duas vezes seguidas, pause e pare no meio. Tudo precisa recomeçar limpo.
4. Abra o código do ator, mude algo e volte para os blocos. Eles precisam ser os mesmos.
5. Exporte um jogo e jogue.

Mande o `.json` para quem quiser. Quem abre um projeto que usa a sua extensão não precisa do arquivo, porque ela vai dentro do projeto. Se alguém tirar a extensão, só os blocos dela saem: os cordões se fecham e há um botão para desfazer.

Abra só pacotes de pessoas em quem você confia: um pacote é um programa, e ele roda quando o jogo roda.

## Uma extensão que vem com o Studio

Para mandar uma extensão para o próprio projeto, em vez de um pacote você escreve junto com as outras, em `src/stage`. Os arquivos `kit_flat.velo` (blocos) e `flat/` (a parte do jogo) são um bom modelo.

1. Os blocos, num arquivo `kit_alguma_coisa.velo`, com as ajudas de `kit_tools.velo`: `at` abre a gaveta, `go` faz um passo, `get` um valor e `when` um começo. Os três idiomas vão no mesmo texto, separados por `|`.
2. Em `kit.velo`, uma linha em `EXTENSIONS` com o nome, o ícone e a cor, e a chamada dos seus blocos no fim.
3. A parte do jogo, numa classe criada por `game.extra`. Em `me.velo`, um nome em `TALKS` dá a você `me.alguma_coisa`.
4. Para blocos que começam um cordão, uma linha na lista de eventos do seu arquivo, que se junta às outras em `reader.velo`.
5. `velo run tests/all.velo` confere se cada bloco volta do seu código.
