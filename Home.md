# Jogo Resta 01

## Descrição dos Elementos do Jogo

O jogo é composto pelo tabuleiro, as peças e um jogador. As peças são dispostas sobre orifícios no tabuleiro e o jogador atua movendo as peças pelo orifícios do tabuleiro conforme as regras do jogo.

São 32 peças dispostas num tabuleiro formado por uma matriz de orifícios, de ordem 7, desconsiderados os ofícios que comporiam as matrizes de ordem 2 dispostas nos extremos superior esquerdo e direito, interior esquerdo e direito, de forma que restam apenas 33 orifícios.

## Regras e condições para vitória

No início do jogo há 32 peças no tabuleiro, dispostas de forma que o orifício central esteja vazio. O movimento consiste em pegar uma peça e fazê-la "saltar" sobre outra peça, sempre na horizontal ou na vertical, terminado em um espaço vazio. A peça que foi "saltada" é retirada do tabuleiro. O Jogo termina quando não é mais possível fazer nenhum outro movimento. Nesta ocasião o jogador vence se restar apenas uma peça no tabuleiro.

Referências: [link](https://pt.wikipedia.org/wiki/Resta_um)

## Linguagem de Estados

Restam 31
   0 1 2 3 4 5 6
 
0      1 1 1     
1      1 1 1     
2  1 1 1 1 1 1 1 
3  1 1 1 1 1 1 1 
4  1 1 1 0 1 1 1 
5      1 0 1     
6      1 1 1   

         |
         v

Restam 30
   0 1 2 3 4 5 6
 
0      1 1 1     
1      1 1 1     
2  1 1 1 1 1 1 1 
3  1 1 1 1 1 1 1 
4  1 0 0 1 1 1 1 
5      1 0 1     
6      1 1 1     

         |
         v

Restam 29
   0 1 2 3 4 5 6
 
0      1 1 1     
1      1 1 1     
2  1 0 1 1 1 1 1 
3  1 0 1 1 1 1 1 
4  1 1 0 1 1 1 1 
5      1 0 1     
6      1 1 1   


