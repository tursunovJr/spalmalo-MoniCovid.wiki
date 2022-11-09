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

| Solution | Solver               | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Sefa Şenlik          | Abstract Data Types | -                   | +                   | -                        | -           | +     |
| B        | Aleksandra Blinova   | Shared Data         | +                   | -                   | +                        | +           | -     |

###### Reasoning

<ins>Change in algorithm:</ins> Even though algorithm modifications are rather difficult in both shared data and ADD approaches, Solution B can handle changes better as it offers a simpler formula. In the case of Solution A, even if we want to form the solution title by title, it will require an overhaul of multiple classes.

<ins>Change in data representation:</ins> In Solution A, data representations can be changed inside individual Python modules and classes without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution B (C#).

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution B performs better as Solution A requires function calls from different classes. Likewise, class instances may consume more memory than a main program with subroutines.

<ins>Reuse:</ins> As Solution A comprises of separate classes with loose coupling, reusing them for some other purpose would be easier. 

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

| Solution | Solver             | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | ------------------ | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Sefa Şenlik        | Event-driven        | +                   | -                   | +                        | +           | -     |
| B        | Aleksandra Blinova | Abstract Data Types | -                   | +                   | -                        | +           | +     |

###### Reasoning

<ins>Change in algorithm:</ins> For introducing new functionality, the implicit invocation (event-driven) solution works considerably well. However, it has some of the same drawbacks as the shared data method, featuring inadequate support for reuse and modification in data representation.

<ins>Change in data representation:</ins> In Solution B, data representations can be changed inside individual C# modules and classes without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution A since there is no information hiding (several functions use the same global *chess_board* object) and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution A performs better as Solution B requires function calls from different classes. Likewise, class instances may consume more memory than a main program with asynchronous methods. However, it is also worth mentioning that C# code is likely to be faster than Python implementations.

<ins>Reuse:</ins> ADD solutions usually comprise of separate classes with loose coupling; thus, reusing them for some other purpose is easier. In addition, _software development for reuse_ is also more practical with the object-oriented methodology because the piece of software in question can easily be written to function with other parts of the code through its interface. In fact, implicit invocation (event-driven) methodology can favor reuse as well, but the functions of solution A use shared data so that they can be said to be interlaced and tightly coupled.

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

| Solution | Solver               | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Sefa Şenlik          | Abstract Data Types | -                   | +                   | -                        | -           | +     |
| B        | Anastasiia Namestnik | Shared Data         | +                   | -                   | +                        | +           | -     |

###### Reasoning

<ins>Change in algorithm:</ins> Even though algorithm modifications are rather difficult in both shared data and ADD approaches, Solution B can handle changes better as it offers a simpler formula. In the case of Solution A, even if we want to form the solution title by title, it will require an overhaul of multiple classes.

<ins>Change in data representation:</ins> In Solution A, data representations can be changed inside individual Python modules and classes without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution B since there is no information hiding and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution B performs better as Solution A requires function calls from different classes. Likewise, class instances may consume more memory than a main program with subroutines.
> Average task completion time (10 runs, 19 titles): 
> Solution A = 0.0108 sec | Solution B = 0.0027 sec

<ins>Reuse:</ins> As Solution A comprises of separate classes with loose coupling, reusing them for some other purpose would be easier. Considering an instance of a passive reuse case, any other Python program can use the *make_bold* method of the *Formatter* class to output bold texts in Jupyter.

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

| Solution | Solver               | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Aleksandra Blinova   | Abstract Data Types | -                   | +                   | -                        | -           | +     |
| B        | Anastasiia Namestnik | Shared Data         | +                   | -                   | +                        | +           | -     |

###### Reasoning

<ins>Change in algorithm:</ins> Even though algorithm modifications are rather difficult in both shared data and ADD approaches, Solution B can handle changes better as it offers a simpler formula. In the case of Solution A, even if we want to form the solution title by title, it will require an overhaul of multiple classes.

<ins>Change in data representation:</ins> In Solution A, data representations can be changed inside classes (C#) without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution B since there is no information hiding and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution B performs better as Solution A requires function calls from different classes. Likewise, class instances may consume more memory than a main program with subroutines.

<ins>Reuse:</ins> As Solution A comprises of separate classes with loose coupling, reusing them for some other purpose would be easier. 

### Jasur Tursunov

#### KWIC

##### Solution

```python
def cut_to_sentence(text, keyword, keywordindex):
    # Strings after wich a point does not end a sentence
    safe = ["Ms", "Mr", "Fr", "Hr", "Dipl", "B", "M", "Sc", "Dr", "Prof",
            "Mo", "Mon", "Di", "Tu", "Tue", "Tues", "Mi", "Wed", "Do", "Th",
            "Thu", "Thur", "Thurs", "Fr", "Fri", "Sa", "Sat", "So", "Sun",
            "0", "1", "2", "3", "4", "5", "6", "7", "8", "9",
            "str"]

    # Find beginning
    rfind_results = []
    end_ = keywordindex
    # Special Case "."
    while True:
        rfind_ = text.rfind(". ", 0, end_)
        if not rfind_ == -1:
            no_safe = False
            for i, s in enumerate(safe):
                if text[0:rfind_][::-1].find(s[::-1]) == 0:
                    end_ = rfind_ - len(s)
                    break
                if i == len(safe)-1:
                    no_safe = True
            if no_safe is True:
                break
        else:
            break
    rfind_results.append(rfind_)

    rfind_results.append(max([text.rfind(sentence_ending, 0, keywordindex)
                              for sentence_ending in ["! ", "? "]]))

    rfind_result = max(rfind_results)
    if rfind_result == -1:
        start = 0
    else:
        start = rfind_result + 2

    # Find ending
    find_results = []
    start_ = keywordindex+len(keyword)
    # Special Case "."
    while True:
        find_ = text.find(". ", start_)
        if not find_ == -1:
            no_safe = False
            for i, s in enumerate(safe):
                if text[0:find_][::-1].find(s[::-1]) == 0:
                    start_ = find_ + len(s)
                    break
                if i == len(safe)-1:
                    no_safe = True
            if no_safe is True:
                break
        else:
            break
    find_results.append(find_)

    find_results.extend([text.find(sentence_ending, keywordindex+len(keyword))
                         for sentence_ending in ["! ", "? "]])
    find_results_bigger_neg_1 = [i for i in find_results if i >= 0]
    if not find_results_bigger_neg_1:
        end = len(text)
    else:
        end = min(find_results_bigger_neg_1) + 1

    return list(range(start, end)), text[start:end]

def find_nth_occurrence(text, searchstr, nth=1, startindex=0):
    start = text.find(searchstr, startindex)

    if start == -1:
        return len(text)-1

    for i in range(nth-1):
        find_index = text.find(searchstr, start+len(searchstr))
        if find_index == -1:
            return len(text)-1
        else:
            start = find_index

    return start

def rfind_nth_occurrence(text, searchstr, nth=1, endindex=None):
    if endindex is None:
        endindex = len(text)

    end = text.rfind(searchstr, 0, endindex)

    if end == -1:
        return 0

    for i in range(nth-1):
        rfind_index = text.rfind(searchstr, 0, end)
        if rfind_index == -1:
            return 0
        else:
            end = rfind_index

    return end

def keywords_in_context(text, keywords, max_words=5, sep="...", cut_sentences=True):
    indices_lst = []
    for k in keywords:
        start = text.find(k)
        while not start == -1:
            indices_lst.append((k, start))
            start = text.find(k, start+len(k))

    result_indices = set()
    for index_tpl in indices_lst:
        keyword, index = index_tpl
        start = rfind_nth_occurrence(text, " ", nth=max_words+1, endindex=index)
        if not start == 0:
            start += 1 # +1 to Remove the first " "
        end = find_nth_occurrence(text, " ", nth=max_words+1, startindex=index+len(keyword))
        if end == len(text)-1:
            end += 1
        indices_of_text = set(range(start, end))
        if cut_sentences:
            sentence_indices, _ = cut_to_sentence(text, keyword, index)
            indices_of_text.intersection_update(set(sentence_indices))
        for i in indices_of_text:
            result_indices.add(i)

    result_indices = list(result_indices)
    result_indices.sort()

    result = ""
    i_before = -1
    for _i, i in enumerate(result_indices):
        if not (i-1) == i_before:
            result += " " + sep + " " + text[i]
            i_before = i
        else:
            result += text[i]
            i_before = i

        # If the last word is not the end of the text add the sperator.
        if _i == len(result_indices)-1:
            if not i == len(text)-1:
                result += " " + sep

    return result

def find_and_replace(text, find_str, replacement_str):
    """ Find and replace a find_str with a replacement_str in text. """
    start = text.find(find_str)
    offset = 0
    while start != -1:
        # update the index compatible to the whole text
        start = start + offset

        # replace (cut the original word out and insert the replacement)
        text = text[:start] + replacement_str + text[start+len(find_str):]

        offset = start + len(replacement_str)
        start = text[offset:].find(find_str)

    return text


if __name__ == "__main__":

    TEXT = ('Sed ut perspiciatis, unde omnis iste natus error sit voluptatem '
            'accusantium doloremque laudantium, totam rem aperiam eaque '
            'ipsa, quae ab illo inventore veritatis et quasi architecto '
            'beatae vitae dicta sunt, explicabo. Nemo enim ipsam voluptatem, '
            'quia voluptas sit, aspernatur aut odit aut fugit, sed quia '
            'consequuntur magni dolores eos, qui ratione voluptatem sequi '
            'nesciunt, neque porro quisquam est, qui dolorem ipsum, quia '
            'dolor sit amet consectetur adipisci[ng] velit, sed quia non '
            'numquam [do] eius modi tempora inci[di]dunt, ut labore et '
            'dolore magnam aliquam quaerat voluptatem. Ut enim ad minima '
            'veniam, quis nostrum exercitationem ullam corporis suscipit '
            'laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis '
            'autem vel eum iure reprehenderit, qui in ea voluptate velit '
            'esse, quam nihil molestiae consequatur, vel illum, qui dolorem '
            'eum fugiat, quo voluptas nulla pariatur? At vero eos et '
            'accusamus et iusto odio dignissimos ducimus, qui blanditiis '
            'praesentium voluptatum deleniti atque corrupti, quos dolores '
            'et quas molestias excepturi sint, obcaecati cupiditate non '
            'provident, similique sunt in culpa, qui officia deserunt '
            'mollitia animi, id est laborum et dolorum fuga. Et harum quidem '
            'rerum facilis est et expedita distinctio. Nam libero tempore, '
            'cum soluta nobis est eligendi optio, cumque nihil impedit, quo '
            'minus id, quod maxime placeat, facere possimus, omnis voluptas '
            'assumenda est, omnis dolor repellendus. Temporibus autem '
            'quibusdam et aut officiis debitis aut rerum necessitatibus '
            'saepe eveniet, ut et voluptates repudiandae sint et molestiae '
            'non recusandae. Itaque earum rerum hic tenetur a sapiente '
            'delectus, ut aut reiciendis voluptatibus maiores alias '
            'consequatur aut perferendis doloribus asperiores repellat.')

    # KEYWORDS = ["Sed", "lorem ipsum", "quo", "recusandae", "doloribus"]
    KEYWORDS = ["repellendus"]

    result_text = keywords_in_context(TEXT, KEYWORDS)
    # Highlight Keywords
    for k in KEYWORDS:
        result_text = find_and_replace(result_text, k, "\x1b[34m"+k+"\x1b[0m")

    print(result_text)
    
```
##### Comparison

| Solution | Solver               | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Sefa Şenlik          | Abstract Data Types | -                   | +                   | -                        | -           | +     |
| B        | Jasur Tursunov       | Shared Data         | +                   | -                   | +                        | +           | -     |

###### Reasoning

<ins>Change in algorithm:</ins> Even though algorithm modifications are rather difficult in both shared data and ADD approaches, Solution A can handle changes better as it offers a simpler formula. In the case of Solution B, even if we want to form the solution title by title, it will require an overhaul of multiple classes.

<ins>Change in data representation:</ins> In Solution B, data representations can be changed inside individual Python modules and classes without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution A since there is no information hiding and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution A performs better as Solution B requires function calls from different classes. Likewise, class instances may consume more memory than a main program with subroutines.
> Average task completion time : 
> Solution B = 0.00064 sec | Solution A = 0.0027 sec

<ins>Reuse:</ins> As Solution B comprises of separate classes with loose coupling, reusing them for some other purpose would be easier. 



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

| Solution | Solver               | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Aleksandra Blinova   | Abstract Data Types | -                   | +                   | -                        | -           | +     |
| B        | Jasur Tursunov       | Shared Data         | +                   | -                   | +                        | +           | -     |

###### Reasoning

<ins>Change in algorithm:</ins> Even though algorithm modifications are rather difficult in both shared data and ADD approaches, Solution B can handle changes better as it offers a simpler formula. In the case of Solution A, even if we want to form the solution title by title, it will require an overhaul of multiple classes.

<ins>Change in data representation:</ins> In Solution A, data representations can be changed inside classes (C#) without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution B since there is no information hiding and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution B performs better as Solution A requires function calls from different classes. Likewise, class instances may consume more memory than a main program with subroutines.

<ins>Reuse:</ins> As Solution A comprises of separate classes with loose coupling, reusing them for some other purpose would be easier. 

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

| Solution | Solver               | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | -------------------- | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Sefa Şenlik          | Abstract Data Types | -                   | +                   | -                        | -           | +     |
| B        | Anastasiia Namestnik | Shared Data         | +                   | -                   | +                        | +           | -     |

###### Reasoning

<ins>Change in algorithm:</ins> Even though algorithm modifications are rather difficult in both shared data and ADD approaches, Solution B can handle changes better as it offers a simpler formula. In the case of Solution A, even if we want to form the solution title by title, it will require an overhaul of multiple classes.

<ins>Change in data representation:</ins> In Solution A, data representations can be changed inside individual Python modules and classes without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution B since there is no information hiding and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution B performs better as Solution A requires function calls from different classes. Likewise, class instances may consume more memory than a main program with subroutines.
> Average task completion time (10 runs, 19 titles): 
> Solution A = 0.0108 sec | Solution B = 0.0027 sec

<ins>Reuse:</ins> As Solution A comprises of separate classes with loose coupling, reusing them for some other purpose would be easier. Considering an instance of a passive reuse case, any other Python program can use the *make_bold* method of the *Formatter* class to output bold texts in Jupyter.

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
and [all_placements.txt (7z)](https://github.com/tursunovJr/spalmalo-MoniCovid/blob/ASD_Task8/all_placements.7z)

##### Comparison

| Solution | Solver             | Method              | Change in algorithm | Change in data rep. | Additional functionality | Performance | Reuse |
| -------- | ------------------ | ------------------- | ------------------- | ------------------- | ------------------------ | ----------- | ----- |
| A        | Sefa Şenlik        | Event-driven        | +                   | -                   | +                        | +           | -     |
| B        | Aleksandra Blinova | Abstract Data Types | -                   | +                   | -                        | +           | +     |

###### Reasoning

<ins>Change in algorithm:</ins> For introducing new functionality, the implicit invocation (event-driven) solution works considerably well. However, it has some of the same drawbacks as the shared data method, featuring inadequate support for reuse and modification in data representation.

<ins>Change in data representation:</ins> In Solution B, data representations can be changed inside individual C# modules and classes without affecting others. Nevertheless, it will be a difficult task to change the data representation in Solution A since there is no information hiding (several functions use the same global *chess_board* object) and the representation form affects all modules.

<ins>Additional functionality:</ins> Object-oriented approaches are relatively disadvantageous in terms of adding new functions. According to Garlan/Shaw, the simplicity and integrity of the existing modules need to hindered to add new functions. These complications also lead to possible performance issues.

<ins>Performance:</ins> Solution A performs better as Solution B requires function calls from different classes. Likewise, class instances may consume more memory than a main program with asynchronous methods. However, it is also worth mentioning that C# code is likely to be faster than Python implementations.

<ins>Reuse:</ins> ADD solutions usually comprise of separate classes with loose coupling; thus, reusing them for some other purpose is easier. In addition, _software development for reuse_ is also more practical with the object-oriented methodology because the piece of software in question can easily be written to function with other parts of the code through its interface. In fact, implicit invocation (event-driven) methodology can favor reuse as well, but the functions of solution A use shared data so that they can be said to be interlaced and tightly coupled.