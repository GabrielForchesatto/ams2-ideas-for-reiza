# Notas técnicas

[Voltar à página principal](README.pt-BR.md)

## Memória compartilhada

Dados que não são acessíveis por API ou memória compartilhada:

- previsão do tempo (no servidor dedicado, a API informa);
- diferença para cada carro, já calculada;
- bordas da pista, ou a posição lateral do carro em relação a elas;
- dados dos pneus dos outros carros, pelo menos o composto;
- punições em segundos e avisos de limite de pista (no servidor dedicado, a API informa as saídas de pista);
- campos que sejam sempre do jogador. Ao assistir a outro carro, os campos "do jogador" seguem a câmera.

Com o jogo na frente, os atalhos do Windows (`RegisterHotKey`, Print Screen) param de funcionar, e os overlays precisam consultar o teclado diretamente.

Durante um replay, a memória compartilhada continua publicando todos os carros. Um [gravador](https://github.com/GabrielForchesatto/ams2-overlay/tree/main/tools/gravador-replay) salva esses dados enquanto o replay passa. Exportar o replay num formato aberto dispensaria essa etapa.

## Servidor dedicado

- **`Impact`** não diz quem bateu em quem.
- **Punições e banimento com tempo** não existem na API Lua.
- **`SavePersistentData`** para o servidor enquanto grava: com 4,8 MB, uns 230 ms por vez. Poderia gravar em segundo plano.
- **Lua restrito**: faltam `os.remove`, `os.rename`, criar pastas e `coroutine`. Uma lista do que é permitido seria útil.
- **`server.cfg`**: uma opção no lugar errado é ignorada em silêncio. Exemplo: `ballastFile`, `powerScalarFile` e `dragScalarFile` dentro de `sessionAttributes` não têm efeito.
- **API HTTP**: no servidor testado, responde 401 a pedidos do próprio PC. Causa não confirmada.
- **CGNAT**: quem não recebe do provedor um endereço IPv4 público não consegue hospedar, e o servidor não funciona com IPv6. Um relay como o da Steam resolveria.
- **Arquivos alterados**: o organizador não tem como distinguir um piloto muito rápido de um carro alterado. Conferir os arquivos do carro ao entrar ajudaria.
