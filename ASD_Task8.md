# Advanced Software Design 2022

## Task 8 - due 8/11/2022

### Aleksandra Blinova

#### KWIC

##### Solution

##### Comparison

#### Eight Queens Problem

##### Solution

### _Queen.cs_

`namespace _8Queens`
`{`
    `public class Queen`
    `{`
        `public int Row { get; set; }`
        `public int Column { get; set; }`
        `public bool IfCollision(Queen nextQueen)`
        `{`
            `return (`
                `Row == nextQueen.Row ||`
                `Column == nextQueen.Column ||`
                `Math.Abs(Row - nextQueen.Row) == Math.Abs(Column - nextQueen.Column)//находятся на 1 диагонали`
                `);`
        `}`
    `}`
`}`

### _Program.cs_
 
namespace _8Queens
{
   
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
}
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