# Guia do Studio

No Cordel Studio você faz jogos e histórias com blocos. Tudo fica no seu navegador, e nada é enviado para um servidor.

## Seu primeiro jogo

1. Abra o [Studio](studio.html). O tatu Tito já está no palco, com alguns blocos.
2. Aperte **Jogar**. Aperte **Parar** quando quiser mudar alguma coisa.
3. Clique em uma gaveta à esquerda, por exemplo **Mover**, e arraste um bloco para a área de trabalho. Os cartões ficam pendurados um embaixo do outro, como num cordão.
4. Clique no **+** redondo embaixo do palco e escolha alguém da biblioteca. Cada ator tem os próprios blocos.
5. Dê um nome ao projeto, no alto. Ele é salvo neste navegador enquanto você trabalha.

O botão **Exemplos** tem 45 jogos completos. Abra um, jogue e mude os números para ver o que acontece. É o jeito mais rápido de aprender.

## O palco

O meio do palco é x 0, y 0. No formato clássico, x vai de -240 a 240 e y de -180 a 180.

- Arraste um ator no palco para mudar o lugar dele. O lugar, o tamanho e a direção estão nas caixas embaixo.
- Aponte para um cartão para **duplicar** ou **apagar**, ou clique nele com o botão direito. Arraste um cartão sobre outro para mudar a ordem.
- O **+** redondo põe um ator, **+ Cena** cria uma cena vazia, e o botão embaixo dela traz uma imagem ou uma cena da biblioteca. Você também pode soltar imagens do computador em cima dos atores ou das cenas.
- Arraste a barra embaixo do palco para dar mais espaço ao palco ou aos atores. Dois cliques voltam ao normal.
- O olho mostra ou esconde o ator quando o jogo começa.
- **Todas as cenas** diz em que cenas o ator aparece.
- Clique em uma cena para ver os blocos do próprio palco.
- O botão com **4:3** muda o formato do palco: 4:3, 16:9 (televisão), 9:16 (celular), 4:5 e quadrado. As cenas e os atores acompanham.
- Os três botões ao lado deixam o palco grande, pequeno ou minimizado, para sobrar mais espaço para os blocos. Ao jogar, ele volta.

## Blocos que começam coisas

Um programa precisa de um cartão de topo redondo para começar: quando o jogo começar, quando uma tecla for apertada, quando clicarem em mim, quando chegar uma mensagem, quando uma cena abrir, quando eu começar como cópia, ou quando algo ficar verdadeiro. Um ator pode ter vários, e todos rodam ao mesmo tempo.

- As **mensagens** fazem os atores conversarem: um envia, todos que escutam começam.
- As **cópias** servem para o que vem em quantidade: gotas de chuva, tiros, tijolos.
- As **variáveis** podem ser de todos ou só de um ator, e cada uma pode aparecer no palco como etiqueta, número grande, barra ou controle deslizante.
- **Meus blocos** são blocos que você inventa, com as próprias entradas.

## Cores

Clique na cor de um bloco para escolher outra: o quadrado tem todos os tons, uma barra tem as cores do arco-íris e a outra a opacidade. Há cores prontas, as últimas que você usou e, em alguns navegadores, um botão que pega uma cor da tela.

Também dá para digitar. As quatro caixas são vermelho, verde, azul (0 a 255) e opacidade (0 a 1), e a linha de baixo aceita um código: `rgba(229, 72, 77, 0.5)`, `#e5484d` ou um nome como `tomato`.

Uma cor também pode vir de um bloco. Em **Aparência** há três: uma cor para guardar em uma variável, uma cor misturada com quatro números e uma parte de uma cor.

## A engrenagem: senão se e senão

O bloco **se** tem uma engrenagem. Clique nela e abre uma janela com as partes do bloco: os botões de baixo acrescentam **senão se**, quantos você quiser, e **senão**. Arraste uma linha pelos pontinhos, ou use as setas, para mudar a ordem em que as condições são conferidas. O X tira uma parte, e os blocos que estavam nela continuam na área de trabalho. O "senão" é sempre o último.

**olhar para**, que compara um valor com vários casos, **tentar** e as fichas também têm engrenagem. Ela está ainda no menu do bloco, com o botão direito.

## Procurar blocos

`Ctrl` + `F` (`Cmd` + `F` no Mac) procura blocos na área de trabalho, e não na página. Escreva palavras do bloco, um nome ou um valor. `Enter` vai para o próximo e `Shift` + `Enter` para o anterior. Os blocos achados em outros atores aparecem embaixo: clique em um para ir até lá.

## Menus: início, pausa e fim

A gaveta **Jogo e menus** decide como o seu jogo começa, espera e termina.

1. Abra a aba **Menus** e escolha um conjunto pronto, ou comece com uma tela vazia. São 9 visuais e 11 tipos de peça: títulos, botões, imagens, controles deslizantes, chaves, grades de fases e mais. Arraste as peças para pôr cada uma no lugar.
2. Diga quando cada menu aparece: antes do jogo, na pausa, no fim, ou só quando um bloco abrir.
3. Cada botão faz algo sozinho (iniciar, continuar, recomeçar, ir para outro menu, fechar o app), ou chama os seus blocos com **quando usarem [botão] no menu**.

Os blocos de **iniciar o jogo**, **pausar**, **continuar**, **terminar** e **fechar o app** funcionam em qualquer lugar, também num ator que você desenhou como botão. Enquanto o jogo espera, os atores, os relógios e a música também esperam. Uma página não pode fechar a aba de quem visita, então num site **fechar o app** volta ao primeiro menu. Os apps de computador e de Android fecham de verdade. O iPhone não deixa nenhum app se fechar sozinho.

O exemplo **O cavaleiro e o dragão** tem menu de início, pausa, ajustes, ajuda e dois finais.

## Fantasias e cenários

A segunda aba mostra as **Fantasias** do ator, ou os **Cenários** quando uma cena está escolhida. À esquerda fica a lista, com quatro jeitos de adicionar: **Biblioteca**, **Pintar**, **Enviar** e **Foto** (da câmera). À direita fica a escolhida: mude o nome, ou clique na imagem para escolher o centro de rotação, o ponto em volta do qual o ator gira.

**Editar no pintor** abre o pintor, que trabalha ponto por ponto:

| Ferramenta | O que faz |
|---|---|
| Selecionar (`S`) | Levanta uma parte do desenho para mover, esticar, girar e copiar. Com `Shift` você escolhe várias peças soltas e alinha todas pelos pontos pretos |
| Pincel, borracha, linha, retângulo, elipse, preencher, conta-gotas (`B` `E` `L` `R` `O` `F` `I`) | Pintam com qualquer cor, espessura e opacidade |
| Texto (`T`) | Textos com 44 fontes para jogos, borda e sombra. Dá para mudar mesmo depois de fechar o pintor |
| Máscara | Esconde partes do desenho sem apagar |
| Área de contato (`C`) | A parte do ator que conta como encostar: o desenho, uma caixa, um círculo ou um polígono |
| Pontos de imagem (`P`) | Pontos com nome, como a ponta de um cano. A gaveta Mover tem blocos que vão até eles |

`Ctrl` com a rodinha aproxima a imagem, e a barra de espaço move. As fontes vêm da internet na primeira vez que você usa.

**Editar formas** abre a sala de desenho, onde tudo é feito de formas e nunca fica borrado. Ela tem ferramentas para desenhar à mão, linhas, retângulos, círculos, triângulos, estrelas e texto. Cada forma pode ser movida, girada, esticada e pintada de novo depois. Você também pode pôr uma imagem do computador. A cruzinha é o ponto em volta do qual o ator gira. O zoom vai até 1600%: use o controle, `Ctrl` com a rodinha ou dois dedos, e segure a barra de espaço para mover o desenho.

## Animações

Muitos atores da biblioteca vêm com vários desenhos: os que têm um número no canto se mexem quando você aponta para eles. As fantasias **andar 1**, **andar 2**, **andar 3** são a animação **andar**. O bloco **tocar a animação** (gaveta **Aparência**) mostra uma depois da outra, e pode ficar dentro de um laço. Dê nomes assim às suas fantasias e elas também viram animação.

## Sons e música

Em **Sons** você escolhe entre 24 músicas e 75 efeitos, grava com o microfone, abre um arquivo, ou inventa um efeito ou uma música inteira. Num efeito, arraste sobre a onda para escolher um pedaço e depois corte ou mude: mais rápido, mais devagar, eco, de trás para frente, robô.

Uma música tem uma **mesa de som**: andamento, tom, o volume e o instrumento de cada parte, e até as notas. O botão **Tocar no jogo** põe os blocos para você. Os blocos de música ficam na gaveta **Som**:

- **Tocar a música sem parar**, ou até o fim. Toca uma por vez, e o jogo continua.
- Parar, pausar e continuar. Mude o volume e a velocidade, ou baixe o volume aos poucos.
- **Batida da música** diz em que ponto a música está, para danças e jogos de ritmo. O exemplo **Pista de dança** usa isso.

Ligue a extensão **Música** para tocar as suas próprias notas, com 16 instrumentos e 13 percussões no ritmo.

## Extensões

O botão no fim das gavetas abre as extensões. Procure pelo nome ou pelo que elas fazem e clique para ligar ou desligar. Se você desligar uma que está em uso, só os blocos dela saem: os cordões se fecham e há um botão para desfazer.

### Para jogos

[[extensions more]]

O **Mundo 2D** tem uma sala própria, no botão do alto da gaveta: escolha um bloco e pinte. O mapa pode ser bem maior que o palco. Os blocos podem ser chão, água, lava, molas ou escadas, e coisas como moedas e chaves ficam por cima. Qualquer ator também pode ser chão: ligue **Barreira** na caixa dele e os outros param ao encostar.

### 3D

[[extensions deep]]

As quatro têm editores próprios: o mundo, os personagens, os robôs e a cidade. Um personagem feito ou trazido de um arquivo `.glb` vira um ator comum, então todos os blocos funcionam com ele. O palco também pode ser em pé, deitado ou quadrado no 3D. O jogo precisa de um aparelho que desenhe em 3D, o que quase todo celular e computador faz.

### Inteligência artificial

[[extensions ai]]

**Inteligência artificial que fica com você.** As extensões de IA são escritas em VelloScript, nas bibliotecas `learn`, `neural`, `vision`, `hearing`, `language` e `agents`, que também vêm com a linguagem VelloScript. Elas rodam dentro do seu navegador. Nenhuma imagem, som ou texto vai para a internet, e os jogos exportados funcionam sem ela.

Para treinar uma IA:

1. Ligue a extensão **Treinar uma IA** e abra a aba **Treinar IA**.
2. Escolha imagens, desenhos, sons ou textos, e dê um nome a cada coisa que ela deve reconhecer.
3. Ponha exemplos. Dez diferentes para cada nome são um bom começo. Mude a luz, o lugar e o tamanho.
4. Aperte **Treinar**, veja a linha subir e teste ali mesmo.
5. Aperte **Usar nos blocos**.

São redes pequenas, feitas para aprender em segundos. Elas sabem o que você mostrou e nada mais. Quando errarem, mostre mais exemplos daquele caso.

O navegador pergunta antes de usar a câmera ou o microfone. Eles desligam quando o jogo para.

Cinco exemplos usam IA: **Duelo de feitiços**, **Bip aprende a conversar**, **O robô acha o caminho**, **Pássaros que evoluem** e **Bolhas com as mãos**.

Para jogar com **Mãos**, **Rosto** ou **Contornos**, fique em um lugar com luz, entre meio metro e dois metros da câmera. **Quem é?** aprende com algumas fotos ou algumas palavras. É uma brincadeira: ela erra, e uma foto consegue enganá-la.

### Placas e aparelhos

[[extensions board]]

Ligue a extensão, use o bloco **conectar** e jogue. O navegador mostra a lista de portas e você escolhe. Funciona no Chrome, no Edge e no Studio instalado, em computadores. No Android, só as que usam Bluetooth (BLE).

| Placa | O que fazer uma vez |
|---|---|
| Arduino | Na IDE do Arduino, abra **Arquivo > Exemplos > Firmata > StandardFirmata** e envie |
| micro:bit, ESP32, Pico | Coloque o [MicroPython](https://micropython.org/download/) na placa. O jogo envia o resto sozinho |
| LEGO SPIKE | Nada. Feche antes o aplicativo da LEGO |
| LEGO EV3 | Ligue o Bluetooth do EV3 e pareie com o computador |
| Raspberry Pi | Rode o [cordel-pi.velo](pi/cordel-pi.velo) nele, como explicado abaixo |
| Makey Makey | Nada |
| HC-05, HC-06 | Pareie com o computador e envie um programa seu que leia a porta serial |

Só um programa usa a porta de cada vez: feche o monitor serial da IDE do Arduino.

**Raspberry Pi.** Com a [VelloScript](https://iagolirapasssos.github.io/velo-lang/) instalada nele, rode:

```text
velo run cordel-pi.velo network
```

Ele mostra um endereço e um código. Coloque os dois no bloco **conectar ao Raspberry**. Sem a palavra `network`, só os jogos do próprio Raspberry se conectam. Uma página da internet só consegue falar com o mesmo computador: para controlar o Raspberry de outro, use o Studio instalado ou um jogo exportado.

**Internet das Coisas.** Os aparelhos e jogos que escutam o mesmo tópico recebem o que é publicado nele. O servidor público é aberto a todos: escolha um tópico que ninguém adivinharia e nunca envie senhas nem dados pessoais.

### Internet e dados

[[extensions net]]

A **IA da internet** precisa de uma chave sua da OpenAI, do Google Gemini, da Groq, da Anthropic ou de outro serviço que fale do mesmo jeito. O Studio pede na primeira vez e guarda só neste navegador. Ela não vai dentro do projeto, do jogo exportado nem dos blocos. Quem jogar o seu jogo usa a própria chave. O serviço cobra pelo uso, então veja os preços antes.

As **Requisições web** só alcançam serviços que deixam páginas usá-los (CORS). A **Criptografia** tranca textos de verdade, mas uma senha escrita nos blocos pode ser lida por quem abrir o projeto.

Os **Anúncios** usam o que já existe na página do CrazyGames ou do Poki, ou o aplicativo que mostra o jogo. No Studio, os anúncios são de mentira.

### App Inventor e Kodular

Exporte o jogo como página web, coloque no aplicativo e mostre em um **WebViewer**. O que o jogo envia chega no evento **WebViewStringChange**:

| O jogo envia | O aplicativo recebe |
|---|---|
| Um texto | O texto |
| Um evento com dados | `{"kind":"event","name":"...","data":...}` |
| Vibrar, notificar, abrir... | `{"kind":"act","act":"...","value":"..."}` |
| Uma pergunta | `{"kind":"ask","id":1,"name":"...","data":...}` |

O aplicativo fala com o jogo pelo **WebViewer.RunJavaScript** ou mudando a **WebViewString**:

```js
cordelApp("pontos", 10)
cordelApp.answer(1, "sim")
```

O primeiro acorda o bloco **quando o app mandar o evento [pontos]**. O segundo responde à pergunta com aquele número. Pela **WebViewString**, as mesmas coisas são `{"name":"pontos","data":10}` e `{"answer":1,"value":"sim"}`.

### As suas extensões

Você pode abrir um pacote de blocos feito no [Criador de blocos](maker.html) ou escrever um em VelloScript. O guia [Criar extensões](extensions.html) mostra como, com um exemplo completo.

## Ver o código

O painel com `<>` mostra o programa VelloScript do ator. Mude o código e os blocos acompanham.

```velo
actor.on_flag(async fn(me) {
  await me.say_for("Hello!", 2)
  for _ in 0..10 {
    me.move(10)
    await me.wait(0.1)
  }
})
```

## Criar um app

O botão **Criar app** monta o jogo ali mesmo, no seu navegador:

| Tipo | O que você recebe |
|---|---|
| Página web | Um arquivo HTML que abre em qualquer lugar |
| Site que se instala | Um .zip para o GitHub Pages ou outra hospedagem. Celular e computador podem instalar |
| Windows, Linux, Raspberry Pi, Mac | Um .zip com o programa. Extraia e abra |
| Android | Um .apk assinado com uma chave sua |
| iPhone e iPad | Um .ipa que você assina com a sua conta Apple |

- Os programas de computador abrem numa janela do navegador que já existe ali (Edge, Chrome, Chromium ou Brave). Com outro navegador, o jogo abre numa aba.
- Eles não têm assinatura paga, então o sistema avisa na primeira vez. No Windows, escolha **Mais informações** e **Executar assim mesmo**. No Mac, abra uma vez e depois escolha **Abrir Mesmo Assim** em **Ajustes do Sistema > Privacidade e Segurança**.
- **Android:** salve a sua chave em um arquivo. Uma versão nova do app só é aceita com a mesma chave. Para o Google Play é preciso um .aab, que o Studio não faz.
- **iPhone:** a Apple não deixa instalar um app sem assinatura. Assine com o Xcode ou o Sideloadly, ou use **Site que se instala**, que não precisa de assinatura.

## Guardar e compartilhar

- Os projetos ficam em **Meus projetos**, neste navegador. Limpar os dados do navegador apaga todos.
- **Salvar em um arquivo** faz um arquivo `.cordel`. Mande para alguém, e a pessoa abre com **Abrir de um arquivo**.
- No menu de um ator você salva só aquele ator, para usar em outro projeto.

## Instalar o Studio

O Studio também funciona sem internet, como programa para Windows, Mac, Linux e Raspberry Pi. Veja [como instalar](install.html).
