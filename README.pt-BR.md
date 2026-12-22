# Ideias de AMS2 para a Reiza

[English](README.md)

Sou Gabriel Forchesatto, do Brasil. Corro de Automobilista 2, hospedo um servidor dedicado para o meu grupo e transmito algumas corridas. Quando alguma coisa atrapalhava a noite de corrida, eu tentava resolver.

Esta página acompanha uma dessas noites, de abrir o servidor até saber quem ganhou. Cada capítulo conta **o problema que eu tinha, a solução em que pensei, como construí e o projeto que saiu disso**. No fim de cada um está o que o jogo base poderia ter, para ninguém mais precisar do meu remendo.

| Momento | O problema | O que saiu disso |
|---|---|---|
| Antes da corrida | [Hospedar é um arquivo de texto e um console](#1-hospedar-é-um-arquivo-de-texto-e-um-console) | [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub) |
| Durante | [Corro sem saber quem ainda vai ter que parar](#2-corro-sem-saber-quem-ainda-vai-ter-que-parar) | [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay) |
| Durante | [Na batida, a vítima também paga](#3-na-batida-a-vítima-também-paga) | [Addon de incidentes](https://github.com/GabrielForchesatto/ams2-incidents-addon) |
| Durante | [Alguém precisa ser expulso, e eu estou pilotando](#4-alguém-precisa-ser-expulso-e-eu-estou-pilotando) | [Expulsar por voz](https://github.com/GabrielForchesatto/ams2-voice-kick) |
| Durante | [O lobby cai e ninguém sabe por quê](#5-o-lobby-cai-e-ninguém-sabe-por-quê) | Monitores de [rede](https://github.com/GabrielForchesatto/ams2-network-monitor) e do [servidor](https://github.com/GabrielForchesatto/ams2-server-monitor) |
| Durante | [Quem assiste à transmissão se perde](#6-quem-assiste-à-transmissão-se-perde) | Gráficos de TV no [overlay](https://github.com/GabrielForchesatto/ams2-overlay) |
| Depois | [Sei que fui mais lento, mas não onde](#7-sei-que-fui-mais-lento-mas-não-onde) | Análise de voltas no [overlay](https://github.com/GabrielForchesatto/ams2-overlay) |
| Depois | [Quem ganhou, e quem lidera o campeonato?](#8-quem-ganhou-e-quem-lidera-o-campeonato) | Resultados no [hub](https://github.com/GabrielForchesatto/ams2-hub) e a [liga no Discord](https://github.com/GabrielForchesatto/ams2-discord-league) |

O texto antes de cada imagem diz o que olhar nela. Todos os pilotos que aparecem são inventados. Os projetos são todos abertos, sob a licença MIT.

---

## Antes da corrida

### 1. Hospedar é um arquivo de texto e um console

**O problema.** Para abrir o servidor, eu editava o `server.cfg` na mão, e deixava uma janela de console aberta o tempo todo. Uma opção no lugar errado é ignorada em silêncio: os meus arquivos de equilíbrio não faziam nada porque estavam um nível abaixo do que deviam.

**A solução.** Uma janela só com o que quem hospeda usa de verdade: um botão para ligar e desligar, a senha, quantos pilotos entraram e o que deve ligar junto com o servidor.

**Como construí.** Um programa de Windows que grava a senha no `server.cfg`, abre o servidor dedicado e acompanha o registro dele. O servidor roda separado, então fechar a janela não acaba com a corrida. Na imagem, o servidor está ligado, com 9 de 24 pilotos.

![Hub com o servidor ligado, a senha e o que liga junto](img/servidor.png)

**O projeto:** [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub). Testado por pouco tempo com o servidor de verdade; falta uma noite de corrida inteira.

**No jogo base:** uma janela oficial para o servidor dedicado, com aviso quando uma opção vai ser ignorada.

---

## Durante a corrida

### 2. Corro sem saber quem ainda vai ter que parar

**O problema.** O carro da frente tem um drive-through para cumprir. Se eu soubesse, não arriscaria a ultrapassagem. A minha própria punição aparece numa mensagem, some, e esquecer dela é desclassificação.

**A solução.** Pôr na tela o que muda uma decisão: a punição pendente de cada piloto, a distância para os carros em volta, o combustível até o fim e a volta ideal.

**Como construí.** Um programa que lê a memória compartilhada que o jogo já publica e desenha por cima, sem tocar nos arquivos do jogo. Ele calcula o que o jogo não entrega, como as diferenças e a volta ideal. A primeira versão usava 27% de um núcleo; hoje usa cerca de 10%.

Na imagem, eu sou a linha azul. As etiquetas laranja, à esquerda, são punições pendentes (`DT` é drive-through, `SG` é stop & go): o segundo e o quarto ainda vão ter que parar, e eu também. À direita, a volta atual está 0,184 s mais lenta que a minha melhor, e a última linha é a volta ideal.

![Classificação com punições pendentes, relativo e delta](img/pilotagem.png)

**O projeto:** [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay). Em uso com o jogo desde novembro.

**No jogo base:** uma coluna de punição na classificação e um aviso que fica até ela ser cumprida.

### 3. Na batida, a vítima também paga

**O problema.** Eu queria pontos de incidente, como em outros simuladores. O servidor avisa que dois carros se tocaram, mas não diz quem causou. A minha primeira versão usava a força da batida, que é parecida dos dois lados, e quase sempre cobrava dos dois.

**A solução.** Olhar o que aconteceu antes do contato. Quem veio mais rápido por trás, mergulhou, fechou a porta ou freou sem motivo é quem causou. Na dúvida, ninguém paga.

**Como construí.** Um addon que guarda os últimos segundos da posição de cada carro e decide pela trajetória dos dois. Para testar sem estragar corridas de verdade, fiz um simulador com 23 tipos de incidente, repetidos 40 vezes cada. A primeira versão acertava cerca de 25%; a atual, 918 de 920.

Na imagem, o carro 1 está para bater atrás do carro 2. Na tabela, o addon antigo deu 2 pontos ao carro 2, a vítima. O novo dá os pontos ao carro 1.

![Batida simulada: a versão antiga culpa a vítima, a nova o piloto certo](img/batida.png)

**O projeto:** [Addon de incidentes](https://github.com/GabrielForchesatto/ams2-incidents-addon). Testado só em simulações até agora; falta uma corrida de verdade.

**No jogo base:** a física já sabe quem bateu em quem. Se o evento `Impact` do servidor dissesse isso, com a velocidade relativa e a posição dos dois, fazer pontos de incidente justos seria simples.

### 4. Alguém precisa ser expulso, e eu estou pilotando

**O problema.** Quando um piloto está estragando a corrida, quem organiza precisa abrir o menu do lobby e achar o nome. Nas minhas corridas, quem organiza sou eu, e estou pilotando.

**A solução.** Falar. Uma frase e o nome do piloto, sem largar o volante.

**Como construí.** Um reconhecimento de voz que roda no PC, sem internet, e só aceita os nomes que estão no lobby naquele momento. O programa passa o pedido a um addon no servidor, que expulsa o piloto. A frase pode ser trocada, e os nicks difíceis podem ser treinados com a própria voz.

Na imagem, a lista de pilotos e, na segunda coluna, o que dizer para cada um. "xX_Br4b0_Xx" não dá para pronunciar, então ganhou o apelido "bravo".

![Pilotos no lobby e como falar cada nome](img/voz.png)

**O projeto:** [Expulsar por voz](https://github.com/GabrielForchesatto/ams2-voice-kick), para servidores dedicados. A primeira expulsão numa corrida de verdade foi em 20/12/2026.

**No jogo base:** um menu do organizador que funcione pelo volante, e banimento com tempo na API Lua do servidor.

### 5. O lobby cai e ninguém sabe por quê

**O problema.** Os lobbies caíam no meio da corrida, e outras noites tinham travadas. Eu não sabia dizer se era o servidor, o meu PC, a minha internet ou o jogo.

**A solução.** Gravar tudo durante a corrida e olhar depois.

**Como construí.** Dois gravadores pequenos. Um anota, a cada segundo, o processador, a memória e o envio de internet do servidor. O outro faz ping no modem, no provedor e na internet, e junta isso com a hora em que o Steam e o Discord caíram.

A imagem, com dados de exemplo, mostra três quedas numa noite, cada uma com o seu suspeito. Na primeira, nenhum ping se perdeu no minuto anterior: a internet estava boa, e as conexões foram cortadas.

![Três quedas de conexão, cada uma com o seu suspeito](img/rede.png)

**O que descobri:** com 17 pilotos, o servidor usa só cerca de 9% de um núcleo e 2,7 Mbps. E, quando o Steam perde o login por alguns segundos, o jogo encerra a sessão online mesmo com a internet funcionando.

**Os projetos:** [monitor de rede](https://github.com/GabrielForchesatto/ams2-network-monitor) e [monitor do servidor](https://github.com/GabrielForchesatto/ams2-server-monitor), os dois já usados em corridas.

**No jogo base:** esperar de 30 a 60 segundos o Steam voltar antes de encerrar a sessão, e deixar o piloto retornar à mesma posição.

### 6. Quem assiste à transmissão se perde

**O problema.** Só a imagem do jogo não diz ao público as diferenças, quem disputa o quê ou quem tem punição. E uma boa volta de classificação pode acabar antes de eu apontar a câmera para ela.

**A solução.** Gráficos de televisão, e um aviso para quem escolhe a câmera.

**Como construí.** O overlay já tinha os dados, então desenhei tudo de novo para quem assiste, na tela ou em páginas para o OBS. O aviso compara os dois primeiros setores de cada piloto com a melhor volta dele.

Na imagem, o piloto que está na câmera fica no alto, à esquerda. À direita está o aviso: Okafor está 0,215 s mais rápido que a melhor volta dele e pode ir para quarto, então é hora de mostrá-lo. Embaixo, a disputa pelo quinto lugar, as punições e os últimos acontecimentos.

![Gráficos de transmissão: piloto na câmera, volta melhor, batalha, punições e eventos](img/transmissao.png)

**O projeto:** faz parte do [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay).

**No jogo base:** gráficos de transmissão no modo espectador, com sugestão de câmera para disputas e voltas rápidas.

---

## Depois da corrida

### 7. Sei que fui mais lento, mas não onde

**O problema.** O resultado diz quanto fui mais lento. Um gráfico de telemetria diria onde, mas ler telemetria exige prática.

**A solução.** Dizer em palavras, e mostrar na pista.

**Como construí.** O overlay grava cada volta completa. Uma página acha as curvas, alinha duas voltas pela distância percorrida e calcula quanto se perdeu em cada uma.

Na imagem, a minha volta (azul) contra a melhor (branco). A frase no alto resume: a maior perda foi na curva 7, por frear 7 m antes. Na pista, o laranja marca onde se perdeu tempo.

![Uma volta comparada com a melhor em Interlagos](img/analise.png)

**O projeto:** faz parte do [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay). As voltas da imagem são simuladas.

**No jogo base:** comparação de voltas no fim da sessão. O jogo já tem todos os dados; aqui, cada volta ocupa 32 KB.

### 8. Quem ganhou, e quem lidera o campeonato?

**O problema.** O servidor grava toda corrida, num arquivo feito para máquinas. Para ter um campeonato, alguém precisa copiar os resultados para uma planilha, e os pilotos dependem do organizador para saber os pontos ou a próxima corrida.

**A solução.** Fazer o resultado ir sozinho do servidor até onde as pessoas olham: uma tabela no PC, um site para quem quiser e o Discord.

**Como construí.** O hub lê o arquivo do servidor depois de cada corrida, soma os pontos e pode gravar um site pronto, sem SteamID. No Discord, um bot recebe o mesmo resultado, atualiza a classificação e cuida da inscrição e do calendário.

Na imagem, a classificação depois de seis corridas inventadas: pontos, corridas, vitórias, pódios, poles e chegada média.

![Classificação do campeonato](img/resultados.png)

**Os projetos:** a tela Resultados do [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub), conferida com 451 corridas do meu servidor, e a [liga no Discord](https://github.com/GabrielForchesatto/ams2-discord-league), no ar e à espera da primeira corrida.

**No jogo base:** uma página de resultados para cada servidor e, mais adiante, ligas dentro do jogo.

---

## O que essas histórias têm em comum

Em quase todas, a informação já existe dentro do jogo, e eu precisei adivinhar, medir ou reconstruir pelo lado de fora. Por isso, se eu pudesse pedir só cinco coisas, seriam estas:

1. **Dizer quem causou o contato**, no evento `Impact` do servidor. É o que falta para pontos de incidente justos ([história 3](#3-na-batida-a-vítima-também-paga)).
2. **Aguentar uma queda curta do Steam** sem acabar com a corrida de todo mundo ([história 5](#5-o-lobby-cai-e-ninguém-sabe-por-quê)).
3. **Punições pela API Lua do servidor**: drive-through, stop & go, tempo e bandeira preta. Hoje um addon só consegue escrever no chat ou expulsar ([histórias 3](#3-na-batida-a-vítima-também-paga) e [4](#4-alguém-precisa-ser-expulso-e-eu-estou-pilotando)).
4. **A punição pendente sempre na tela**, para o piloto e na classificação ([história 2](#2-corro-sem-saber-quem-ainda-vai-ter-que-parar)).
5. **Uma janela para o servidor dedicado** ([história 1](#1-hospedar-é-um-arquivo-de-texto-e-um-console)).

## Como posso ajudar

- **Mostrar como cada projeto funciona**: o código, as decisões, o que deu errado e o que eu faria diferente.
- **Transformar uma ideia em proposta**: primeiro as telas, depois um protótipo para experimentar. Vários projetos daqui começaram assim.
- **Testar como quem hospeda**: servidor dedicado, addons Lua, memória compartilhada e corridas online com um grupo de verdade, com medidas e não só impressões.
- **Escrever exemplos e documentação** da API Lua do servidor e da memória compartilhada, em português e inglês.

Abra uma [issue](https://github.com/GabrielForchesatto/ams2-ideas-for-reiza/issues) em português ou inglês, que eu respondo. O código é MIT: usem o que for útil, sem precisar pedir.

## Notas técnicas

Para quem cuida dessas partes do jogo, os detalhes por trás das histórias.

<details>
<summary><b>Memória compartilhada</b>: o que precisei e não encontrei</summary>

- previsão do tempo;
- diferença para cada carro, já calculada;
- bordas da pista, ou a posição lateral do carro em relação a elas;
- dados dos pneus dos outros carros, pelo menos o composto;
- punições em segundos e avisos de limite de pista;
- campos que sejam sempre do jogador. Ao assistir a outro carro, os campos "do jogador" seguem a câmera.

E também: com o jogo na frente, os atalhos do Windows (`RegisterHotKey`, Print Screen) param de funcionar, e os overlays precisam consultar o teclado o tempo todo. Já a memória compartilhada continua publicando todos os carros enquanto um replay passa, então um [gravador](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) pequeno consegue salvar a corrida inteira; exportar o replay num formato aberto evitaria esperar ele passar.

</details>

<details>
<summary><b>Servidor dedicado</b>: o que atrapalhou</summary>

- **`Impact`** não diz quem bateu em quem.
- **Punições e banimento com tempo** não existem na API Lua.
- **`SavePersistentData`** para o servidor enquanto grava: com 4,8 MB, uns 230 ms por vez. Poderia gravar em segundo plano.
- **Lua restrito**: faltam `os.remove`, `os.rename`, criar pastas e `coroutine`. Descobri por tentativa; uma página com o que é permitido ajudaria.
- **`server.cfg`**: uma opção no lugar errado é ignorada em silêncio. Os meus arquivos de equilíbrio (`ballastFile`, `powerScalarFile`, `dragScalarFile`) não faziam nada porque estavam dentro de `sessionAttributes`.
- **API HTTP**: no meu caso ela responde 401 a pedidos do próprio PC. Ainda não confirmei a causa.
- **CGNAT**: quem não recebe do provedor um endereço IPv4 público não consegue hospedar, e o servidor não funciona com IPv6. Um relay como o da Steam resolveria.
- **Arquivos alterados**: o organizador não tem como distinguir um piloto muito rápido de um carro alterado. Conferir os arquivos do carro ao entrar ajudaria.

</details>

Projeto da comunidade, sem ligação com a Reiza Studios. Automobilista 2 e as suas marcas pertencem aos seus donos.
