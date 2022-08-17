Welcome to the Galeraxxx-Ia-Escape wiki!


Algoritmos de busca
- profundidade
- a estrela

jogo: ( fugir das garelaxx IA )
como funciona:
	player: foge pelo mapa aleatoriamente
	bot: tenta pegar o player
 como ganha:
	não ganha.

- jogador com a velocidade 1.2
- bot velocidade inicial 1.0 

mapeamento:
- matriz 20*20


obstaculos:
- paredes
- bot

movimentação(BOT):
- ele faz a expanção nas direções laterais que nao são obstaculos

bot:
- calcula a rota a cada 5s
- a cada calculo segue 5 passos

arquitetura:
- python
- matplot.lib
- pygame.lib
- backtrack

extra ( que nao vamos fazer ):
- aceleração de 0.01 no bot (exponencial)
- cores para o usuário
- implementar saídas (finish para ganhar)
- gerar labirintos aleatorios e diferentes