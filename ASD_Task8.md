# Advanced Software Design 2022

## Task 8 - due 8/11/2022

### Aleksandra Blinova

#### KWIC

##### Solution

##### Comparison

#### Eight Queens Problem

##### Solution

### _Queen.cs_


    public class Queen
    {
        public int Row { get; set; }
        public int Column { get; set; }
   

        public bool IfCollision(Queen nextQueen)
        {
            return (
                Row == nextQueen.Row ||
                Column == nextQueen.Column ||
                Math.Abs(Row - nextQueen.Row) == Math.Abs(Column - nextQueen.Column)//находятся на 1 диагонали
                );
        }

       
    }

### _Checkerboard.cs_


    public class Checkerboard
    {
        public List<Queen> Queens;
        public List<int[,]> Results = new List<int[,]>();
        public int BoardSize { get; set; }

   
        public int[][,] SetQueens()
        {
            SetNextQueen(new List<Queen>(BoardSize), 0);
            return Results.ToArray();
        }

        public bool SetNextQueen(List<Queen> queens, int row)
        {
            bool ifQueenSet = false;

            for (int _row = row; _row < BoardSize; _row++)
            {
                for (int _column = 0; _column < BoardSize; _column++)
                {
                    Queen q = new Queen {Row= _row,Column= _column };
                 
                    if (queens.Count == 0)//Ставим фигурку в первую свободную клетку по тек строке
                    {
                        queens.Add(q);
                        ifQueenSet = SetNextQueen(queens, row + 1);
                    }
                    else
                    {
                        bool hasCollision = false;
                        foreach (Queen queen in queens)
                        {
                            if (queen.IfCollision(q))
                            {
                                hasCollision = true;
                                break;
                            }
                        }
                        if (!hasCollision)// Если фигурка атакует другую, тогда переставляем ее на следующую свободную клетку
                        {
                            queens.Add(q);
                            ifQueenSet = SetNextQueen(queens, row + 1);
                        }
                    }
                }
                if (!ifQueenSet)//Если после обхода столбца, подходящей позиции размещения нет,
                                      //тогда возвращаемся к предыдущей установленной фигурке и переставляем ее
                {
                   
                 
                    if (queens.Count > 0)   // Если число установленных королев больше 0, возвращаемся
                    {
                        queens.RemoveAt(queens.Count - 1);
                        return false;
                    }
                    return true;
                }
            }

            if (queens.Count == BoardSize)//Если количество фигурок равно размерности доски тогда данная доска является решением
            {
                Results.Add(MarkQueen(queens));
                // Получив решение, возвращаемся назад, чтобы найти следующее решение
                // После обхода столбца, если подходящей позиции размещения нет, возвращаемся назад
                queens.RemoveAt(queens.Count - 1);
                return false;
            }
            return true;
        }

        public int[,] MarkQueen(IEnumerable<Queen> queens)
        {
            int[,] result = new int[BoardSize, BoardSize];
          
            for (int i = 0; i < BoardSize; i++)
            {
                for (int j = 0; j < BoardSize; j++)
                {
                    result[i, j] = 0;
                }
            }
           
            foreach (Queen queen in queens)
            {
                result[queen.Column, queen.Row] = 1;
            }

            return result;
        }

        public static void PrintResult(int[,] resultBoard)
        {
            
            for (int i = 0; i < resultBoard.GetLongLength(0); i++)
            {
                for (int j = 0; j < resultBoard.GetLongLength(1); j++)
                {
                    Console.Write(resultBoard[i, j] == 0 ? "[.]" : "[Q]");
                }
                Console.WriteLine();
            }

            
            Console.WriteLine();
        }
    }


### _Program.cs_
 
   
    class Program
    {
        static void Main(string[] args)
        {
            Checkerboard checkerboard = new Checkerboard { BoardSize = 8 };
            int[][,] results = checkerboard.SetQueens();
            foreach (int[,] result in results)
            {
                Checkerboard.PrintResult(result);
            }
            Console.ReadKey(true);
        }
    }

### _**2 examples how my result looks like:**_
```
[.][.][Q][.][.][.][.][.]
[.][.][.][.][Q][.][.][.]
[.][Q][.][.][.][.][.][.]
[.][.][.][.][.][.][.][Q]
[.][.][.][.][.][Q][.][.]
[.][.][.][Q][.][.][.][.]
[.][.][.][.][.][.][Q][.]
[Q][.][.][.][.][.][.][.]
```
```
[.][.][Q][.][.][.][.][.]
[.][.][.][.][.][Q][.][.]
[.][.][.][Q][.][.][.][.]
[.][Q][.][.][.][.][.][.]
[.][.][.][.][.][.][.][Q]
[.][.][.][.][Q][.][.][.]
[.][.][.][.][.][.][Q][.]
[Q][.][.][.][.][.][.][.]
```

##### Comparison

***

### Anastasiia Namestnik

#### KWIC

##### Solution

##### Comparison

#### Eight Queens Problem

##### Solution

##### Comparison

***

### Jasur Tursunov

#### KWIC

##### Solution

##### Comparison

#### Eight Queens Problem

##### Solution

##### Comparison

***

### Sefa Şenlik

#### KWIC

##### Solution

##### Comparison

#### Eight Queens Problem

##### Solution

```python
# This is a sample (not very clever) approach for the 8Q problem. 
# The logic is very similar to bogo sort algorithm:
# The program randomly puts one queen on each row, then checks if they are non-attacking queens.

import random

def random_placement():
    global chess_board
    chess_board = [['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*'],
                   ['*', '*', '*', '*', '*', '*', '*', '*']]
    for i in range(8):
        chess_board[i][random.randint(0,7)] = 'Q'
        
def placement_checker():
    if vertical_checker():
        if diagonal_checker():
            return True
        else:
            return False
    else:
        return False

def vertical_checker():
    global chess_board
    for i in range(8):
        index2check = chess_board[i].index('Q')
        for j in range(8):
            if i != j and chess_board[j][index2check] == 'Q':
                return False
    return True

def diagonal_checker():
    global chess_board
    for i in range(8):
        index2check = chess_board[i].index('Q')
        for j in range(8):
            if (j-i) == 0:
                continue
            else:          
                #left
                if (index2check-abs(j-i)) >= 0:
                    if chess_board[j][index2check-abs(j-i)] == 'Q':
                        return False
                #right
                if (index2check+abs(j-i)) <= 7:
                    if chess_board[j][index2check+abs(j-i)] == 'Q':
                        return False
    return True
    
random_placement()    
while not placement_checker():
    random_placement()

print("Chess board:")
for i in range(8):
    print(chess_board[i])

indexes_of_queens = list()
for i in range(8):
    indexes_of_queens.append(chess_board[i].index('Q'))
print("Indexes of queens:")
print(indexes_of_queens)
```
```
Chess board:
['*', '*', '*', 'Q', '*', '*', '*', '*']
['*', 'Q', '*', '*', '*', '*', '*', '*']
['*', '*', '*', '*', '*', '*', '*', 'Q']
['*', '*', '*', '*', 'Q', '*', '*', '*']
['*', '*', '*', '*', '*', '*', 'Q', '*']
['Q', '*', '*', '*', '*', '*', '*', '*']
['*', '*', 'Q', '*', '*', '*', '*', '*']
['*', '*', '*', '*', '*', 'Q', '*', '*']
Indexes of queens:
[3, 1, 7, 4, 6, 0, 2, 5]
```


##### Comparison