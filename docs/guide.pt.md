# Guia

O Cordel é um editor de blocos que você põe no seu próprio site. Este guia vai de uma página com duas linhas até um editor com blocos, visual e linguagem de saída seus. Todos os programas aqui são em VelloScript; se a sua página é JavaScript puro, as mesmas chamadas funcionam com `Cordel` no lugar de `cordel`.

## Pôr numa página

Qualquer página HTML pode ter um editor. Copie estas duas linhas:

```
<div data-cordel style="height: 600px"></div>
<script type="module" src="https://iagolirapasssos.github.io/cordel/cordel.js"></script>
```

O `div` pode dizer como o editor deve ser:

| Atributo | O que faz |
|---|---|
| `data-lang="pt"` | Idioma dos blocos: `en`, `pt` ou `es` |
| `data-theme="night"` | `paper`, `night`, `woodcut`, `sea`, `contrast` ou `auto` |
| `data-skin="solid"` | `paper`, `solid`, `outline`, `woodcut` ou `glass` |
| `data-groups="start,talk,repeat"` | Só estas gavetas |
| `data-side="run,code"` | Painéis ao lado: `run`, `code`, `look`, `problems`, `history` |
| `data-code="#program"` | Começa com o código VelloScript que está em outro elemento |
| `data-pack="robot.json"` | Acrescenta blocos feitos no [Criador de blocos](maker.html) |
| `data-shelf="false"` | Esconde a estante. `data-bar="false"` esconde a barra |
| `data-readonly` | Mostra os blocos sem deixar ninguém mudar |

Para hospedar você mesmo, monte o projeto e copie estes arquivos para uma pasta: `cordel.js`, `velo-runtime.mjs`, `runner.html`, `runner.css`, `velo.js`, `velo-libs.json` e `velo-pq.mjs`.

## Usar num programa

Em VelloScript, copie a pasta `src/cordel` para o seu projeto:

```velo
use "./cordel/cordel" as cordel

let editor = cordel.mount("#app", {lang: "pt", theme: "auto"})
editor.on("change", fn(e) { print(editor.code()) })
```

Em JavaScript, espere o evento `cordel:ready` e use `Cordel`:

```js
document.addEventListener("cordel:ready", () => {
  const editor = Cordel.mount("#app", { lang: "pt" });
  editor.on("change", () => console.log(editor.code()));
});
```

### Opções de mount

| Opção | O que faz |
|---|---|
| `kit` | Os blocos oferecidos. Sem ela, vale o kit padrão |
| `packs` | Uma lista de pacotes para acrescentar ao kit |
| `lang`, `theme`, `skin` | Como na tabela acima |
| `doc`, `code` | O que abrir: um projeto salvo ou código VelloScript |
| `groups` | Ids das gavetas que aparecem |
| `side`, `panels` | Painéis que aparecem, e painéis seus |
| `shelf`, `bar`, `map`, `zoom` | `false` esconde cada um deles |
| `widths` | A largura inicial de cada parte, em pixels: `{rail: 170, drawer: 340, side: 480}`. As pessoas podem arrastar as bordas |
| `bar_items`, `menu` | Botões e itens de menu seus: `{label, icon, run: fn(editor)}` |
| `block_menu`, `canvas_menu` | Mais itens para o menu de um bloco e o da área de trabalho |
| `brand` | Um nome ou um elemento no começo da barra |
| `readonly` | Nada pode ser mudado |
| `max_blocks` | O máximo de blocos que um programa pode ter |
| `drag` | `"stack"` move um bloco e o que está pendurado nele, `"one"` move um bloco só |
| `grid` | Os cordões param em múltiplos deste número |
| `undo` | Quantos passos lembrar (200) |
| `starter` | O bloco com que um projeto novo começa |
| `loose` | `true` roda também os blocos que não estão pendurados em nada |
| `rtl` | `true` para idiomas escritos da direita para a esquerda |
| `base`, `runner` | Onde estão os arquivos do Cordel, quando não estão ao lado de `cordel.js` |

### O que um editor sabe fazer

| Chamada | O que faz |
|---|---|
| `editor.code()` | O programa em VelloScript. `editor.code("arduino")` usa outra linguagem do kit |
| `editor.save()` | O projeto, como dados simples que cabem em JSON |
| `editor.load(project)` | Abre um projeto salvo |
| `editor.load_code(text)` | Transforma código VelloScript em blocos |
| `editor.run()`, `editor.stop()`, `editor.step()` | Roda o programa numa caixa fechada |
| `editor.run({code: text})` | Roda outro código no mesmo lugar |
| `editor.change("move", fn(doc) { ... })` | Muda o projeto num passo só de desfazer |
| `editor.undo()`, `editor.redo()`, `editor.tidy()` | O mesmo que no menu |
| `editor.select(id, {show: true})` | Seleciona um bloco e leva a tela até ele |
| `editor.set_theme(name)`, `editor.set_skin(name)`, `editor.set_lang(name)` | Muda o visual ou o idioma |
| `editor.refresh_kit()` | Desenha tudo de novo depois que o kit mudou |
| `editor.toast(text)`, `editor.dialog(title, element, buttons)` | Mensagens no estilo do editor |
| `editor.on(event, f)` | Escuta um evento. Devolve uma função que para de escutar |
| `editor.destroy()` | Tira o editor da página |

Os eventos são `change`, `select`, `run`, `finished`, `tell`, `panel`, `sheet`, `theme`, `lang`, `load`, `drag`, `widths` e `view`. Um programa rodando pode falar com a sua página com `window.cordel_run?.tell(data)`, e a sua página ouve com `editor.on("tell", ...)`. É assim que o [Jardim do robô](garden.html) sabe que todas as flores foram regadas.

## Criar um bloco

Um bloco é descrito por uma frase:

```velo
let kit = cordel.kit()
kit.group("robot", {label: "Robot", icon: "smart_toy", color: "#0b7285"})
kit.define("robot.jump", {
  group: "robot",
  say: {en: "jump (times) times to the [side]", pt: "pular (times) vezes para a [side]"},
  parts: {
    times: {type: "number", value: 3},
    side: {field: "choice", value: "left", options: [["left", {en: "left", pt: "esquerda"}], ["right", {en: "right", pt: "direita"}]]},
  },
  look: {icon: "bolt"},
  code: "robot.jump(\"$side\", $~times)",
})
let editor = cordel.mount("#app", {kit: kit})
```

| Na frase | O que vira |
|---|---|
| `(nome)` | Um encaixe: um lugar para um valor, onde também dá para digitar |
| `[nome]` | Um campo: um menu, uma cor, uma chave |
| `<nome>` | Um lugar para mais blocos |
| `(item*)` | Uma parte que se repete, com botões de mais e menos |
| uma linha nova | Uma linha nova no bloco |

O [Criador de blocos](maker.html) faz tudo isso na tela e entrega o resultado como dados, VelloScript ou JavaScript.

### Tipos de bloco

Um bloco é um passo, a não ser que você diga outra coisa. `gives: "number"` faz dele um valor. `role: "end"` faz dele um último passo, sem nada abaixo. `role: "start"` faz dele o começo de um cordão, como "quando o programa começar".

### Encaixes e tipos

`type` diz o que um encaixe aceita: `number`, `text`, `bool`, `list`, `map`, `any`, ou uma lista deles. A forma do encaixe mostra o tipo. Crie os seus com `kit.value_type("place", {color: "#0b7285", form: "pill"})`. As formas são `pill`, `note`, `cut`, `bracket` e `soft`.

### Campos

| Campo | Ajustes |
|---|---|
| `text`, `long`, `code` | `value` |
| `number`, `slider`, `angle` | `value`, `min`, `max`, `step` |
| `choice` | `options`: uma lista de `[valor, palavras]` |
| `name` | Uma variável. `suggest` dá o primeiro nome |
| `switch`, `color`, `date`, `key` | `value` |
| `grid` | Um desenho pequeno feito de quadradinhos |
| `picture` | Uma imagem de um endereço |

Um campo seu é uma função que devolve um elemento:

```velo
kit.field("stars", {draw: fn(f) {
  let b = dom.create("button", {type: "button"}, "*".repeat(f.value ?? 1))
  if f.live { b.addEventListener("click", () => f.set((f.value ?? 1) % 5 + 1)) }
  return b
}})
```

### Cores

Uma parte de cor abre um seletor com todos os tons, a opacidade, cores prontas, os quatro números e o código para digitar. Ela dá um texto como `rgba(229, 72, 77, 1)`: vermelho, verde e azul de 0 a 255 e a opacidade de 0 a 1. Também dá para digitar `#e5484d`, `#e5484d80`, `hsl(...)` e nomes como `tomato`.

| Parte | O que é |
|---|---|
| `{field: "color"}` | Um campo `[c]`, só para escolher |
| `{type: "color"}` | Um encaixe `(c)`: escolha, ou encaixe um bloco que dá um texto |
| `{field: "color", format: "hex"}` | O mesmo seletor sem opacidade, e o código recebe `#e5484d` |

### Partes que vêm e vão

`clauses` são pedaços que a pessoa pode acrescentar ao bloco, como o "senão se":

```velo
kit.define("robot.try", {
  say: "try to reach (place) <do>",
  parts: {place: {type: "text"}},
  clauses: [{id: "fail", label: "if it fails", say: "if it fails <fail>"}],
  code: {velo: (b, g) => "if robot.reach({g.loose(b, "place")}) {g.block(b, "do")}" + ((b.clauses ?? []).length > 0 ? " else {g.block(b, "fail@0")}" : "")},
})
```

O código de uma cláusula usa o nome da parte com o lugar dela: `fail@0` é o `<fail>` da primeira cláusula. Cada cláusula também pode ter:

| Ajuste | O que faz |
|---|---|
| `many: true` | Pode ser acrescentada mais de uma vez, como o "senão se" |
| `required: true` | Não pode ser tirada |
| `parts` | Os encaixes e campos dela, como o `parts` do bloco |

`start_clauses: ["fail"]` diz quais um bloco novo já traz.

Com uma cláusula simples, o bloco ganha um botão de mais. Com mais de uma, ou com `many`, ganha uma **engrenagem**: uma janela em que a pessoa acrescenta as partes, tira e arrasta para mudar a ordem. As partes ficam na ordem da lista, e por isso o "senão" é sempre a última. `editor.open_parts(id)` abre essa janela pelo seu programa.

## O código de um bloco

O código mais simples é uma frase com `$nomes`:

- `$times` é o valor de um encaixe, com parênteses quando eles são necessários.
- `$~times` é o mesmo valor sem parênteses extras, para lugares como dentro de uma chamada.
- `$side`, num campo, é o valor do campo, como ele é.
- `$do` são os blocos de dentro, com chaves em volta.
- `$rest`, num bloco que começa um cordão, é tudo que está pendurado nele.

Um valor também diz com que força o código dele se mantém junto, de 0 a 20, para os parênteses aparecerem só onde precisam: `code: ["$a + $b", 12]`. Uma chamada como `f(x)` é 18.

Quando o código precisa de um módulo, ou de código de apoio antes do programa, use um mapa:

```velo
code: {velo: {text: "await robot.go($~n)", uses: ["dom"], before: "let robot = Robot()"}}
```

Ponha `waits: true` num bloco cujo código tem `await`. Para todo o resto, o código pode ser uma função que recebe o bloco e o gerador: `code: {velo: fn(b, g) { ... }}`.

### Do código de volta para os blocos

Um bloco que tem uma frase como código também é reconhecido quando o código vira blocos. Digite `robot.jump("left", 2)` e o seu bloco aparece. Código que não tem bloco próprio vira um bloco "código VelloScript", e assim nada se perde.

```blocks
let total = 0
for n in 1..=5 {
  total += n * 2
}
print("The total is {total}")
```

### Outras linguagens

Os mesmos blocos podem gerar código em mais de uma linguagem:

```velo
kit.language("arduino", cordel.simple_language({label: "Arduino", file: ".ino", comment: "//"}))
kit.define("led.on", {
  say: "turn the light on",
  code: {velo: "led.on()", arduino: "digitalWrite(13, HIGH);"},
})
print(editor.code("arduino"))
```

Os blocos padrão trazem só código VelloScript. Para outra linguagem, dê código a eles com `kit.restyle("talk.say", {code: {arduino: "Serial.println($what);"}})`, ou comece de um kit vazio com `cordel.new_kit("mine")`.

## Mudar o visual dos blocos

O visual de um bloco vem da gaveta dele, depois do próprio bloco, depois do que a pessoa escolhe no painel Aparência. Cada `look` pode ter:

| Ajuste | Valores |
|---|---|
| `color`, `ink` | Qualquer cor de CSS. `ink` é a cor das palavras |
| `icon` | O nome de um ícone, ou um seu |
| `skin` | `paper`, `solid`, `outline`, `woodcut`, `glass` |
| `size` | `small`, `normal`, `big` |
| `pattern` | `dots`, `stripes`, `grid`, `waves` |
| `radius` | O arredondado dos cantos, de 0 a 40 |
| `image` | Uma imagem atrás do bloco |
| `form` | A forma de um bloco de valor |
| `draw` | Uma função que desenha o bloco inteiro |

Mude um bloco que já existe com `kit.restyle`, uma gaveta inteira com `kit.group`, e tire um bloco com `kit.remove`:

```velo
kit.restyle("repeat.times", {look: {icon: "rocket_launch", skin: "solid"}, say: "do this (times) times <do>"})
kit.group("repeat", {color: "#7a3fd0"})
kit.remove("code.step")
```

Com `draw`, um bloco pode ser qualquer coisa que cabe numa página:

```velo
kit.define("music.note", {
  say: "play [pitch]", parts: {pitch: {field: "slider", value: 5, min: 1, max: 10}},
  look: {draw: fn(c) = dom.create("div", {class: "my-note"}, "Play ", c.part("pitch"))},
  code: "music.play($pitch)",
})
```

### Temas e ícones

```velo
cordel.theme("mint", {bg: "#e9fff4", panel: "#ffffff", accent: "#0a7a4b"})
cordel.icon("robot_arm", "M200-120v-80h560v80H200Z")
let editor = cordel.mount("#app", {theme: "mint"})
```

Um tema só precisa das cores que são diferentes de `paper`: `bg`, `dot`, `panel`, `card`, `ink`, `soft`, `line`, `accent`, `paper`, `shade`, e `dark: true` se for escuro. O resto do editor é HTML e CSS comuns, então a sua folha de estilo pode mudar qualquer outra coisa. Troque a fonte com `.cd {--cd-font: "Sua fonte"}`.

## Pacotes

Um pacote é um conjunto de blocos escrito como dados simples. Ele não tem funções, então abrir o pacote de alguém nunca roda o código dessa pessoa na sua página.

```js
{
  "name": "Robot",
  "groups": {"robot": {"label": "Robot", "icon": "smart_toy", "color": "#0b7285"}},
  "blocks": [
    {"id": "robot.go", "group": "robot", "say": "move (n) steps", "parts": {"n": {"type": "number", "value": 5}}, "code": "robot.go($~n)"}
  ]
}
```

Carregue com `kit.load(pack)`, `mount(..., {packs: [pack]})` ou `data-pack="robot.json"`.

## Rodar programas com segurança

Os programas rodam dentro de `runner.html`, num quadro que não alcança a sua página, os cookies nem os dados guardados dela. Enquanto um programa roda, o editor acende o bloco, mostra as variáveis e pode deixar mais devagar, pausar ou parar. Blocos marcados com "Pausar aqui ao rodar" param o programa quando chega a vez deles.

Mesmo assim, um programa pode mostrar o que o autor quiser dentro do quadro dele. Se as pessoas trocam projetos no seu site, avise isso a elas.

## Trabalhar sem tela

O documento, o gerador e o leitor funcionam também no terminal, para corrigir exercícios ou converter arquivos:

```velo
use "./cordel/kit" { standard_kit }
use "./cordel/core/to_blocks" { code_to_doc }
use "./cordel/core/generate" { generate }

let kit = standard_kit()
let doc = code_to_doc(kit, "for i in 1..=3 \{ print(i) \}")
print(generate(kit, doc).code)
```

## Teclas

| Tecla | O que faz |
|---|---|
| `/` | Põe um bloco digitando |
| Setas | Andam pelos blocos |
| `Enter` | Edita o bloco |
| `Alt` + setas | Move o bloco para cima, para baixo, para dentro ou para fora |
| `Ctrl` + `F` | Procura blocos |
| `Ctrl` + `D` | Duplica |
| `Ctrl` + `/` | Desliga um bloco sem excluir |
| `N` | Escreve uma nota no bloco |
| `M` | Abre o menu do bloco |
| `?` | Mostra todas as teclas |
