# Advanced Software Design 2022

## Task 8 - due 8/11/2022

### Aleksandra Blinova

#### KWIC

##### Solution

```c# 
class Program
    {
        static void Main(string[] args)
        {
            string text = "KWIC is an acronym for Key Word In Context, the most common format for concordance lines) " +
                "and the Wikipedia slogan in English (the free encyclopedia), searched against a Wikipedia page, might " +
                "yield a KWIC index as follows. A KWIC index usually uses a wide layout to allow the display of maximum " +
                "'in context' information (not shown in the following example";

            var kwic = new KWIC(text);

            var results = kwic.Concordance("KWIC");

            foreach (var result in results)
            {
                Console.WriteLine(result);
            }
        }

        public class KWIC
        {
            private readonly char[] signs;
            public string OrginString { get; private set; }

            public int ForwardMargin
            {
                get { return _forwardMargin; }
                set
                {

                    _forwardMargin = value;
                }
            }
            private int _forwardMargin = 0;

            public int BackwardMargin
            {
                get { return _backwardMargin; }
                set
                {
                    _backwardMargin = value;
                }
            }
            private int _backwardMargin = 0;

            private List<string> _wordList { get; set; }
          
            public struct WordSet
            {
                public string Word { get; set; }
                public int Index { get; set; }
            }
            private List<WordSet> _wordSetList { get; set; } = new List<WordSet>();


            public struct Signs
            {
                public static readonly char[] SignsTypes = { ' ', ',', '.', '\n' };
            }


            public KWIC(string text) : this(text, Signs.SignsTypes)
            {
            }

            public KWIC(string text, char[] signs)
            {

                BackwardMargin = ForwardMargin = 35;
                OrginString = text;
                SplitWords(text);
                this.signs = signs;
            }

            private void SplitWords(string text)
            {
                _wordList = text.Split(signs).ToList();

                int idx = 0;
                foreach (var word in _wordList)
                {
                    _wordSetList.Add(new WordSet
                    {
                        Index = idx++,
                        Word = word
                    });
                }
            }


            public List<string> Concordance(string target)
            {
                var searchedWords =
                    _wordSetList.Where(q => q.Word == target).ToList();

                return searchedWords.Count == 0 ?
                    null :
                    searchedWords.Select(PrintLine).ToList();
            }

            private string PrintLine(WordSet wordSet)
            {
                var forwardwords = BuildForwardWords(wordSet, ForwardMargin);
                var backwardWords = BuildBackwardWords(wordSet, BackwardMargin);

                var line = new StringBuilder();
                line.Append(forwardwords);
                line.Append(wordSet.Word);
                line.Append(backwardWords);
                return line.ToString();
            }

            private string BuildForwardWords(WordSet wordSet, int forwardMargin)
            {
                int charCount = 0;
                var forwardList = new List<string>();
                for (var idx = wordSet.Index - 1; idx > 0; idx--)
                {
                    if (GetWords(idx, forwardMargin, forwardList, ref charCount)) break;
                }
                forwardList.Reverse();

                var forwardStrBuilder = new StringBuilder();
                for (var idx = 0; idx < forwardMargin - charCount; idx++)
                {
                    forwardStrBuilder.Append(" ");
                }
                foreach (var word in forwardList)
                {
                    forwardStrBuilder.Append(word);
                    forwardStrBuilder.Append(" ");
                }
                return forwardStrBuilder.ToString();
            }

            private string BuildBackwardWords(WordSet wordSet, int backwardMargin)
            {
                int charCount = 0;
                var backwardList = new List<string>();
                for (var idx = wordSet.Index + 1; idx < _wordList.Count; idx++)
                {
                    if (GetWords(idx, backwardMargin, backwardList, ref charCount)) break;
                }

                var forwardStrBuilder = new StringBuilder();
                forwardStrBuilder.Append(" ");
                foreach (var word in backwardList)
                {
                    forwardStrBuilder.Append(word);
                    forwardStrBuilder.Append(" ");
                }
                for (var idx = 0; idx < backwardMargin - charCount - 1; idx++)
                {
                    forwardStrBuilder.Append(" ");
                }
                return forwardStrBuilder.ToString();
            }

            private bool GetWords(int idx, int charLimit, List<string> wordList, ref int charCount)
            {
                var word = _wordList[idx];
                var count = charCount + word.Length + 1;
                if (count > charLimit)
                    return true;
                charCount = count;
                wordList.Add(word);
                return false;
            }
        }
    }
```

##### Comparison

#### Eight Queens Problem

##### Solution

###### _Queen.cs_

```c# 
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
``` 

###### _Checkerboard.cs_

```c# 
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
``` 

###### _Program.cs_
 
```c#   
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
```
_**One of the examples of my result:**_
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

| Solver       | Method   | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ------------ | -------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Person 1     | Method 1 | +                   | -                   | +                        | +           | -     |
| Person 2     | Method 2 | -                   | +                   | -                        | -           | +     |

#### Eight Queens Problem

##### Solution

```python
# This is a sample (not very clever) approach for the 8Q problem. 
# The program checks every possible placement to find out if this particular placement have any non-attacking queens.

import time 

start = time.perf_counter()

global chess_board

def placer(placement_list):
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
        chess_board[i][placement_list[i]] = 'Q'
        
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
    
correct_placements = list()
for r0 in range(8):
    for r1 in range(8):
        if r0 != r1:
            for r2 in range(8):
                if r1 != r2:
                    for r3 in range(8):
                        if r2 != r3:
                            for r4 in range(8):
                                if r3 != r4:
                                    for r5 in range(8):
                                        if r4 != r5:
                                            for r6 in range(8):
                                                if r5 != r6:
                                                    for r7 in range(8):
                                                        if r6 != r7:
                                                            placer([r0, r1, r2, r3, r4, r5, r6, r7])
                                                            if placement_checker():
                                                                correct_placements.append([r0, r1, r2, r3, r4, r5, r6, r7])

print("Indexes of queens:")
for placement in correct_placements:
    print(placement)
    
end = time.perf_counter()
print("Time spent: ", end-start)
```
```
Indexes of queens:
[0, 4, 7, 5, 2, 6, 1, 3]
[0, 5, 7, 2, 6, 3, 1, 4]
[0, 6, 3, 5, 7, 1, 4, 2]
[0, 6, 4, 7, 1, 3, 5, 2]
[1, 3, 5, 7, 2, 0, 6, 4]
[1, 4, 6, 0, 2, 7, 5, 3]
[1, 4, 6, 3, 0, 7, 5, 2]
[1, 5, 0, 6, 3, 7, 2, 4]
[1, 5, 7, 2, 0, 3, 6, 4]
...
[7, 1, 4, 2, 0, 6, 3, 5]
[7, 2, 0, 5, 1, 4, 6, 3]
[7, 3, 0, 2, 5, 1, 6, 4]
Time spent:  14.671864999999798
```

##### Comparison

| Solver       | Method   | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ------------ | -------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Person 1     | Method 1 | +                   | -                   | +                        | +           | -     |
| Person 2     | Method 2 | -                   | +                   | -                        | -           | +     |