# Ideias de AMS2 para a Reiza

[English](README.md)

Estou em sexto, faltam oito voltas e o carro da frente parece mais lento que o meu. Passo agora ou espero? Depende de ele ter ou não um drive-through para cumprir, de quanto combustível me sobra, e de eu estar mesmo mais rápido ou só no vácuo dele.

Foi por causa de perguntas assim que comecei a fazer ferramentas para o Automobilista 2. Primeiro para mim, depois para o grupo com quem corro, para o servidor que hospedo e para quem assiste às nossas corridas.

Sou Gabriel Forchesatto. Aqui eu conto de onde saiu cada uma, o que deu errado no caminho e o que eu gostaria de encontrar pronto dentro do jogo. O código está todo aberto, e os pilotos que aparecem nas imagens são inventados.

## Passo agora ou espero?

A classificação do overlay mostra a última volta e a melhor volta de cada piloto. Com duas ou três voltas já dá para ver quem está chegando, mesmo que ainda esteja dez segundos atrás.

A etiqueta laranja ao lado do nome é uma punição que o piloto ainda não cumpriu. Na imagem, o segundo colocado tem um drive-through (`DT`) e o quarto, um stop & go (`SG`). Quem está em sexto não precisa arriscar nada contra esses dois: eles vão parar sozinhos. O sexto, na linha azul, também tem um `DT`, e é bom que não esqueça.

![Classificação com última volta, melhor volta e punições pendentes; ao lado, o relativo e o delta](img/pilotagem.png)

O widget de combustível já arrisca uma estimativa na primeira volta, marcada com ≈. Depois troca pelo consumo medido, guarda meia volta de margem e diz quantos litros sobram ou faltam até a bandeirada. Se vai faltar, prefiro saber na volta 5 do que na penúltima.

E tem os pedais. O gráfico desenha os últimos segundos de freio e acelerador, e a linha do freio passa de vermelha para amarela enquanto o ABS trabalha. Se o amarelo aparece só na pancada inicial, tudo bem. Se continua até o meio da curva, estou pedindo mais do que o pneu aguenta, e dá para corrigir na volta seguinte.

![Combustível: 16,9 voltas no tanque e 10,9 litros de sobra no fim. Pedais: o acelerador sai e o freio entra](img/combustivel-pedais.png)

Quase tudo isso sai da memória compartilhada que o jogo já publica. A diferença para cada carro não vem pronta, então eu marco a hora em que cada um passa por pontos a cada dez metros da pista e comparo. A primeira versão gastava 27% de um núcleo do processador, muito para algo que roda junto com o jogo. Passei a redesenhar só o que mudou e caiu para uns 10%.

> **Projeto:** [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay), em uso desde novembro.  
> **No jogo:** a punição pendente de cada piloto na classificação, e a minha na tela até eu cumprir.

## A volta boa que eu não sabia repetir

O tempo cai meio segundo e você não sabe dizer o que fez de diferente. Na volta seguinte, o meio segundo está lá de novo. Enquanto for assim, baixar tempo depende de sorte.

Eu queria olhar uma curva de cada vez: onde começar a frear, com quanta força, quanta velocidade dá para levar até o meio dela. Os gráficos de telemetria têm essas respostas, mas é preciso saber ler. Então a página de análise começa com uma frase. Nesta volta em Interlagos, ela diz que a maior perda foi na curva 7: a freada veio 7 metros antes e o carro passou 1 km/h mais devagar, 0,21 s só ali. O laranja na pista marca os trechos em que a volta azul perdeu para a branca, que é a melhor.

![Duas voltas em Interlagos: a frase com a maior perda, a pista com os trechos em laranja e os gráficos](img/analise.png)

Mais embaixo vem a tabela, uma linha por curva. A última coluna mostra quantos metros separam a freada mais cedo da mais tarde. Na curva 5 são 16 metros. Quem varia tanto assim ainda está chutando o ponto de freada, e é por ali que vale começar.

![Tabela curva a curva, com o tempo perdido, a velocidade mínima e onde cada volta começou a frear](img/curvas.png)

O overlay grava cada volta completa: posição, velocidade, pedais, volante e marcha, em uns 32 KB. Quem encontra as curvas é o próprio programa, pela queda de velocidade no meio de uma mudança de direção. Por isso, curva feita de pé embaixo não aparece na lista.

> **Projeto:** faz parte do [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay). As voltas das imagens são simuladas.  
> **No jogo:** comparar duas voltas ao fim da sessão. Os dados já estão lá.

## Para onde eu aponto a câmera?

Uma corrida disputada, vista de fora e sem nenhuma informação, parece uma fila de carros. Eu queria que os campeonatos do grupo tivessem cara de transmissão, para quem não está correndo também querer ficar até o fim.

Torre, nome do piloto na câmera e batalha pela posição resolvem para quem assiste. Quem escolhe a câmera tem outro problema: saber para onde olhar antes da hora. Para isso há um aviso quando alguém começa o último setor mais rápido do que na própria melhor volta. Na imagem, Okafor está em sétimo, 0,215 s abaixo do tempo dele, e pode pular para quarto. Sem o aviso, eu só descobriria quando a volta já tivesse acabado.

![Gráficos da transmissão: piloto na câmera, aviso de volta melhor, batalha, punições e eventos](img/transmissao.png)

Os gráficos aparecem por cima do jogo ou no OBS, com os mesmos dados do overlay.

> **Projeto:** faz parte do [AMS2 Overlay](https://github.com/GabrielForchesatto/ams2-overlay).  
> **No jogo:** esses gráficos no modo espectador, com o aviso de quem vale a pena mostrar.

## Aqui tem regra

Quem já entrou num lobby aberto conhece a primeira curva. Eu queria que no meu servidor o piloto percebesse logo que ali existe regra: bateu, soma ponto; somou demais, sai.

Liguei a primeira versão em maio. Em três meses ela anotou 21.151 incidentes, e nesse arquivo apareceu o defeito: em cerca de 1.235 batidas, os dois pilotos tinham sido punidos. O servidor avisa que dois carros se tocaram e com que força, só que a força é quase igual dos dois lados. Quem levava a batida pagava junto.

A versão nova ignora a força na hora de achar o culpado e olha os segundos anteriores. Quem vinha mais rápido por trás? Quem mudou de linha? Quem freou 80 metros antes do normal, com a pista livre? Para responder à última, o addon aprende onde cada modelo de carro costuma frear em cada pista. Quando não dá para saber, ninguém paga.

Na simulação da imagem, o carro 1 está para acertar a traseira do carro 2. O addon antigo deu dois pontos ao carro 2, que não fez nada. O novo deu ao carro 1.

![Batida simulada e a tabela com quem pagou em cada versão do addon](img/batida.png)

Bati carros de 23 jeitos diferentes nesse simulador, 40 vezes cada um. A versão antiga acertava uma em cada quatro; a nova errou duas em 920. Falta o teste que importa, uma corrida com gente de verdade.

> **Projeto:** [Addon de incidentes](https://github.com/GabrielForchesatto/ams2-incidents-addon).  
> **No jogo:** a física sabe quem bateu em quem. Se o servidor contasse isso ao addon, ninguém precisaria deduzir pela trajetória.

## Sem tirar a mão do volante

Regra precisa de alguém para aplicar, e no meu servidor esse alguém está correndo também. Abrir o menu do lobby e procurar um nome no meio de uma curva é um bom jeito de virar o próximo incidente.

Então eu falo: a frase combinada e o nome do piloto. O reconhecimento roda no PC, sem internet, e só conhece os nomes de quem está no lobby, para uma conversa qualquer não expulsar ninguém.

Um nome como "Carla Nogueira" funciona de primeira. "xX_Br4b0_Xx" não tem como pronunciar. Num dos nossos lobbies, 6 dos 15 nicks não eram reconhecidos, e foi por isso que surgiram os apelidos ("bravo" resolve o caso acima) e o treino com a própria voz.

![Lista de pilotos do lobby e o que dizer para cada um](img/voz.png)

> **Projeto:** [Expulsar por voz](https://github.com/GabrielForchesatto/ams2-voice-kick), só para servidor dedicado. A primeira expulsão valendo foi em 20 de dezembro.  
> **No jogo:** um menu do organizador que funcione pelo volante, e banimento por alguns minutos em vez de só expulsar.

## 21h16, fora da corrida

Em 14 de dezembro eu estava num lobby com 20 pilotos, todos com ping normal. Às 21h16 o jogo me tirou da sessão.

Os registros mostraram que a minha Steam tinha perdido o servidor de login naquele mesmo segundo, e que o Discord caiu junto. A Steam voltou cinco segundos depois. Eu, não: para o jogo, quem perde a Steam por um instante saiu da corrida.

Para não ter que garimpar registros a cada queda, fiz um gravador que pergunta ao modem, ao provedor e à internet, uma vez por segundo, se ainda estão respondendo. Quando a Steam ou o Discord caem, ele mostra qual dos três tinha parado de responder. A imagem usa dados de exemplo, com três quedas e três suspeitos diferentes.

![Três quedas de conexão, cada uma com o que respondeu e o suspeito](img/rede.png)

Outro gravador cuida do servidor, porque também havia noites com travadas. Com 17 pilotos, ele usou 9% de um núcleo do processador e 2,7 Mbps de envio. Estava folgado: a causa das travadas era outra, e essa eu ainda não achei.

> **Projetos:** [monitor de rede](https://github.com/GabrielForchesatto/ams2-network-monitor) e [monitor do servidor](https://github.com/GabrielForchesatto/ams2-server-monitor).  
> **No jogo:** esperar meio minuto a Steam voltar antes de tirar o piloto da corrida.

## Quatro programas para abrir antes da largada

A essa altura, a noite de corrida começava comigo abrindo o console do servidor, o programa de voz, o gravador do servidor e o da rede. Numa dessas, o da rede ficou seis dias parado sem eu perceber.

O Hub juntou tudo numa janela. Um botão liga o servidor, e o que estiver marcado liga junto. Por dentro, cada tela continua sendo um programa separado, para eu poder trocar uma delas sem derrubar a corrida de ninguém.

![Hub com o servidor ligado, a senha e o que liga junto](img/servidor.png)

> **Projeto:** [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub). Já está instalado aqui; falta passar por uma noite inteira.  
> **No jogo:** uma janela assim para o servidor dedicado, que hoje é um arquivo de texto e um console.

## O que sobra depois da bandeirada

Entre novembro de 2025 e agosto de 2026, passaram pelo servidor 451 corridas e mais de 1.300 pilotos. De tudo isso, sobrava um arquivo que só um programa consegue ler.

Quem corre gosta de ter o que mostrar: a pole que saiu na última tentativa, a volta mais rápida em Interlagos, a quinta vitória. Agora esse arquivo vira a página de cada piloto, com corridas, vitórias, pódios, poles e pontos, além dos recordes de cada pista. Dá para deixar só no PC, abrir no celular de casa ou gerar um site para o grupo.

![Página de uma piloto inventada: totais e a lista de corridas](img/piloto.png)

Para o campeonato, um bot leva os mesmos resultados ao Discord. O piloto se inscreve, vê a próxima corrida e acompanha a classificação ali, e o organizador para de somar pontos em planilha.

> **Projetos:** a tela Resultados do [AMS2 Hub](https://github.com/GabrielForchesatto/ams2-hub) e a [liga no Discord](https://github.com/GabrielForchesatto/ams2-discord-league), que ainda espera a primeira corrida.  
> **No jogo:** um perfil do piloto em cada servidor, com histórico e recordes.

## O que eu pediria primeiro

Quase sempre a informação que eu precisava já estava dentro do jogo, e o trabalho foi adivinhar, medir ou reconstruir por fora. Se desse para mudar cinco coisas, eu começaria por estas:

1. O servidor dizer **quem causou o contato**, com a velocidade e a posição dos dois.
2. **Aguentar uma queda curta da Steam** sem tirar o piloto da corrida.
3. **Punições pelo servidor**: drive-through, stop & go, tempo. Hoje um addon só consegue escrever no chat ou expulsar.
4. A **punição pendente na tela** até ser cumprida.
5. Uma **janela para o servidor dedicado**.

## Se você é da Reiza

Eu gostaria de ajudar com qualquer uma delas. Posso mostrar como cada projeto funciona por dentro, inclusive o que não deu certo, montar um protótipo para vocês experimentarem ou testar versões novas do servidor com um grupo que corre de verdade, com números na mão.

É só abrir uma [issue](https://github.com/GabrielForchesatto/ams2-ideas-for-reiza/issues), em português ou inglês. O código é MIT, e vocês podem usar o que quiserem sem pedir. Para quem cuida da memória compartilhada ou do servidor dedicado, os detalhes estão nas [notas técnicas](NOTAS-TECNICAS.md).

Projeto da comunidade, sem ligação com a Reiza Studios. Automobilista 2 e as suas marcas pertencem aos seus donos.
