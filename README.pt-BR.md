# Ideias de AMS2 para a Reiza

[English](README.md)

Sou Gabriel Forchesatto, do Brasil. Corro de Automobilista 2 online, hospedo um servidor dedicado para o meu grupo e transmito algumas corridas. Quando faltava alguma coisa, eu fazia. Esta página mostra **o que fiz, por quê, e o que eu gostaria de ver no jogo base**. Cada projeto tem o seu repositório, aberto sob a licença MIT, com dados de exemplo inventados.

**Se você trabalha na Reiza:** eu gostaria muito de ajudar a levar isso para o jogo. Veja [como posso ajudar](#como-posso-ajudar).

![Análise de voltas](https://raw.githubusercontent.com/GabrielForchesatto/ams2-overlay/main/docs/img/analise-de-voltas.png)

## Se só cinco coisas pudessem ser feitas

1. **Dizer quem causou o contato.** Colocar no evento `Impact` do servidor dedicado quem bateu em quem, a velocidade relativa e a posição dos dois. Pontos de incidente justos, feitos pela Reiza ou pela comunidade, dependem disso.
2. **Não encerrar a sessão numa queda curta do Steam.** Quando o Steam perde o login por alguns segundos, a sessão online fecha mesmo com a internet funcionando.
3. **Punições pela API Lua do servidor**: drive-through, stop & go, tempo e bandeira preta. Hoje um addon só consegue escrever no chat ou expulsar.
4. **A punição pendente sempre na tela**, para o piloto e na classificação.
5. **Uma janela para o servidor dedicado**, no lugar de um arquivo de texto e um console.

## O que fiz e o que o jogo poderia ter

### Na pista

| O que fiz | Por quê | Ideia para o jogo base |
|---|---|---|
| Relativo e classificação com diferenças e a punição de cada piloto · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Para saber se o carro da frente ainda tem punição a cumprir | Coluna de punição e um aviso que fica até ela ser cumprida |
| Delta com volta prevista e volta ideal · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Para ver quanto ainda dá para tirar do carro, setor por setor | Volta ideal no HUD do jogo |
| Combustível estimado desde a primeira volta, lembrado por pista e carro · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Para saber cedo se dá para chegar ao fim | Combustível até o fim no HUD, começando pelas corridas anteriores |
| Páginas trocadas pelo direcional do volante · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Tudo num lugar só, com as mãos no volante | Um painel de páginas do próprio jogo, igual em todos os carros |
| Análise de voltas: duas voltas comparadas curva a curva, com os dois carros na pista no mesmo instante · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Gráfico de telemetria é difícil de ler. Uma frase como "você freou 7 m antes" é fácil | Comparação de voltas depois da sessão |

### Transmissão

| O que fiz | Por quê | Ideia para o jogo base |
|---|---|---|
| Torre, piloto em foco com setores ao vivo, batalha, mapa, eventos e barra da sessão, na tela ou no OBS · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Quem assiste precisa das diferenças, das disputas e das punições | Gráficos de transmissão no modo espectador |
| Aviso quando um piloto começa o setor 3 à frente da própria melhor volta · [overlay](https://github.com/GabrielForchesatto/ams2-overlay) | Quem dirige a transmissão troca a câmera antes de a volta terminar | Sugestão de câmera para disputas e voltas rápidas |
| Gravador que salva todos os carros enquanto um replay passa · [overlay, `tools/gravador-replay`](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) | Para estudar uma corrida depois, é preciso deixar o replay inteiro passar | Exportar os dados do replay (posição, velocidade, voltas) num formato aberto |

### Corrida limpa online

| O que fiz | Por quê | Ideia para o jogo base |
|---|---|---|
| Pontos de incidente cobrados só de quem causou a batida, pela trajetória, com detecção de freada sem motivo · [addon de incidentes](https://github.com/GabrielForchesatto/ams2-incidents-addon) | O servidor avisa o contato, mas não diz quem causou. Cobrar dos dois é injusto | Pontos de incidente no próprio jogo, com os dados da física, e limites definidos por quem organiza |
| Expulsar por voz num servidor dedicado, sem internet, com a sua frase e só nomes que estão no lobby · [expulsar por voz](https://github.com/GabrielForchesatto/ams2-voice-kick) | Quem organiza também está correndo | Menu do organizador no volante, comandos por voz ou botão, banimento com tempo |
| *Não construído, só ideia:* comparar velocidade máxima e setores entre carros iguais e apontar o que não combina | O organizador não tem como distinguir um piloto muito rápido de um arquivo alterado | Um relatório para o organizador, e a conferência dos arquivos do carro ao entrar |

### Hospedar

| O que fiz | Por quê | Ideia para o jogo base |
|---|---|---|
| Um programa, só para o servidor dedicado, para ligar, definir a senha e acompanhar tudo · [hub](https://github.com/GabrielForchesatto/ams2-hub) | Hospedar exige editar um arquivo de texto e deixar um console aberto | Janela oficial para o servidor dedicado, com os addons e os ajustes deles |
| Processador, envio e ping gravados a cada segundo, com comparação entre corridas · [monitor do servidor](https://github.com/GabrielForchesatto/ams2-server-monitor) | Para saber se a travada vem do servidor, do PC ou da internet | A saúde do servidor na tela dele e na API |
| Registro das quedas do Steam e do Discord e de onde a conexão falhou · [monitor de rede](https://github.com/GabrielForchesatto/ams2-network-monitor) | Os lobbies caíam no meio da corrida | Tolerância a quedas curtas e volta para a mesma sessão |

### Ligas e comunidade

| O que fiz | Por quê | Ideia para o jogo base |
|---|---|---|
| Liga dentro do Discord: inscrição, calendário, classificação e resultado automático · [liga no Discord](https://github.com/GabrielForchesatto/ams2-discord-league) | Para tocar uma liga sem planilha | Ligas no jogo, ou pelo menos um webhook de resultados no servidor |
| Campeonato dentro do hub: classificação, pilotos e recordes por pista, com página opcional para a rede ou um site · [hub](https://github.com/GabrielForchesatto/ams2-hub) | Para as corridas do grupo terem história | Uma página para cada servidor, com recordes por pista e categoria |

## Para quem cuida da memória compartilhada

O que precisei e não encontrei:

- previsão do tempo;
- diferença para cada carro, já calculada;
- bordas da pista, ou a posição lateral do carro em relação a elas;
- dados dos pneus dos outros carros, pelo menos o composto;
- punições em segundos e avisos de limite de pista;
- campos que sejam sempre do jogador. Ao assistir a outro carro, os campos "do jogador" seguem a câmera.

E também: com o jogo na frente, os atalhos do Windows (`RegisterHotKey`, Print Screen) param de funcionar. Os overlays precisam consultar o teclado o tempo todo.

## Para quem cuida do servidor dedicado

- **`Impact`**: dizer quem bateu em quem, com velocidade relativa e posições.
- **Punições e banimento com tempo** na API Lua.
- **`SavePersistentData`** para o servidor enquanto grava: com 4,8 MB, uns 230 ms por vez. Poderia gravar em segundo plano.
- **Lua restrito**: faltam `os.remove`, `os.rename`, criar pastas e `coroutine`. Descobri por tentativa; uma página com o que é permitido ajudaria.
- **`server.cfg`**: uma opção no lugar errado é ignorada em silêncio. Os meus arquivos de equilíbrio (`ballastFile`, `powerScalarFile`, `dragScalarFile`) não faziam nada porque estavam dentro de `sessionAttributes`.
- **API HTTP**: no meu caso ela responde 401 a pedidos do próprio PC. Ainda não confirmei a causa.
- **CGNAT**: quem não recebe do provedor um endereço IPv4 público não consegue hospedar, e o servidor não funciona com IPv6. Um relay como o da Steam resolveria.

## O que já foi testado

| Projeto | Situação em 22/12/2026 |
|---|---|
| Overlay | Em uso com o jogo desde novembro. Algumas telas mais novas só foram testadas com dados simulados |
| Expulsar por voz | Usado em corrida; primeira expulsão em 20/12 |
| Monitores do servidor e de rede | Usados em corridas de verdade |
| Hub | Teste curto com o servidor de verdade; falta uma noite de corrida inteira. A tela de resultados foi conferida com 451 corridas do meu servidor |
| Liga no Discord | No ar, testes automáticos passam; falta a primeira corrida de verdade |
| Addon de incidentes | 920 batidas simuladas em cada uma de seis condições de internet; falta corrida de verdade |

## Como posso ajudar

- **Mostrar como cada projeto funciona**: o código, as decisões, o que deu errado e o que eu faria diferente.
- **Transformar uma ideia em proposta**: primeiro as telas, depois um protótipo para experimentar. Vários projetos daqui começaram assim.
- **Testar como quem hospeda**: servidor dedicado, addons Lua, memória compartilhada e corridas online com um grupo de verdade, com medidas e não só impressões.
- **Escrever exemplos e documentação** da API Lua do servidor e da memória compartilhada, em português e inglês.

Abra uma [issue](https://github.com/GabrielForchesatto/ams2-ideas-for-reiza/issues) em português ou inglês, que eu respondo. O código é MIT: usem o que for útil, sem precisar pedir.

Projeto da comunidade, sem ligação com a Reiza Studios. Automobilista 2 e as suas marcas pertencem aos seus donos.
