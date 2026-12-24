# Guia do Studio

No Cordel Studio você faz jogos e histórias com blocos. Tudo fica no seu navegador, e nada é enviado para um servidor.

## Seu primeiro jogo

1. Abra o [Studio](studio.html). O tatu Tito já está no palco, com alguns blocos.
2. Aperte **Jogar**. Aperte **Parar** quando quiser mudar alguma coisa.
3. Clique em uma gaveta à esquerda, por exemplo **Mover**, e arraste um bloco para a área de trabalho. Os cartões ficam pendurados um embaixo do outro, como num cordão.
4. Clique em **Pôr um ator** e escolha alguém da biblioteca. Cada ator tem os próprios blocos.
5. Dê um nome ao projeto, no alto. Ele é salvo neste navegador enquanto você trabalha.

O botão **Exemplos** tem 37 jogos completos. Abra um, jogue e mude os números para ver o que acontece. É o jeito mais rápido de aprender.

## O palco

O meio do palco é x 0, y 0. No formato clássico, x vai de -240 a 240 e y de -180 a 180. No menu você escolhe um palco largo, de celular ou quadrado.

- Arraste um ator no palco para mudar o lugar dele. O lugar, o tamanho e a direção estão nas caixas embaixo.
- O olho mostra ou esconde o ator quando o jogo começa.
- **Todas as cenas** diz em que cenas o ator aparece.
- Clique em uma cena para ver os blocos do próprio palco.

## Blocos que começam coisas

Um programa precisa de um cartão de topo redondo para começar: quando o jogo começar, quando uma tecla for apertada, quando clicarem em mim, quando chegar uma mensagem, quando uma cena abrir, quando eu começar como cópia, ou quando algo ficar verdadeiro. Um ator pode ter vários, e todos rodam ao mesmo tempo.

- As **mensagens** fazem os atores conversarem: um envia, todos que escutam começam.
- As **cópias** servem para o que vem em quantidade: gotas de chuva, tiros, tijolos.
- As **variáveis** podem ser de todos ou só de um ator, e cada uma pode aparecer no palco como etiqueta, número grande, barra ou controle deslizante.
- **Meus blocos** são blocos que você inventa, com as próprias entradas.

## Desenhos

Cada ator tem fantasias, e cada cena é um desenho. Em **Desenhos** há ferramentas para desenhar à mão, linhas, retângulos, círculos, triângulos, estrelas e texto. Cada forma pode ser movida, girada, esticada e pintada de novo depois. Você também pode pôr uma imagem do computador. A cruzinha é o ponto em volta do qual o ator gira.

## Sons e música

Em **Sons** você escolhe da biblioteca, grava com o microfone, abre um arquivo ou inventa um efeito. Arraste sobre a onda para escolher um pedaço e depois corte ou mude: mais rápido, mais devagar, eco, de trás para frente, robô.

Ligue a extensão **Música** para tocar 16 instrumentos e 13 percussões no ritmo.

## Extensões

O botão no fim das gavetas liga e desliga extensões:

| Extensão | O que ela dá |
|---|---|
| Caneta | Os atores riscam por onde passam e carimbam cópias de si |
| Música | Notas, percussão e melodias inteiras |
| Gravidade | Cair, pular, chão firme, paredes e quicar |
| Câmera | Mundos maiores que a tela, aproximar e tremer |
| Voz e celular | Fala em voz alta, ouve o barulho do lugar, vibra |
| Memória | Guarda recordes para a próxima vez que alguém jogar |
| Aprender com exemplos | Um pequeno classificador: mostre exemplos e pergunte com o que algo se parece |

Você também pode abrir um pacote de blocos feito no [Criador de blocos](maker.html).

## Ver o código

O painel com `<>` mostra o programa Velo do ator. Mude o código e os blocos acompanham.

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
