Welcome to the Galeraxxx-Ia-Escape wiki!


Algoritmos de busca
- a estrela

jogo: ( fugir das garelaxxx IA )
como funciona:
	player: foge pelo mapa aleatoriamente
	bot: tenta pegar o player
 como ganha:
	não ganha.

- jogador com a velocidade 1.2
- bot velocidade inicial 1.0 

mapeamento:
- matriz 20*20


obstáculos:
- paredes
- bot

movimentação(BOT):
- ele faz a expansão nas direções laterais que não são obstáculos

bot:
- calcula a rota a cada 5s
- a cada calculo segue 5 passos

arquitetura:
- python
- numpy
- pygame

extra:
- aceleração de 0.01 no bot (exponencial)
- cores para o usuário
- implementar saídas (finish para ganhar)
- gerar labirintos aleatórios e diferentes