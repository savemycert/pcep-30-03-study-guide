# PCEP-30-03 Sample Questions with Answers

20 worked practice questions for the **PCEP – Certified Entry-Level Python Programmer (PCEP-30-03)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [PCEP-30-03 practice questions](https://www.savemycert.com/practice/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide) on SaveMyCert.

## Question 1

*Computer Programming and Python Fundamentals*

**A textbook describes one part of a programming language as "the rules that say how words and symbols may be put together to form valid statements". Which part of the language is being described?** Choose one.

- **a.** The language's alphabet
- **b.** The language's semantics
- **c.** The language's lexis
- **d.** The language's syntax

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The alphabet is the set of characters a language is written in. It says nothing about how words combine.
- **b** ❌ Semantics is about meaning: whether a well-formed statement makes sense and what it does when it runs.
- **c** ❌ Lexis is the dictionary of words and symbols the language accepts (keywords, names, operators, literals), not the rules for arranging them.
- **d** ✅ Correct. Syntax is the set of rules for combining words and symbols into well-formed statements, such as an if line needing a condition and a colon.

**The concept.** A programming language has an alphabet (characters), a lexis (its words), a syntax (rules for combining words) and semantics (what the combinations mean).

**Why this is correct.** The description is about arrangement: which combinations of words and symbols are allowed. That is syntax. Lexis is the vocabulary itself, semantics is the meaning of a correctly formed statement, and the alphabet is only the set of characters. A line such as if x > 5 without its colon uses valid words in an invalid arrangement, which breaks the syntax.

**How to reason it out**

1. Note what the description is about: the arrangement of words, not the words themselves.
2. Recall that lexis is the vocabulary and semantics is meaning.
3. Rules for arrangement are syntax.

> **Exam tip:** Lexis = the words, syntax = how they may be arranged, semantics = what the arrangement means.

</details>

📖 Learn this topic: [PCEP Python Fundamentals: Compilers, Interpreters, Syntax, Keywords, Indentation and Comments](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-interpreter-compiler-syntax-keywords-indentation/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 2

*Computer Programming and Python Fundamentals*

**Which part of a programming language is its set of valid words, such as keywords, operator symbols and the form that names and literals may take?** Choose one.

- **a.** Its bytecode
- **b.** Its semantics
- **c.** Its lexis
- **d.** Its syntax

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Bytecode is what CPython produces when it translates source code. It is a stage of execution, not part of the language's definition.
- **b** ❌ Semantics describes what a correctly formed statement means and does, not which words exist.
- **c** ✅ Correct. The lexis is the language's dictionary: the words and symbols it recognises, including keywords like if and while and operators like //.
- **d** ❌ Syntax is the set of rules for arranging those words into statements, not the words themselves.

**The concept.** Lexis is the vocabulary of a language: every word and symbol it recognises.

**Why this is correct.** Natural languages and programming languages are both described in layers. The lexis (or dictionary) lists the words that exist; in Python that means keywords, operators, delimiters and the allowed forms of names and literals. Syntax then says how those words may be combined, and semantics says what the combinations mean. Bytecode is not a layer of the language at all; it is an internal form CPython runs.

**How to reason it out**

1. The question asks about the words themselves.
2. Separate words (lexis) from arrangement (syntax) and meaning (semantics).
3. Rule out bytecode, which belongs to execution, not to the language's definition.

> **Exam tip:** If the question is 'which words exist?', the answer is lexis.

</details>

📖 Learn this topic: [PCEP Python Fundamentals: Compilers, Interpreters, Syntax, Keywords, Indentation and Comments](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-interpreter-compiler-syntax-keywords-indentation/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 3

*Computer Programming and Python Fundamentals*

**A program runs `x = <literal>` and then `print(type(x).__name__)`. Which literal makes it print float?** Choose one.

- **a.** "2.3"
- **b.** 0x23
- **c.** 23
- **d.** 2e3

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Anything inside quotes is a str literal, whatever characters it contains.
- **b** ❌ The 0x prefix writes an int in hexadecimal (35); it never makes a float.
- **c** ❌ Digits with no decimal point and no exponent form an int literal.
- **d** ✅ A literal with an exponent (e or E) is a float even with no decimal point; 2e3 is 2000.0.

**The concept.** Python decides a literal's type from how it is written: quotes make str, a decimal point or exponent makes float, plain digits or a 0b/0o/0x prefix make int.

**Why this is correct.** 2e3 uses scientific notation, which always produces a float, so type(x).__name__ is float and the value is 2000.0. The quoted "2.3" is a str even though it looks numeric, 23 is an int, and 0x23 is an int written in hexadecimal.

**How to reason it out**

1. Check for quotes first: quoted text is always str.
2. Look for a decimal point or an e/E exponent: either makes a float.
3. Treat plain digits and 0b/0o/0x prefixes as int.
4. Only 2e3 has an exponent and no quotes.

> **Exam tip:** An exponent (e/E) or a decimal point makes a float literal; quotes make a str.

</details>

📖 Learn this topic: [Python Literals and Variables for PCEP-30-03: int, float, str, bool, Identifiers and PEP 8](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/pcep-python-literals-and-variables/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 4

*Computer Programming and Python Fundamentals*

**What does this code print?
```python
a = 7
b = 2
print(a / b, a // b, a % b)
```** Choose one.

- **a.** 3 3 1
- **b.** 3.5 3.5 1
- **c.** 3 3.5 1
- **d.** 3.5 3 1

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This treats / like // . In Python 3 the / operator always performs true division and returns a float, so 7 / 2 is 3.5.
- **b** ❌ // does not keep the fractional part: 7 // 2 rounds down to the int 3.
- **c** ❌ This swaps the two division operators. // is floor division (3); / is true division (3.5).
- **d** ✅ Correct. / is true division and gives the float 3.5, // is floor division and gives the int 3, and % gives the remainder 1.

**The concept.** Python has two division operators: / (true division, always a float) and // (floor division, rounds down), plus % for the remainder.

**Why this is correct.** 7 / 2 is true division and evaluates to 3.5. 7 // 2 is floor division: the result is rounded down to the whole number 3, and because both operands are ints the result is an int. 7 % 2 is the remainder after that floor division, 1. print() separates its three arguments with spaces, giving 3.5 3 1.

**How to reason it out**

1. Evaluate 7 / 2: true division, result 3.5.
2. Evaluate 7 // 2: floor division of two ints, result 3.
3. Evaluate 7 % 2: the remainder, result 1.
4. print() joins the values with single spaces.

> **Exam tip:** / always gives a float; // rounds down; % is what is left over.

</details>

📖 Learn this topic: [PCEP Python Operators, Expressions, print(), input() and Type Conversion](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-operators-input-output-and-type-conversion/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 5

*Control Flow: Conditional Blocks and Loops*

**What is printed when this code runs?
```python
temp = 18
if temp > 20:
    print("warm")
print("done")
```** Choose one.

- **a.** warm only
- **b.** warm, then done
- **c.** done only
- **d.** nothing at all

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The block is skipped, and the last line is not part of the if block, so it is never skipped.
- **b** ❌ warm would print only if temp > 20 were True. 18 > 20 is False, so the indented line is skipped.
- **c** ✅ Correct. The condition 18 > 20 is False, so the indented print is skipped; print("done") is not indented, so it runs either way.
- **d** ❌ Only the indented line belongs to the if. The unindented print("done") runs whatever the condition is.

**The concept.** An if statement runs its indented block only when the condition is True; code after the block, at the outer indentation, runs either way.

**Why this is correct.** temp > 20 evaluates to 18 > 20, which is False, so Python skips the indented block that prints warm. The last line is written at the same indentation as the if keyword, so it is not part of the block and runs every time. The output is the single line done. A learner who treats every line after the if as belonging to it predicts nothing is printed.

**How to reason it out**

1. Evaluate the condition: 18 > 20 is False.
2. Skip every line indented under the if.
3. Run the next line at the if's own indentation.
4. The output is done.

> **Exam tip:** Indentation decides what the if controls: a False condition skips only the indented block.

</details>

📖 Learn this topic: [Python if, elif and else for PCEP-30-03: Conditional Execution, Nested and Compound Conditions](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-if-elif-else-conditional-statements/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 6

*Control Flow: Conditional Blocks and Loops*

**What does this program print?
```python
n = 10
while n < 5:
    print(n)
    n += 1
print("done")
```** Choose one.

- **a.** done
- **b.** 10, 11, 12, 13, 14 and then done
- **c.** 10 and then done
- **d.** Nothing, because the loop runs forever

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The condition 10 < 5 is False on the very first check, so the body is skipped and only the line after the loop runs.
- **b** ❌ These values would need n to start below 5. Starting at 10, the condition is already False and the body never starts.
- **c** ❌ This assumes the body runs once before the condition is checked. A while loop tests its condition first, so a body can run zero times.
- **d** ❌ The loop cannot run forever: its condition is False at the first check, so it ends at once and done is printed.

**The concept.** A while loop checks its condition before every pass, including the first, so its body can run zero times.

**Why this is correct.** The header while n < 5: is evaluated before the body runs. With n equal to 10 the condition is False, so Python skips the whole indented block and continues with print("done"). Running the program on CPython 3.13 prints only done. Answers that print 10 assume a check-after-body loop, which Python does not have.

**How to reason it out**

1. Note the starting value: n is 10.
2. Evaluate the condition before the first pass: 10 < 5 is False.
3. Skip the body and run the next statement after the loop.
4. Only done is printed.

> **Exam tip:** while tests first: if the condition starts False, the body runs zero times.

</details>

📖 Learn this topic: [Python while Loops, for Loops and range() for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-while-loops-for-loops-and-range/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 7

*Control Flow: Conditional Blocks and Loops*

**Which line does this program print fourth?
```python
for i in range(2):
    for j in range(3):
        print(i, j)
```** Choose one.

- **a.** 2 0
- **b.** 0 3
- **c.** 1 1
- **d.** 1 0

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ range(2) gives i only 0 and 1, so i is never 2. The fourth line comes from i = 1.
- **b** ❌ range(3) stops before 3, so j takes only 0, 1 and 2. A line with j equal to 3 is never printed.
- **c** ❌ This order lets the outer variable change fastest (0 0, 1 0, 0 1, 1 1). In Python the inner loop finishes all its passes before the outer variable moves on.
- **d** ✅ Correct. The inner loop prints 0 0, 0 1 and 0 2 for i = 0; the fourth line is the first pass of i = 1, which prints 1 0.

**The concept.** In nested loops the inner loop runs all of its passes for each single pass of the outer loop.

**Why this is correct.** For i = 0 the inner loop runs j = 0, 1, 2 and prints 0 0, 0 1, 0 2. Only then does the outer loop move to i = 1 and the inner loop starts again from j = 0, so the fourth line is 1 0. CPython 3.13 prints the six lines 0 0, 0 1, 0 2, 1 0, 1 1, 1 2. The answer 1 1 assumes the outer variable changes fastest, which is the wrong way round.

**How to reason it out**

1. Fix i = 0 and run the whole inner loop: 0 0, 0 1, 0 2.
2. That is three lines; the fourth starts the next outer pass.
3. i becomes 1 and j restarts at 0.
4. The fourth line is 1 0.

> **Exam tip:** The inner loop runs to the end before the outer loop variable takes its next value.

</details>

📖 Learn this topic: [Python Nested Loops, break, continue and pass for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-nested-loops-break-continue-pass/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 8

*Control Flow: Conditional Blocks and Loops*

**What is printed when this code runs?
```python
n = 7
if n % 2 == 0:
    print("even")
else:
    print("odd")
print("checked")
```** Choose one.

- **a.** odd, then checked
- **b.** even, then checked
- **c.** even, odd, then checked
- **d.** odd

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. 7 % 2 is 1, so the condition is False and the else block prints odd; checked is outside both blocks and prints afterwards.
- **b** ❌ even needs 7 % 2 == 0, but 7 % 2 is 1, so the if block is skipped.
- **c** ❌ An if-else runs exactly one of its two blocks, never both.
- **d** ❌ The else block does print odd, but print("checked") is unindented, so it runs after the if-else whichever path was taken.

**The concept.** An if-else runs exactly one of two blocks: the if block when the condition is True, the else block when it is False.

**Why this is correct.** 7 % 2 gives the remainder 1, and 1 == 0 is False, so Python skips the if block and runs the else block, printing odd. The if-else is then finished and the program continues with print("checked"), which sits at the outer indentation. Both blocks never run together, and the statement after the if-else is not part of either branch.

**How to reason it out**

1. Compute 7 % 2: the remainder is 1.
2. 1 == 0 is False, so the else block runs.
3. After the if-else, run the unindented print.
4. The output is odd, then checked.

> **Exam tip:** if-else always takes exactly one path; code after it runs in both cases.

</details>

📖 Learn this topic: [Python if, elif and else for PCEP-30-03: Conditional Execution, Nested and Compound Conditions](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-if-elif-else-conditional-statements/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 9

*Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings*

**What does this program print?
```python
nums = [10, 20, 30, 40, 50]
print(nums[-2])
```** Choose one.

- **a.** 40
- **b.** 30
- **c.** 20
- **d.** 50

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Negative indexes count from the end: -1 is 50, so -2 is the element before it, 40.
- **b** ❌ 30 is the middle element at index 2 (or -3). Index -2 is the second element counting from the end.
- **c** ❌ 20 is at index 1 (or -4). This treats -2 as the second element from the start, but a negative index counts back from the end.
- **d** ❌ 50 is nums[-1], the last element. Index -2 is one step further from the end.

**The concept.** A negative index counts from the end of a list: -1 is the last element, -2 the one before it.

**Why this is correct.** Python maps a negative index i to len(list) + i. Here the list has 5 elements, so -2 becomes index 3, which holds 40. Running the program on CPython 3.13 prints 40. Answering 20 counts -2 from the front, and answering 50 confuses -2 with -1.

**How to reason it out**

1. Count the elements: there are 5.
2. Convert the negative index: 5 + (-2) = 3.
3. Read index 3 counting from 0: 10, 20, 30, 40.
4. The program prints 40.

> **Exam tip:** nums[-1] is the last element; nums[-k] is the k-th element from the end.

</details>

📖 Learn this topic: [Python Lists, Slicing, List Methods and Nested Lists for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-lists-slicing-methods-and-nested-lists/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 10

*Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings*

**What does this program print?
```python
a = (5)
b = (5,)
print(type(a), type(b))
```** Choose one.

- **a.** <class 'int'> <class 'tuple'>
- **b.** <class 'tuple'> <class 'tuple'>
- **c.** <class 'tuple'> <class 'int'>
- **d.** <class 'int'> <class 'int'>

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Parentheses alone only group an expression, so a is the int 5. The trailing comma is what makes b a one-element tuple.
- **b** ❌ This assumes parentheses create a tuple. (5) is just the number 5 in grouping brackets; without a comma there is no tuple.
- **c** ❌ This reverses the two rules: (5) has no comma and stays an int, while (5,) has a comma and is a tuple.
- **d** ❌ This ignores the comma in (5,). A trailing comma after a single value creates a tuple with one element.

**The concept.** A tuple is created by commas, not by parentheses; a one-element tuple needs a trailing comma.

**Why this is correct.** In Python the comma builds a tuple. (5) is the integer 5 written inside grouping parentheses, the same as 5 or (2 + 3). (5,) contains a comma, so it is a tuple holding one element. Running the code on CPython 3.13 prints <class 'int'> <class 'tuple'>. Options that call a a tuple assume the brackets do the work.

**How to reason it out**

1. Look for a comma in each right-hand side.
2. (5) has no comma, so it is only a grouped int.
3. (5,) has a comma, so it is a tuple of length 1.
4. type() therefore reports int, then tuple.

> **Exam tip:** One-element tuple: write the trailing comma, (5,) — (5) is just 5.

</details>

📖 Learn this topic: [Python Tuples, Sets and Dictionaries for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-tuples-sets-and-dictionaries/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 11

*Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings*

**What is printed?
```python
s = "a\tb\\c"
print(len(s))
```** Choose one.

- **a.** 7
- **b.** 4
- **c.** 5
- **d.** 6

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ 7 counts the characters as typed in the source. Each escape sequence becomes a single character in the string.
- **b** ❌ 4 would mean an escape sequence produced no character at all. \t produces a tab and \\ produces one backslash.
- **c** ✅ Correct. \t is one tab character and \\ is one backslash, so the string holds a, tab, b, backslash, c.
- **d** ❌ 6 treats only one of the two escape sequences as a single character. Both \t and \\ count as one character each.

**The concept.** An escape sequence starts with a backslash in the source code but stores a single character in the string.

**Why this is correct.** The literal "a\tb\\c" contains two escape sequences. \t is stored as one tab character and \\ is stored as one backslash. The string therefore holds five characters: a, tab, b, backslash, c, and len() returns 5. On CPython 3.13 the program printed 5. Counting the typed characters gives 7, which is the most common mistake.

**How to reason it out**

1. Find each backslash in the literal.
2. Replace each escape sequence with the one character it stands for.
3. Count the characters that remain: a, tab, b, backslash, c.
4. len() returns 5.

> **Exam tip:** Each escape sequence such as \n, \t or \\ counts as one character in len().

</details>

📖 Learn this topic: [Python Strings: Slicing, Methods and Formatting for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-strings-slicing-methods-and-formatting/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 12

*Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings*

**What does this program print?
```python
data = [1, 2, 3, 4, 5, 6]
print(data[1:4])
```** Choose one.

- **a.** [1, 2, 3]
- **b.** [2, 3, 4]
- **c.** [1, 2, 3, 4]
- **d.** [2, 3, 4, 5]

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ These are indexes 0 to 2. The slice starts at index 1, not at the first element.
- **b** ✅ Correct. data[1:4] takes indexes 1, 2 and 3, which hold 2, 3 and 4; the stop index 4 is excluded.
- **c** ❌ This starts at index 0 and treats the stop as a count of elements. The slice starts at index 1 (the second element) and stops before index 4.
- **d** ❌ This includes index 4 (the value 5). The stop index of a slice is excluded.

**The concept.** A slice list[start:stop] includes the element at start and stops just before stop.

**Why this is correct.** Indexes start at 0, so index 1 holds 2. The slice runs up to but not including index 4, so it takes indexes 1, 2 and 3: [2, 3, 4]. CPython 3.13 prints [2, 3, 4]. The usual mistakes are counting from 1 or including the stop index.

**How to reason it out**

1. Number the elements from 0: index 1 holds 2, index 4 holds 5.
2. Start at index 1.
3. Stop before index 4, so the last one taken is index 3.
4. The result is [2, 3, 4].

> **Exam tip:** Start is included, stop is excluded: data[1:4] has 4 - 1 = 3 elements.

</details>

📖 Learn this topic: [Python Lists, Slicing, List Methods and Nested Lists for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-lists-slicing-methods-and-nested-lists/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 13

*Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings*

**A program needs a variable t that holds a tuple with exactly one element, the string "xy". Which TWO statements create it? (Select TWO.)** Choose 2.

- **a.** t = "xy",
- **b.** t = ["xy"]
- **c.** t = ("xy")
- **d.** t = ("xy",)
- **e.** t = tuple("xy")

<details>
<summary>Show answer and explanation</summary>

**Answer: a, d**

- **a** ✅ Correct. A comma without parentheses still builds a tuple, so t is ('xy',) with one element.
- **b** ❌ Square brackets create a list. ['xy'] has one element, but it is a list, not a tuple.
- **c** ❌ Without a comma the parentheses are just grouping, so t is the string 'xy', not a tuple.
- **d** ✅ Correct. The trailing comma makes a tuple, and the parentheses only group it: t is ('xy',), length 1.
- **e** ❌ tuple() iterates over the string, giving one element per character: ('x', 'y'), which has two elements.

**The concept.** Commas create tuples; tuple() turns an iterable into a tuple element by element.

**Why this is correct.** Both t = ("xy",) and t = "xy", produce ('xy',): the comma is what makes the tuple, so the parentheses are optional. ("xy") is only the string. tuple("xy") walks the string and returns ('x', 'y'), two elements. ["xy"] is a list. Each candidate was run on CPython 3.13 and its repr and length checked.

**How to reason it out**

1. Ask what makes a tuple: a comma between or after values.
2. Check each candidate for a trailing comma: the first two have one.
3. Remember tuple(iterable) splits a string into characters.
4. Rule out the list made with square brackets.

> **Exam tip:** The comma makes the tuple; tuple("xy") splits the string into ('x', 'y').

</details>

📖 Learn this topic: [Python Tuples, Sets and Dictionaries for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-tuples-sets-and-dictionaries/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 14

*Functions and Exceptions*

**A student's program repeats the same five lines that work out a discount in three different places, and each place discounts a different price. Every time the discount rule changes, all three copies must be edited by hand. Which change best improves reuse and maintainability?** Choose one.

- **a.** Keep all three copies and add a comment above each one explaining the rule
- **b.** Join the five lines into one line with semicolons in each of the three places
- **c.** Define the five lines once as a function that takes the price, and call it in all three places
- **d.** Compute the discount once at the top of the program, store it in a variable, and use that variable in all three places

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Comments document the rule but do not remove the copies, so every rule change still means editing three places.
- **b** ❌ This makes each copy shorter to look at but there are still three copies to keep in step, and the code is harder to read.
- **c** ✅ Correct. One definition holds the rule; each place calls it with its own price, so a change to the rule is made once and every caller gets it.
- **d** ❌ A stored variable holds one result, worked out from one price. Each place discounts a different price, so it needs the rule run again on its own input, which a function call does and a variable cannot.

**The concept.** Functions support decomposition (splitting a program into named pieces), reuse (call one piece many times) and maintainability (change it in one place).

**Why this is correct.** When the same block of code is needed in several places, defining it once with def and calling it wherever it is needed means the logic exists in one place. Because each place has a different price, the function takes the price and each call works out its own discount. A single stored result only fits one price, and comments or squeezing lines together leave three copies to keep in step.

**How to reason it out**

1. Spot the problem: one piece of logic is duplicated in three places.
2. Note that each place needs the rule applied to a different price.
3. Ask which option keeps the logic in one place and still runs it for each price.
4. A function defined once and called three times does that; a stored value covers only one price.

> **Exam tip:** Repeated code is a sign it should be a function: define once, call many times.

</details>

📖 Learn this topic: [Python Functions: def, Calls and return Values for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-functions-def-return-values/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 15

*Functions and Exceptions*

**Which line correctly starts the definition of a function named greet that takes no arguments?** Choose one.

- **a.** def greet:
- **b.** function greet():
- **c.** def greet():
- **d.** def greet()

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The parentheses are required even when there are no parameters. CPython reports SyntaxError: expected '('.
- **b** ❌ Python defines functions with the keyword def, not function. This line is a SyntaxError.
- **c** ✅ Correct. A function header is def, the name, parentheses (empty here) and a colon.
- **d** ❌ The header must end with a colon. CPython reports SyntaxError: expected ':'.

**The concept.** A function definition header is: def, the function name, a parenthesised parameter list (possibly empty) and a colon.

**Why this is correct.** Python requires all four parts of the header. Dropping the parentheses gives SyntaxError: expected '(' and dropping the colon gives SyntaxError: expected ':'. The word function is not a Python keyword, so that line is invalid syntax.

**How to reason it out**

1. Check the keyword: it must be def.
2. Check the parentheses after the name, even with no parameters.
3. Check the colon at the end of the header.
4. Only def greet(): has all three.

> **Exam tip:** def name(): — keyword, name, parentheses, colon; none of them is optional.

</details>

📖 Learn this topic: [Python Functions: def, Calls and return Values for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-functions-def-return-values/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 16

*Functions and Exceptions*

**Look at this program:
```python
def area(w, h):
    return w * h

print(area(3, 4))
```
Which description of the names and values in it is correct?** Choose one.

- **a.** Each of w, h, 3 and 4 is a parameter of the area function
- **b.** w and h are parameters, and 3 and 4 are arguments
- **c.** Each of w, h, 3 and 4 is an argument of the area function
- **d.** 3 and 4 are parameters, and w and h are arguments

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ 3 and 4 are values passed in the call, which makes them arguments.
- **b** ✅ Correct. Names listed in the def header are parameters; the values written in the call are arguments, and each argument is bound to its parameter.
- **c** ❌ w and h appear in the definition, so they are parameters, not arguments.
- **d** ❌ This swaps the two terms. The def header lists parameters; the call supplies arguments.

**The concept.** A parameter is a name in a function's definition; an argument is the value passed for it in a call.

**Why this is correct.** def area(w, h): declares two parameters, w and h. The call area(3, 4) passes two arguments, 3 and 4, which Python binds to w and h by position. The distractors either swap the terms or lump both kinds together.

**How to reason it out**

1. Find the def line: the names inside its parentheses are parameters.
2. Find the call: the values inside its parentheses are arguments.
3. Match each argument to its parameter by position: w gets 3, h gets 4.

> **Exam tip:** Parameters live in the def header; arguments live in the call.

</details>

📖 Learn this topic: [Python Parameters, Arguments, *args, **kwargs and Scope for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-function-parameters-arguments-scope/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 17

*Functions and Exceptions*

**A beginner asks what Python means by an exception. Which description is accurate?** Choose one.

- **a.** A check the interpreter performs on the whole file before the first line of it is executed
- **b.** A signal raised while the program runs that stops the current flow unless code handles it
- **c.** A warning shown on the screen, after which the program carries on with the next line
- **d.** A special placeholder value that a failed operation hands back in place of its result

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Checking the file before it runs describes syntax checking. Runtime exceptions such as ZeroDivisionError appear only when the faulty line is reached.
- **b** ✅ Correct. An exception is raised at run time when an operation cannot be completed; if nothing handles it, the program stops and prints a traceback.
- **c** ❌ A warning-and-continue model is what many beginners expect, but an unhandled exception stops the program; the next line does not run.
- **d** ❌ Failed operations such as int("abc") do not return a placeholder value; they raise an exception instead of returning anything.

**The concept.** An exception is Python's way of reporting, at run time, that an operation could not be completed.

**Why this is correct.** When a line such as 10 / 0 or int("abc") cannot do its job, Python raises an exception. The exception interrupts the normal top-to-bottom flow: unless a try/except handles it, the program stops and prints a traceback naming the exception type. It is not a warning that lets the program continue, and it is not a value that the operation returns.

**How to reason it out**

1. Recall what happens when an impossible operation such as 10 / 0 is reached.
2. Python raises an exception object describing the problem.
3. If nothing handles it, execution stops and a traceback is printed.
4. Pick the description that combines 'raised at run time' with 'stops unless handled'.

> **Exam tip:** An exception is raised at run time and stops the program unless it is handled.

</details>

📖 Learn this topic: [Python Exceptions and try-except for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-exceptions-and-try-except/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 18

*File Handling and Module Imports*

**A program keeps a log in events.txt. Each run must add one new line after the lines already in the file, and the earlier lines must stay. Which call opens the file for this?** Choose one.

- **a.** open("events.txt")
- **b.** open("events.txt", "w")
- **c.** open("events.txt", "r")
- **d.** open("events.txt", "a")

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ With no mode, open() uses "r", read-only text mode, so the program could not write the new line.
- **b** ❌ Mode "w" empties an existing file as soon as it is opened, so the earlier lines would be lost.
- **c** ❌ Mode "r" opens the file for reading only; calling write() on it raises io.UnsupportedOperation: not writable.
- **d** ✅ Correct. Mode "a" (append) keeps the existing content and every write goes to the end of the file.

**The concept.** The mode string passed to open() decides what the program may do with the file: "r" reads, "w" writes from an empty file, "a" writes at the end.

**Why this is correct.** Only append mode keeps what is already in the file and adds new writes after it. Write mode is the tempting near-twin: it also lets the program write, but it truncates the file to zero length when it opens it. "r", and open() with no mode (which means "r"), do not allow writing at all.

**How to reason it out**

1. Note the two requirements: write a new line, and keep the old lines.
2. Rule out "r" and the default mode: they are read-only.
3. Compare "w" and "a": both write, but "w" empties the file first.
4. Choose "a", which writes at the end and keeps existing content.

> **Exam tip:** Need to add to a file and keep its contents? Use "a"; "w" starts the file from empty.

</details>

📖 Learn this topic: [Python File Handling: Text Files and CSV Files for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-file-handling-text-and-csv-files/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 19

*File Handling and Module Imports*

**A script writes today's report to report.txt. Yesterday's report is already in that file and must be replaced completely, so only today's text is left. Which call opens the file for this?** Choose one.

- **a.** open("report.txt")
- **b.** open("report.txt", "w")
- **c.** open("report.txt", "a")
- **d.** open("report.txt", "r")

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ No mode means "r": the file opens read-only and the script could not write today's report.
- **b** ✅ Correct. Mode "w" truncates the existing file to empty when it opens, so only what the script writes now is kept.
- **c** ❌ Append mode keeps yesterday's report and adds today's after it, so both would be in the file.
- **d** ❌ Mode "r" is read-only; write() on this file raises io.UnsupportedOperation: not writable.

**The concept.** Write mode "w" opens a file for writing and empties it first (or creates it if it does not exist).

**Why this is correct.** Replacing the whole content is exactly what "w" does: the old text is discarded at open time and the file then holds only what is written. "a" would keep the old report, and both "r" and the default mode are read-only.

**How to reason it out**

1. Requirement: write, and discard the old content.
2. "r" and no mode are read-only, so they cannot write.
3. "a" writes but keeps old content.
4. "w" writes and empties the file first.

> **Exam tip:** "w" replaces a file's content; "a" adds to it.

</details>

📖 Learn this topic: [Python File Handling: Text Files and CSV Files for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-file-handling-text-and-csv-files/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

## Question 20

*File Handling and Module Imports*

**A beginner needs square roots in a homework program and plans to write a function that approximates them by repeated guessing. A classmate suggests importing the standard math module instead. What is the main benefit of that suggestion?** Choose one.

- **a.** The program can call the module's functions without writing the module's name
- **b.** The program reuses existing, tested code instead of re-creating and debugging it
- **c.** The module's functions can then be called on lines above the import statement
- **d.** Each call to math.sqrt() reloads the module so the program picks up its newest version

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ After import math, its functions are reached through the module name, as in math.sqrt(). Importing does not turn them into bare built-in names.
- **b** ✅ Correct. A module is code someone has already written and tested; importing it lets the program use that work instead of repeating it.
- **c** ❌ Python runs a file from top to bottom, so math only exists after the import line has run. A call placed above it raises NameError.
- **d** ❌ A module is loaded once, when import runs; later calls use the already-loaded module and do not reload it.

**The concept.** Importing a module loads existing code so a program can use the functions and values it provides.

**Why this is correct.** The purpose of import is reuse: the standard library already contains carefully written, tested code such as math.sqrt(), so a program imports it instead of writing and debugging its own version. Importing does not make the module's names usable before the import line runs, does not reload the module on every call, and does not make its names usable without the module prefix.

**How to reason it out**

1. Ask what problem the classmate's suggestion solves.
2. Writing your own square-root routine means writing, testing and fixing it yourself.
3. The math module already provides sqrt(), written and tested by others.
4. Reuse of tested code is the benefit; the other options describe things import does not do (early calls, reloading, dropping the prefix).

> **Exam tip:** Import existing code to reuse tested work instead of writing it again.

</details>

📖 Learn this topic: [Python Modules for PCEP-30-03: import, math and random](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-import-math-and-random-modules/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)

---

[← Back to the PCEP-30-03 study guide](README.md)
