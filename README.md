# PCEP-30-03 Study Guide: PCEP – Certified Entry-Level Python Programmer

A free, open study guide for the **PCEP – Certified Entry-Level Python Programmer (PCEP-30-03)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide) are a one-time paid upgrade.

> **Our PCEP content follows PCEP-30-03.** PCEP-30-03 came out on October 31, 2026. The older PCEP-30-02 exam stays open until November 30, 2027, so check which version your voucher is for. Source: [Python Institute PCEP-30-02 exam page](https://pythoninstitute.org/pcep-30-02).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Computer Programming and Python Fundamentals](#domain-1-computer-programming-and-python-fundamentals)
  - [Domain 2: Control Flow: Conditional Blocks and Loops](#domain-2-control-flow-conditional-blocks-and-loops)
  - [Domain 3: Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings](#domain-3-data-collections-lists-tuples-sets-dictionaries-and-strings)
  - [Domain 4: Functions and Exceptions](#domain-4-functions-and-exceptions)
  - [Domain 5: File Handling and Module Imports](#domain-5-file-handling-and-module-imports)
- [How to study for PCEP-30-03](#how-to-study-for-pcep-30-03)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | PCEP-30-03 |
| Level | Foundational |
| Questions | 35 |
| Time limit | 50 min |
| Passing score | 70% |
| Format | Single-select, multiple-select, interactive & scenario-based |
| Exam fee | $69 |
| Valid for | 5 years |

Exam details change. Always confirm them in the official [Python Institute PCEP-30-03 exam syllabus](https://pythoninstitute.org/pcep-exam-syllabus) from OpenEDG Python Institute.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Computer Programming and Python Fundamentals](#domain-1-computer-programming-and-python-fundamentals) | 17% | 3 |
| 2 | [Control Flow: Conditional Blocks and Loops](#domain-2-control-flow-conditional-blocks-and-loops) | 23% | 3 |
| 3 | [Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings](#domain-3-data-collections-lists-tuples-sets-dictionaries-and-strings) | 26% | 3 |
| 4 | [Functions and Exceptions](#domain-4-functions-and-exceptions) | 20% | 3 |
| 5 | [File Handling and Module Imports](#domain-5-file-handling-and-module-imports) | 14% | 2 |

That is 5 domains and 14 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Computer Programming and Python Fundamentals

**Weight: 17%.** How programs are built and run: lexis, syntax and semantics, interpretation and compilation, keywords, indentation and comments, literals and variables, operators and precedence, console input and output, and type conversion.

- [ ] **Programming language fundamentals and Python program structure**
  <br>"Explain the fundamental concepts of programming language structure and code execution" (1.1.1); "Apply the fundamental structural rules of Python programs" (1.2.1).
  - 📖 Lesson: [PCEP Python Fundamentals: Compilers, Interpreters, Syntax, Keywords, Indentation and Comments](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-interpreter-compiler-syntax-keywords-indentation/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: Lexis is a language's set of valid words and symbols, syntax is the rules for arranging them, and semantics is what valid code means.
  - Must know: A lexical error is a malformed token, a syntactic error is valid tokens in an invalid order, and a semantic error is valid code that does the wrong thing; CPython reports the first two as SyntaxError.
- [ ] **Literals and variables**
  <br>"Represent data using Python literals" (1.3.1); "Create and manage variables according to Python naming conventions" (1.3.2).
  - 📖 Lesson: [Python Literals and Variables for PCEP-30-03: int, float, str, bool, Identifiers and PEP 8](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/pcep-python-literals-and-variables/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: A literal's spelling sets its type: digits make an int, a decimal point or exponent makes a float, quotes make a str, and True/False make a bool.
  - Must know: Integer literals can be written in base 2 (0b), 8 (0o) or 16 (0x); the result is always an ordinary int, printed in decimal.
- [ ] **Operators, expressions, console I/O and type conversion**
  <br>"Use operators and expressions" (1.4.1); "Perform console I/O operations and type conversions" (1.4.2).
  - 📖 Lesson: [PCEP Python Operators, Expressions, print(), input() and Type Conversion](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-operators-input-output-and-type-conversion/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: / always returns a float (12 / 3 is 4.0); // and % return an int for two ints and a float if either operand is a float.
  - Must know: // rounds down towards minus infinity (-9 // 4 is -3) and % takes the divisor's sign (-9 % 4 is 3), while int() truncates towards zero (int(-2.25) is -2).

### Domain 2: Control Flow: Conditional Blocks and Loops

**Weight: 23%.** Deciding and repeating: if, if-else and if-elif-else, compound and nested conditions, while loops and the walrus operator, for loops over iterables and range(), nested loops, and break, continue and pass.

- [ ] **Conditional execution**
  <br>"Control program flow using if and if-else statements" (2.1.1); "Select among multiple execution paths using if-elif-else statements" (2.1.2); "Construct compound and nested conditional structures" (2.1.3).
  - 📖 Lesson: [Python if, elif and else for PCEP-30-03: Conditional Execution, Nested and Compound Conditions](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-if-elif-else-conditional-statements/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: An if block runs only when its condition is True; a skipped block is silent, and code after the statement always runs.
  - Must know: A variable assigned only inside a skipped block does not exist afterwards, so reading it raises NameError; assign it on every path or before the if.
- [ ] **while loops, for loops and range()**
  <br>"Create condition-controlled loops using while" (2.2.1); "Iterate through sequences and iterable objects using for and in" (2.2.2); "Generate numeric iterations using range()" (2.2.3).
  - 📖 Lesson: [Python while Loops, for Loops and range() for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-while-loops-for-loops-and-range/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: A while loop tests its condition before every pass; if it starts false, the body runs zero times.
  - Must know: A working while loop initialises its control variable, tests it in the header and updates it inside the body; after the loop it holds the first value that failed the test.
- [ ] **Nested loops and loop control**
  <br>"Construct nested loops and combined control structures" (2.2.4); "Control loop execution using break, continue, and pass" (2.2.5).
  - 📖 Lesson: [Python Nested Loops, break, continue and pass for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-nested-loops-break-continue-pass/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: In a nested loop the inner loop runs completely for every outer pass, so the inner variable changes fastest and restarts each time.
  - Must know: Nested loops with fixed lengths run the innermost body (outer passes) × (inner passes) times; loops written one after the other add their passes instead.

### Domain 3: Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings

**Weight: 26%.** Working with collections: building, indexing, slicing, modifying, searching and sorting lists, multidimensional lists, tuples and immutability, sets of unique values, dictionaries of key-value pairs, and constructing, processing and formatting strings.

- [ ] **Lists and multidimensional lists**
  <br>"Construct lists and access their elements" (3.1.1); "Modify, search, sort, and iterate through lists" (3.1.2); "Create, access, and modify multidimensional lists" (3.1.3).
  - 📖 Lesson: [Python Lists, Slicing, List Methods and Nested Lists for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-lists-slicing-methods-and-nested-lists/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: Indexes start at 0 from the front and -1 from the back; outside 0..len-1 (or -1..-len) an index raises IndexError.
  - Must know: A slice a[start:stop:step] includes start, excludes stop, clips out-of-range bounds and never raises IndexError.
- [ ] **Tuples, sets and dictionaries**
  <br>"Construct, access, and use tuples effectively" (3.2.1); "Collect and process unique values using sets" (3.3.1); "Construct, modify, and process dictionary data" (3.4.1).
  - 📖 Lesson: [Python Tuples, Sets and Dictionaries for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-tuples-sets-and-dictionaries/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: The comma makes a tuple: (9.5,) and 9.5, are one-element tuples, a single value in brackets is just that value, () is the empty tuple, and tuple("cat") splits a string into ('c', 'a', 't').
  - Must know: Tuples index and slice like lists; a slice returns a new tuple, a single index out of range raises IndexError, and slice bounds past the end are clipped.
- [ ] **Strings: construction, processing and formatting**
  <br>"Construct strings and access their contents" (3.5.1); "Process and transform strings" (3.5.2); "Format values as strings" (3.5.3).
  - 📖 Lesson: [Python Strings: Slicing, Methods and Formatting for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-strings-slicing-methods-and-formatting/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: Single, double and triple quotes all make ordinary strings; only triple-quoted literals can span lines, and each typed line break is stored as one \n character.
  - Must know: An escape sequence such as \n, \t, \\, \' or \" is typed as two characters but stored and counted as one; a backslash meant literally is written \\.

### Domain 4: Functions and Exceptions

**Weight: 20%.** Writing reusable code and handling errors: defining and calling functions, return values and None, parameters, positional, keyword and default arguments, *args and **kwargs, local and global scope, common built-in exceptions, and try and except.

- [ ] **Defining functions and returning values**
  <br>"Define and invoke user-defined functions" (4.1.1); "Return values from functions" (4.1.2).
  - 📖 Lesson: [Python Functions: def, Calls and return Values for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-functions-def-return-values/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: A def header needs four parts: def, a valid name, parentheses (possibly empty) and a colon; the body is the indented block below it and must hold at least one statement (pass if nothing else).
  - Must know: Function names follow identifier rules: letters, digits and underscores, not starting with a digit, and not a keyword. Names are case-sensitive, so Pass is a valid name but pass is not.
- [ ] **Parameters, arguments and scope**
  <br>"Define parameters and pass arguments to functions" (4.1.3); "Accept variable numbers of arguments" (4.1.4); "Manage variable scope" (4.1.5).
  - 📖 Lesson: [Python Parameters, Arguments, *args, **kwargs and Scope for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-function-parameters-arguments-scope/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: Parameters are the names in the def header; arguments are the values in the call. An argument can be any expression, and only its value is passed, not its name.
  - Must know: Positional arguments fill parameters in order; keyword arguments (name=value) fill them by name, in any order. Positional arguments must come first, or the file is a SyntaxError.
- [ ] **Exceptions and try-except**
  <br>"Explain and recognize basic Python exceptions" (4.2.1); "Handle runtime exceptions with try and except" (4.2.2).
  - 📖 Lesson: [Python Exceptions and try-except for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-exceptions-and-try-except/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: An exception is raised at run time when a statement cannot be carried out; unhandled, it stops the program at that line, earlier output and values stay, and no later line runs.
  - Must know: A SyntaxError is reported before any line runs and cannot be handled with try; runtime exceptions such as NameError appear only when the failing line is reached.

### Domain 5: File Handling and Module Imports

**Weight: 14%.** Files and the standard library: opening, reading, writing and appending text files with the with statement, reading and writing CSV data with the csv module, importing modules, and using math (ceil, floor, trunc, sqrt) and random (random, seed, choice, sample).

- [ ] **Text files and CSV files**
  <br>"Work with text files" (5.1.1); "Work with CSV files" (5.1.2).
  - 📖 Lesson: [Python File Handling: Text Files and CSV Files for PCEP-30-03](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-file-handling-text-and-csv-files/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: open(name) with no mode means "r": read only, and FileNotFoundError if the file is missing.
  - Must know: "w" empties an existing file the moment it opens (every time it opens, even in a loop); "a" keeps the content and writes at the end. Both create a missing file.
- [ ] **Importing modules: math and random**
  <br>"Import and use modules" (5.2.1); "Perform mathematical evaluations using the math module" (5.2.2); "Generate and select pseudorandom values using the random module" (5.2.3).
  - 📖 Lesson: [Python Modules for PCEP-30-03: import, math and random](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/python-import-math-and-random-modules/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
  - Must know: Importing a module reuses existing, tested code and keeps programs shorter; standard modules such as math and random come with Python and need no download.
  - Must know: import math creates only the name math, so functions are called as math.sqrt(); from math import sqrt creates only sqrt, so math.sqrt() then raises NameError.

## How to study for PCEP-30-03

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [PCEP-30-03 revision notes](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide), free with an account.
2. **Practice straight after reading.** Answer [PCEP-30-03 practice questions](https://www.savemycert.com/practice/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [PCEP-30-03 mock exam](https://www.savemycert.com/mocks/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [PCEP-30-03 cheat sheet](https://www.savemycert.com/cheat-sheet/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked PCEP-30-03 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Python Institute PCEP-30-03 exam syllabus](https://pythoninstitute.org/pcep-exam-syllabus): the official source (OpenEDG Python Institute)
- [PCEP-30-03 certification overview](https://www.savemycert.com/certifications/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide)
- [PCEP-30-03 revision notes](https://www.savemycert.com/revision/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide): every lesson, free with an account
- [PCEP-30-03 practice questions](https://www.savemycert.com/practice/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide): with an explanation on every option
- [PCEP-30-03 mock exams](https://www.savemycert.com/mocks/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [PCEP-30-03 cheat sheet](https://www.savemycert.com/cheat-sheet/pcep-certified-entry-level-python-programmer/?utm_source=github&utm_medium=readme&utm_campaign=pcep-30-03-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by OpenEDG Python Institute. PCEP – Certified Entry-Level Python Programmer and PCEP-30-03 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
