# Ideias de AMS2 para a Reiza

[English](README.md)

Ferramentas para o Automobilista 2 e para o servidor dedicado, com o que cada uma resolve, o que faz e uma sugestão para o jogo base. O código é aberto, sob a licença MIT, e as imagens usam dados de exemplo.

| Projeto | O que resolve |
|---|---|
| [AMS2 Overlay](#ams2-overlay) | Informação durante a corrida, na transmissão e na análise de voltas |
| [AMS2 Hub](#ams2-hub) | Operação do servidor dedicado e resultados do campeonato |
| [Addon de incidentes](#addon-de-incidentes) | Identificação de quem causou cada batida |
| [Expulsar por voz](#expulsar-por-voz) | Expulsão de um piloto sem soltar o volante |
| [Monitor de rede](#monitor-de-rede) | Localização da falha quando a conexão cai |
| [Monitor do servidor](#monitor-do-servidor) | Uso de processador, memória e internet do servidor |
| [Liga no Discord](#liga-no-discord) | Inscrição, calendário, classificação e resultados de uma liga |

## AMS2 Overlay

Repositório: [ams2-overlay](https://github.com/GabrielForchesatto/ams2-overlay)

Lê a memória compartilhada do jogo e mostra os dados na tela, em gráficos de transmissão e numa página de análise de voltas. Não altera arquivos do jogo.

### Durante a corrida

- **Classificação:** diferença, última volta, melhor volta e punição pendente de cada piloto (`DT` é drive-through, `SG` é stop & go).
- **Relativo:** carros à frente e atrás na pista, com a diferença em segundos.
- **Delta:** diferença para a melhor volta, previsão da volta e volta ideal.

![Classificação com punições pendentes, relativo e delta](img/pilotagem.png)

- **Combustível:** consumo por volta, voltas restantes e litros que sobram ou faltam até o fim.
- **Pedais:** histórico de freio e acelerador. A linha do freio fica amarela enquanto o ABS atua.

![Widgets de combustível e de pedais](img/combustivel-pedais.png)

**Sugestão para o jogo base:** punição pendente na classificação e na tela do piloto até ser cumprida.

### Análise de voltas

Compara duas voltas. No topo fica a maior perda de tempo; abaixo, a pista com os trechos perdidos em laranja e os gráficos de velocidade, freio, acelerador, volante e marcha.

![Comparação de duas voltas em Interlagos](img/analise.png)

A tabela mostra, para cada curva, o tempo perdido, a velocidade mínima, o ponto de freada de cada volta e a variação entre as freadas.

![Tabela de comparação por curva](img/curvas.png)

**Sugestão para o jogo base:** comparação de voltas no fim da sessão.

### Transmissão

Gráficos para quem assiste, na tela ou no OBS: classificação, torre, mapa, piloto na câmera com setores ao vivo, batalha por posição, punições e eventos. Na classificação, um aviso indica o piloto que começa o último setor à frente da própria melhor volta.

![Piloto na câmera, aviso de volta melhor, batalha, punições e eventos](img/transmissao.png)

**Sugestão para o jogo base:** gráficos de transmissão no modo espectador.

## AMS2 Hub

Repositório: [ams2-hub](https://github.com/GabrielForchesatto/ams2-hub)

Reúne em uma janela a operação do servidor dedicado, hoje feita por um arquivo de texto e um console.

- Liga e desliga o servidor e define a senha de entrada.
- Liga junto os programas selecionados: expulsar por voz e monitores.
- Reúne as telas de resultados, voz, incidentes e monitores.

![Tela do servidor no Hub](img/servidor.png)

A tela **Resultados** usa o arquivo gravado pelo próprio servidor. Mostra a classificação do campeonato, cada corrida, os recordes por pista e o histórico de cada piloto, com vitórias, pódios, poles e pontos. Pode ficar só no PC, ser aberta na rede local ou virar um site.

![Histórico de um piloto na tela Resultados](img/piloto.png)

**Situação:** testado por pouco tempo com o servidor real. A tela Resultados foi conferida com 451 corridas.

**Sugestão para o jogo base:** uma janela para o servidor dedicado e uma página de resultados e recordes por servidor.

## Addon de incidentes

Repositório: [ams2-incidents-addon](https://github.com/GabrielForchesatto/ams2-incidents-addon)

Pontos de incidente no servidor dedicado, cobrados só de quem causou o contato. O servidor informa que dois carros se tocaram, mas não quem causou; o addon decide pela trajetória dos carros nos segundos anteriores.

- Reconhece batida por trás, mergulho, fechada, volta à pista em cima de outro carro e freada sem motivo.
- Sem um culpado claro, ninguém recebe pontos.
- Três modos: só anotar, avisar no chat, ou avisar e expulsar.

Na simulação abaixo, o carro 1 bate na traseira do carro 2. A tabela compara a decisão da versão anterior, que usava a força da batida, com a da versão atual.

![Batida simulada e pontos cobrados em cada versão](img/batida.png)

**Situação:** 918 decisões certas em 920 simulações. Ainda não foi usado numa corrida real.

**Sugestão para o jogo base:** o evento `Impact` informar quem bateu em quem, a velocidade relativa e a posição dos dois carros. Punições como drive-through, stop & go e tempo disponíveis na API Lua.

## Expulsar por voz

Repositório: [ams2-voice-kick](https://github.com/GabrielForchesatto/ams2-voice-kick)

Expulsa um piloto do servidor dedicado por comando de voz.

- Frase configurável, seguida do nome do piloto.
- Reconhecimento no próprio PC, sem internet, limitado aos nomes que estão no lobby.
- Apelidos e gravação da própria voz para nicks difíceis de reconhecer.

A coluna **Como falar** mostra o que dizer para cada piloto.

![Lista de pilotos e como falar cada nome](img/voz.png)

**Situação:** já usado numa corrida real.

**Sugestão para o jogo base:** menu do organizador acessível pelo volante e banimento temporário na API Lua.

## Monitor de rede

Repositório: [ams2-network-monitor](https://github.com/GabrielForchesatto/ams2-network-monitor)

Quando a Steam perde o servidor de login por alguns segundos, o jogo tira o piloto da sessão, mesmo com a internet funcionando. O monitor testa o modem, o provedor e a internet uma vez por segundo e mostra qual trecho falhou em cada queda.

![Três quedas de exemplo, com o trecho provável da falha](img/rede.png)

**Sugestão para o jogo base:** aguardar de 30 a 60 segundos a reconexão da Steam antes de tirar o piloto da sessão.

## Monitor do servidor

Repositório: [ams2-server-monitor](https://github.com/GabrielForchesatto/ams2-server-monitor)

Grava processador, memória, envio de internet e ping do servidor dedicado uma vez por segundo e compara duas corridas. Numa medição com 17 pilotos, o servidor usou cerca de 9% de um núcleo do processador e 2,7 Mbps de envio.

**Sugestão para o jogo base:** esses números na tela e na API do servidor.

## Liga no Discord

Repositório: [ams2-discord-league](https://github.com/GabrielForchesatto/ams2-discord-league)

Bot que administra uma liga no Discord.

- Inscrição, próxima corrida, classificação e perfil do piloto por botões, em um canal.
- Resultado enviado pelo servidor ao fim da corrida; o organizador só confirma a etapa.
- Hospedagem no plano gratuito da Cloudflare.

**Situação:** no ar, ainda sem uma corrida oficial.

**Sugestão para o jogo base:** envio automático de resultados pelo servidor dedicado e ligas dentro do jogo.

---

As [notas técnicas](NOTAS-TECNICAS.md) listam as limitações encontradas na memória compartilhada e no servidor dedicado.

Projeto da comunidade, sem ligação com a Reiza Studios. Automobilista 2 e as suas marcas pertencem aos seus donos.
