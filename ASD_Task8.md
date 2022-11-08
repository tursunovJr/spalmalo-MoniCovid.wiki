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

            var results = kwic.Find("KWIC");

            foreach (var result in results)
            {
                Console.WriteLine(result);
            }
        }

        public class KWIC
        {
            private readonly char[] signs;
            public string OldText { get; private set; }

            public int LeftPadding
            {
                get { return leftPadding; }
                set
                {

                    leftPadding = value;
                }
            }
            private int leftPadding = 0;

            public int RightPadding
            {
                get { return rightPadding; }
                set
                {
                    rightPadding = value;
                }
            }
            private int rightPadding = 0;

            private List<string> listofwords { get; set; }
          
            public struct WordStructure
            {
                public string Word { get; set; }
                public int Index { get; set; }
            }
            private List<WordStructure> _wordSetList { get; set; } = new List<WordStructure>();


            public struct Signs
            {
                public static readonly char[] SignsTypes = { ' ', ',', '.', '\n' };
            }


            public KWIC(string text) : this(text, Signs.SignsTypes)
            {
            }

            public KWIC(string text, char[] signs)
            {

                RightPadding = LeftPadding = 35;
                OldText = text;
                DivideWords(text);
                this.signs = signs;
            }

            private void DivideWords(string text)
            {
                listofwords = text.Split(signs).ToList();

                int idx = 0;
                foreach (var word in listofwords)
                {
                    _wordSetList.Add(new WordStructure
                    {
                        Index = idx++,
                        Word = word
                    });
                }
            }


            public List<string> Find(string target)
            {
                var searchedWords =
                    _wordSetList.Where(q => q.Word == target).ToList();

                return searchedWords.Count == 0 ?
                    null :
                    searchedWords.Select(PrintReadyLine).ToList();
            }

            private string PrintReadyLine(WordStructure wordSet)
            {
                var forwardwords = ForwardWords(wordSet, LeftPadding);
                var backwardWords = BackWords(wordSet, RightPadding);

                var line = new StringBuilder();
                line.Append(forwardwords);
                line.Append(wordSet.Word);
                line.Append(backwardWords);
                return line.ToString();
            }

            private string ForwardWords(WordStructure wordStructure, int leftPadding)
            {
                int charCount = 0;
                var forwardList = new List<string>();
                for (var idx = wordStructure.Index - 1; idx > 0; idx--)
                {
                    if (MakeNecessaryStrings(idx, leftPadding, forwardList, ref charCount)) break;
                }
                forwardList.Reverse();

                var stringBuilder = new StringBuilder();
                for (var idx = 0; idx < leftPadding - charCount; idx++)
                {
                    stringBuilder.Append(" ");
                }
                foreach (var word in forwardList)
                {
                    stringBuilder.Append(word);
                    stringBuilder.Append(" ");
                }
                return stringBuilder.ToString();
            }

            private string BackWords(WordStructure wordStructure, int rightPadding)
            {
                int charCount = 0;
                var backwardList = new List<string>();
                for (var idx = wordStructure.Index + 1; idx < listofwords.Count; idx++)
                {
                    if (MakeNecessaryStrings(idx, rightPadding, backwardList, ref charCount)) break;
                }

                var stringBuilder = new StringBuilder();
                stringBuilder.Append(" ");
                foreach (var word in backwardList)
                {
                    stringBuilder.Append(word);
                    stringBuilder.Append(" ");
                }
                for (var idx = 0; idx < rightPadding - charCount - 1; idx++)
                {
                    stringBuilder.Append(" ");
                }
                return stringBuilder.ToString();
            }

            private bool MakeNecessaryStrings(int idx, int limit, List<string> listwithwords, ref int charCount)
            {
                var word = listofwords[idx];
                var count = charCount + word.Length + 1;
                if (count > limit)
                    return true;
                charCount = count;
                listwithwords.Add(word);
                return false;
            }
        }
    }
```

##### Comparison

| Solver                 | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Sefa Şenlik            | Abstract Data Types | +                   | -                   | +                        | +           | -     |
| Aleksandra Blinova     | Shared Data         | -                   | +                   | -                        | -           | +     |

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

| Solver                 | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Aleksandra Blinova     | Abstract Data Types | +                   | -                   | +                        | +           | -     |
| Anastasiia Namestnik   | Shared Data         | -                   | +                   | -                        | -           | +     |

***

### Anastasiia Namestnik

#### KWIC

##### Solution

###### kwic.py

```python

text = "KWIC is an acronym for Key Word In Context, the most common format for concordance lines) " + \
                "and the Wikipedia slogan in English (the free encyclopedia), " + \
                "searched against a Wikipedia page, might " + \
                "yield a KWIC index as follows. " + \
                "A KWIC index usually uses a wide layout to allow the display of maximum " + \
                "'in context' information (not shown in the following example)"

def kwic(text):
    # List of words
    words = text.split()

    # List of n-grams
    ngrams = [words[i:i+5] for i in range(len(words)-4)]

    # Dictionary of n-grams, indexed by the middle word
    kwicdict = {}
    for n in ngrams:
        if n[2] not in kwicdict:
            kwicdict[n[2]] = [n]
        else:
            kwicdict[n[2]].append(n)
    return kwicdict      

def print_kwic(kwicdict):
    # Output formatting
    word_to_centralize = list(sorted(kwicdict))[-1]
    for key in sorted(kwicdict): 
        for value in kwicdict[key]:
           output = ' '.join(value[:2]).rjust(20) + ' ' + \
                    ' '.join(value[2].center(len(word_to_centralize) + 6)) + ' ' + \
                    ' '.join(value[3:])
           print(output)

res = kwic(text)
print_kwic(res)

```

##### Comparison

| Solver                 | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Sefa Şenlik            | Abstract Data Types | +                   | -                   | +                        | +           | -     |
| Anastasiia Namestnik   | Shared Data         | -                   | +                   | -                        | -           | +     |

#### Eight Queens Problem

##### Solution

##### 8Queens.py

```python

# Number of queens
N = 8

# NxN chessboard
chessboard = [[0] * N for _ in range(N)]

def check_attack(i, j):
    # Vertical and horizontal directions
    for k in range(0, N):
        if chessboard[i][k] == 1 or chessboard[k][j] == 1:
            return True
    # Diagonal direction
    for k in range(0, N):
        for l in range(0, N):
            if (k + l == i + j) or (k - l == i - j):
                if chessboard[k][l] == 1:
                    return True
    return False


def play(count):
    if count == 0:
        return True
    for i in range(0, N):
        for j in range(0, N):
            if not check_attack(i, j) and chessboard[i][j] != 1:
                chessboard[i][j] = 1
                if play(count - 1) == True:
                    return True
                chessboard[i][j] = 0

    return False


def print_chessboard():
    for i in chessboard:
        print(i)

play(N)
print_chessboard()

```

##### Result of Eight Queens Problem
```
[1, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 1, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 1]
[0, 0, 0, 0, 0, 1, 0, 0]
[0, 0, 1, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 1, 0]
[0, 1, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 1, 0, 0, 0, 0]
```

##### Comparison

| Solver                 | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ---------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Sefa Şenlik            | Implicit Invocation | +                   | -                   | +                        | -           | -     |
| Anastasiia Namestnik   | Shared Data         | -                   | -                   | +                        | +           | -     |

***

### Jasur Tursunov

#### KWIC

##### Solution

##### Comparison

#### Eight Queens Problem

##### Solution

```python
N = 8
#x == j; y == i
def check_row(row):
    for i in row:
        if i == 1:
            return False
    return True 
 
def check_column(matrix, y):
    for i in range(N):
        if matrix[i][y] == 1:
            return False
    return True

def check_diagonal(matrix, x, y):
    for j in range(N):
        if j == y:
            continue
        else:        
            index = x - abs(j-y)        
            if index >= 0:
                if matrix[j][index] == 1:
                    return False
            index = x + abs(j-y)    
            if index <= N - 1:
                if matrix[j][index] == 1:
                    return False
    return True

def print_matrix(matrix): 
    for i in range(N):
        for j in range(N):
            print(matrix[i][j], end = " ")
        print() 

def solve_with_backtracking(matrix, column):
    if column >= N:
        return True
    for i in range(N):
  
        if check_row(matrix[i]) and check_column(matrix,column) and check_diagonal(matrix, column, i):
            matrix[i][column] = 1
  
            if solve_with_backtracking(matrix, column + 1) == True:
                return True
            matrix[i][column] = 0
    return False

def main():
    matrix = [[0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0],
                [0, 0, 0, 0, 0, 0, 0, 0]]
    if solve_with_backtracking(matrix, 0) == False:
        print ("Solution does not exist")
        return False
    print_matrix(matrix)
    return True

main()
```
##### Output
```
1 0 0 0 0 0 0 0 
0 0 0 0 0 0 1 0 
0 0 0 0 1 0 0 0 
0 0 0 0 0 0 0 1 
0 1 0 0 0 0 0 0 
0 0 0 1 0 0 0 0 
0 0 0 0 0 1 0 0 
0 0 1 0 0 0 0 0 
```

##### Comparison

***

### Sefa Şenlik

#### KWIC

##### Solution

###### filtertitles.py
```python
import string
from nltk.corpus import stopwords
stop_words = set(stopwords.words('english'))
   
unique_words = list()

def filter_title_words(title_tokens):
    filtered_title = [w for w in title_tokens if not w.lower() in stop_words and 
                                                    not w[0] in string.punctuation and
                                                    not w[0].isdigit()]
    return filtered_title   

def word_registry(word):
    if unique_words.count(word) == 0:
        unique_words.append(word)
```

###### formatresult.py
```python
import scanner

class color:
   PURPLE = '\033[95m'
   CYAN = '\033[96m'
   DARKCYAN = '\033[36m'
   BLUE = '\033[94m'
   GREEN = '\033[92m'
   YELLOW = '\033[93m'
   RED = '\033[91m'
   BOLD = '\033[1m'
   UNDERLINE = '\033[4m'
   END = '\033[0m'

def make_bold(text, word):
    start = text.find(word)
    text = text[:start] + color.BOLD + word + color.END + text[start+len(word):]
    return text, start

def formatter(text, word, index):   
    bold_text, start_index = make_bold(text, word)
    return str(index) + ' '*(7 - len(str(index))) + "| " + ' '*(scanner.max_length - start_index + 1) + bold_text
```

###### scanner.py
```python
from nltk.tokenize import word_tokenize
import filtertitles

max_length = 0

def title_scanner(content):
    global max_length
    for line in content:
        title = line[0]
        
        # For further formatting
        max_length = len(title) if len(title) > max_length else max_length
        # ---
        
        title_tokens = word_tokenize(title)
        filtered_title = filtertitles.filter_title_words(title_tokens)
        for word in filtered_title:
            filtertitles.word_registry(word)
```

###### kwic.py
```python
import scanner
import filtertitles
import formatresult

class Main:    
    content = [["Office 2003 Timesaving Techniques for Dummies", 100344],
               ["Microsoft Office Excel 2003 Inside Out", 18765],
               ["Excel 2003 VBA Programmer's Reference", 3099]]

    scanner.title_scanner(content)
    unique_words = sorted(filtertitles.unique_words)
    print("UNIQUE WORDS:")
    print(unique_words)

    print()
    print("INDEX: ")
    print("Page # | Title")
    print('—'*125)
    for unique in unique_words:
        for line in content:
            if unique in line[0]:
                print(formatresult.formatter(line[0], unique, line[1]))
```

```
UNIQUE WORDS:
['Dummies', 'Excel', 'Inside', 'Microsoft', 'Office', 'Programmer', 'Reference', 'Techniques', 'Timesaving', 'VBA']

INDEX: 
Page # | Title
————————————————————————————————————————————————————————————————————————————————————————————————————————————————————
100344 | Office 2003 Timesaving Techniques for Dummies
18765  |                        Microsoft Office Excel 2003 Inside Out
3099   |                                         Excel 2003 VBA Programmer's Reference
18765  |            Microsoft Office Excel 2003 Inside Out
18765  |                                     Microsoft Office Excel 2003 Inside Out
100344 |                                        Office 2003 Timesaving Techniques for Dummies
18765  |                              Microsoft Office Excel 2003 Inside Out
3099   |                     Excel 2003 VBA Programmer's Reference
3099   |         Excel 2003 VBA Programmer's Reference
100344 |             Office 2003 Timesaving Techniques for Dummies
100344 |                        Office 2003 Timesaving Techniques for Dummies
3099   |                                Excel 2003 VBA Programmer's Reference
```

##### Comparison

| Solver       | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ------------ | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Sefa Şenlik  | Abstract Data Types | +                   | -                   | +                        | +           | -     |
| Person 2     | Method 2            | -                   | +                   | -                        | -           | +     |

#### Eight Queens Problem

##### Solution

```python
# This is a sample (not very clever) approach for the 8Q problem. 
# The program checks every possible placement, with queens on different columns,
# to find out if this particular placement have any non-attacking queens.

import time
import asyncio

start = time.perf_counter()

global chess_board

async def placer(placement_list):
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
        chess_board[i][int(placement_list[i])] = 'Q'
        
async def placement_checker(line):
    if await vertical_checker(line):
        await placer(line)
        if await diagonal_checker():
            return True
        else:
            return False
    else:
        return False

async def vertical_checker(line):
    if len(set(line)) != len(line):
        return False
    else:
        return True

async def diagonal_checker():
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


async def eight_queens(filename):
    correct_placements = list()
    placements_file = open(filename + ".txt","r")
    for line in placements_file:
        if await placement_checker(line):
            correct_placements.append(line)

    print('\n' + "INDEXES OF QUEENS")
    print("=================" + '\n')
    for placement in correct_placements:
        print(placement)
        
    end = time.perf_counter()
    
    print("======================")
    print("Time spent: ", round(end-start, 7))
    print("Discovered solutions:", len(correct_placements))
    
loop = asyncio.get_event_loop()
# all_placements.txt contains the indexes of queens on different rows
# usual_suspects.txt contains the indexes of queens on different rows and columns
loop.run_until_complete(eight_queens("all_placements"))
loop.close()    
```
```
INDEXES OF QUEENS
=================

04752613

05726314

06357142

06471352
...
63175024

64205713

71306425

71420635

72051463

73025164

=====================
Time spent: 9.3009027
Discovered solutions: 92 
Checked possibilities: 16777216
```
Link to [usual_suspects.txt](https://github.com/tursunovJr/spalmalo-MoniCovid/blob/ASD_Task8/usual_suspects.txt)
Link to [all_placements.txt (7z)](https://github.com/tursunovJr/spalmalo-MoniCovid/blob/ASD_Task8/all_placements.7z)

##### Comparison

| Solver       | Method       | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| ------------ | ------------ | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| Sefa Şenlik  | Event-driven | +                   | -                   | +                        | +           | -     |
| Person 2     | Method 2     | -                   | +                   | -                        | -           | +     |