# Notas técnicas

[Voltar à página principal](README.pt-BR.md)

## Memória compartilhada: o que precisei e não encontrei

- previsão do tempo;
- diferença para cada carro, já calculada;
- bordas da pista, ou a posição lateral do carro em relação a elas;
- dados dos pneus dos outros carros, pelo menos o composto;
- punições em segundos e avisos de limite de pista;
- campos que sejam sempre do jogador. Ao assistir a outro carro, os campos "do jogador" seguem a câmera.

E também: com o jogo na frente, os atalhos do Windows (`RegisterHotKey`, Print Screen) param de funcionar, e os overlays precisam consultar o teclado o tempo todo. Já a memória compartilhada continua publicando todos os carros enquanto um replay passa, então um [gravador](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) pequeno consegue salvar a corrida inteira; exportar o replay num formato aberto evitaria esperar ele passar.

## Servidor dedicado: o que atrapalhou

- **`Impact`** não diz quem bateu em quem.
- **Punições e banimento com tempo** não existem na API Lua.
- **`SavePersistentData`** para o servidor enquanto grava: com 4,8 MB, uns 230 ms por vez. Poderia gravar em segundo plano.
- **Lua restrito**: faltam `os.remove`, `os.rename`, criar pastas e `coroutine`. Descobri por tentativa; uma página com o que é permitido ajudaria.
- **`server.cfg`**: uma opção no lugar errado é ignorada em silêncio. Os meus arquivos de equilíbrio (`ballastFile`, `powerScalarFile`, `dragScalarFile`) não faziam nada porque estavam dentro de `sessionAttributes`.
- **API HTTP**: no meu caso ela responde 401 a pedidos do próprio PC. Ainda não confirmei a causa.
- **CGNAT**: quem não recebe do provedor um endereço IPv4 público não consegue hospedar, e o servidor não funciona com IPv6. Um relay como o da Steam resolveria.
- **Arquivos alterados**: o organizador não tem como distinguir um piloto muito rápido de um carro alterado. Conferir os arquivos do carro ao entrar ajudaria.
