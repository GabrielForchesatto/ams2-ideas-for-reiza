# Sugestões de melhorias

[Voltar à página principal](README.pt-BR.md)

## Memória compartilhada

Dados que não são acessíveis por API ou memória compartilhada:

- previsão do tempo (no servidor dedicado, a API informa);
- diferença para cada carro, já calculada;
- bordas da pista, ou a posição lateral do carro em relação a elas;
- dados dos pneus dos outros carros, pelo menos o composto;
- punições em segundos e avisos de limite de pista (no servidor dedicado, a API informa as saídas de pista).

Com o jogo na frente, os atalhos do Windows (`RegisterHotKey`, Print Screen) param de funcionar, e os overlays precisam consultar o teclado diretamente.

## Servidor dedicado

- **Falta um anti-cheat**: o servidor dedicado só confere se a conta tem banimento VAC (opção `secure`). Não há opção para verificar os arquivos do carro, e a física de cada carro roda no PC do piloto. O organizador não tem como distinguir um piloto muito rápido de um carro alterado. Conferir os arquivos do carro ao entrar já ajudaria.
- **`Impact`** não diz quem bateu em quem.
- **Punições e banimento com tempo** não existem na API Lua.
- **`SavePersistentData`** para o servidor enquanto grava: com 4,8 MB, uns 230 ms por vez. Poderia gravar em segundo plano.
- **Lua restrito**: faltam `os.remove`, `os.rename`, criar pastas e `coroutine`. Uma lista do que é permitido seria útil.
- **`server.cfg`**: uma opção no lugar errado é ignorada em silêncio. Exemplo: `ballastFile`, `powerScalarFile` e `dragScalarFile` dentro de `sessionAttributes` não têm efeito.
- **CGNAT**: quem não recebe do provedor um endereço IPv4 público não consegue hospedar, e o servidor não funciona com IPv6. Um relay como o da Steam resolveria.

## Sugestões para o multiplayer

Melhorariam a qualidade de vida de quem joga online, mas dependem do próprio jogo: não há dados nem comandos disponíveis para implementá-las por fora.

- **Banimento e lastro nos lobbies criados pelo jogo**, com as mesmas funções do servidor dedicado.
- **Punições pelo diretor de prova**: tempo, bandeira, stop & go e drive-through.
- **Duração livre das sessões**, sem a limitação a múltiplos de 5.
- **Campeonatos dentro do jogo**: programar, por exemplo, 3 corridas em série, com tabela de pontuação nativa.
