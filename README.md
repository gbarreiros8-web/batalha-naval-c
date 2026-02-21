# batalha-naval-c
Jogo de Batalha Naval

git clone https://github.com/seu-usuario/batalha-naval-c.git
cd batalha-naval-c

mkdir src
# cole main.c em src/
# adicione .gitignore e README.md
git add .
git commit -m "Versão inicial do Jogo de Batalha Naval"
git push origin main

batalha-naval-c/
├── README.md
├── src/
│   └── main.c
└── .gitignore

#include <stdio.h>
#include <stdlib.h>

#define SIZE 10

typedef struct {
    char board[SIZE][SIZE];
} PlayerBoard;

void initBoard(PlayerBoard *pb) {
    for(int i=0;i<SIZE;i++)
        for(int j=0;j<SIZE;j++)
            pb->board[i][j] = '~'; // água
}

void printBoard(PlayerBoard *pb, int hideShips) {
    printf("  ");
    for(int i=0;i<SIZE;i++) printf("%d ", i);
    printf("\n");
    for(int i=0;i<SIZE;i++){
        printf("%d ", i);
        for(int j=0;j<SIZE;j++){
            char c = pb->board[i][j];
            if(hideShips && c == 'S') c = '~';
            printf("%c ", c);
        }
        printf("\n");
    }
}

void placeShip(PlayerBoard *pb, int x, int y, int size, char dir) {
    for(int i=0;i<size;i++){
        if(dir == 'H')
            pb->board[x][y+i] = 'S';
        else
            pb->board[x+i][y] = 'S';
    }
}

int attack(PlayerBoard *pb, int x, int y) {
    if(pb->board[x][y] == 'S') {
        pb->board[x][y] = 'X';
        return 1; // acerto
    } else if(pb->board[x][y] == '~') {
        pb->board[x][y] = 'O';
        return 0; // erro
    }
    return -1; // já atacado
}

int shipsRemaining(PlayerBoard *pb) {
    int count=0;
    for(int i=0;i<SIZE;i++)
        for(int j=0;j<SIZE;j++)
            if(pb->board[i][j] == 'S') count++;
    return count;
}

int main() {
    PlayerBoard p1, p2;
    initBoard(&p1);
    initBoard(&p2);

    // Exemplo de posicionamento manual simples
    placeShip(&p1, 0,0,5,'H'); // Porta-aviões
    placeShip(&p1, 2,2,4,'V'); // Navio-tanque

    placeShip(&p2, 1,1,5,'H'); 
    placeShip(&p2, 3,3,4,'V');

    int turn = 1;
    int x,y;
    while(shipsRemaining(&p1) > 0 && shipsRemaining(&p2) > 0) {
        PlayerBoard *attackerBoard = (turn==1)? &p1 : &p2;
        PlayerBoard *defenderBoard = (turn==1)? &p2 : &p1;

        printf("Jogador %d, sua vez de atacar!\n", turn);
        printBoard(defenderBoard, 1);
        printf("Digite coordenadas (linha coluna): ");
        scanf("%d %d", &x, &y);

        int result = attack(defenderBoard, x, y);
        if(result == 1) printf("Acertou!\n");
        else if(result == 0) printf("Água!\n");
        else printf("Já atacado, tente outro lugar.\n");

        if(shipsRemaining(defenderBoard) == 0) {
            printf("Jogador %d venceu!\n", turn);
            break;
        }

        turn = (turn==1)? 2 : 1;
    }

    return 0;
}

*.o
*.exe
