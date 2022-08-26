# A ideia principal do jogo

## Algoritmos de busca
- A*

## Jogo: ( fugir das garelaxxx IA )

### como funciona:
	player: foge pelo mapa aleatoriamente
	bot: tenta pegar o player
### como ganha:
	não ganha... a meta é durar mais tempo vivo.

## Configurações:
- jogador com a velocidade 1.2
- bot velocidade inicial 1.0 

## Mapeamento:
- matriz 20*20


## Obstáculos:
- paredes (para Player e Bot)
- bot (para Player)

## Movimentação(BOT):
- ele faz a expansão nas direções laterais que não são obstáculos

## Bot:
- calcula a rota a cada 5s
- a cada calculo segue 5 passos

## Arquitetura:
- python
- numpy
- pygame

## Extra:
- aceleração de 0.01 no bot (exponencial)
- cores para o usuário
- implementar saídas (finish para ganhar)
- gerar labirintos aleatórios e diferentes