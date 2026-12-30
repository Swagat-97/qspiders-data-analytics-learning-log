
# Python - QSpiders Learning Log

Daily record of what I learn in the Python module: topics covered, mistakes I made in my notes, and the corrected versions. Revision PDFs are in the notes folder.

## Progress

| Day | Date | Topic |
|-----|------|-------|
| 8 | 22 Dec 2026 | Identifiers, data types, int |
| 7 | 21 Dec 2026 | Shared memory addresses, small integer cache |
| 6 | 19 Dec 2026 | Multiple variable creation, id(), overwriting |
| 5 | 18 Dec 2026 | Keywords, variables, memory allocation |
| 4 | 17 Dec 2026 | Keywords, Python syllabus overview |
| 3 | 16 Dec 2026 | Features of Python, static vs dynamic typing |
| 2 | 15 Dec 2026 | Translators, Python architecture, history |
| 1 | 14 Dec 2026 | Programming, types of languages |

## Daily Log

### Day 14 - 29 Dec 2026
**Topics:** lower(), swapcase(), title(), isalpha(), isdigit(), isalnum(), istitle() and edge cases

**Mistakes fixed:**
- isdigit() needs all characters to be digits
- isalnum() is True for only letters or only numbers too
- "123 Hello".istitle() is True
- title() lowercases the remaining letters

**Notes:** [PDF](notes/day-14-2026-12-29-string-methods.pdf)

### Day 13 - 28 Dec 2026
**Topics:** String memory allocation, mutable vs immutable, dir(), dunder methods, capitalize(), upper()

**Mistakes fixed:**
- Item assignment on a string raises TypeError
- dir() returns names of attributes and methods
- capitalize() also lowercases the remaining characters

**Notes:** [PDF](notes/day-13-2026-12-28-strings-methods.pdf)

### Day 12 - 26 Dec 2026
**Topics:** String indexing, positive indexing (0 to n-1), negative indexing (-1 to -n), IndexError

**Mistakes fixed:** None

**Notes:** [PDF](notes/day-12-2026-12-26-indexing.pdf)

### Day 11 - 25 Dec 2026
**Topics:** Activity class: revision of languages, translators, Python features, keywords, variables, identifiers

**Mistakes fixed:**
- Underscore is allowed in identifiers
- Spaces are not allowed anywhere in an identifier
- Assembler is the third translator
- Assembly language needs translation to machine code

**Notes:** [PDF](notes/day-11-2026-12-25-activity-revision.pdf)

### Day 10 - 24 Dec 2026
**Topics:** str data type, single, double and triple quotes, multi-line strings, newline (\n), quotes inside strings, len()

**Mistakes fixed:**
- len() is a built-in function, not only a string function
- 'It's' fails because the apostrophe closes the string (SyntaxError)
- \n counts as one character

**Notes:** [PDF](notes/day-10-2026-12-24-strings-len.pdf)

### Day 9 - 23 Dec 2026
Topics: default and non-default values, type(), float, complex, bool

**Mistakes fixed:**
- Python does not assign default values to variables, an unassigned name gives NameError
- Floats have no small-value cache, but c = a still shares the same object

**Notes:** [PDF](notes/day-09-2026-12-23-default-values-float-complex-bool.pdf)

### Day 8 - 22 Dec 2026
Topics: identifiers and their rules, data types (single and multiple valued), int

**Mistakes fixed:**
- Python has no length limit on identifiers, it is not 32 characters
- An identifier is the name of a variable, function, class or module, not only of a stored value
- A name cannot contain a space anywhere, not only at the start
- int is a whole number without a decimal point, so 10.0 is a float

**Notes:** [PDF](notes/day-08-2026-12-22-identifiers-and-datatypes.pdf)

### Day 7 - 21 Dec 2026
Topics: repeated values share an address, a, b, b = 1, 2, 3 and orphan values, small integer cache

**Mistakes fixed:**
- The 0 to 256 rule is not about 1 byte or 8 bits. Python caches the integers -5 to 256 and reuses them
- 3 in a, b, b = 1, 2, 3 is a new object, it does not reuse the address of 2
- Test the cache with int("1000"), because the same constant in one cell or file can be shared

**Notes:** [PDF](notes/day-07-2026-12-21-shared-memory-and-int-cache.pdf)

### Day 6 - 19 Dec 2026
Topics: multiple variable creation, id() function, data overwriting

**Mistakes fixed:**
- Number of variables must equal number of values, otherwise ValueError
- id() returns the object's identity (a large number), not x10 style addresses
- Overwriting is really rebinding: the name points to a new object

**Notes:** [PDF](notes/day-06-2026-12-19-multiple-variables-and-id.pdf)

### Day 5 - 18 Dec 2026
Topics: keyword list, 35 keywords, variables, print(), memory allocation (stack and heap)

**Mistakes fixed:**
- Module name is lowercase: import keyword, keyword.kwlist
- Keyword colour is an editor setting, not a Python rule
- True, False, None can be values but not variable names

**Notes:** [PDF](notes/day-05-2026-12-18-keywords-variables-memory.pdf)

### Day 4 - 17 Dec 2026
Topics: keywords, 19-topic Python syllabus overview

**Notes:** [PDF](notes/day-04-2026-12-17-keywords-and-syllabus.pdf)

### Day 3 - 16 Dec 2026
Topics: features of Python, static vs dynamic typing

**Mistakes fixed:**
- Freeware means free of cost, open source means source code is available
- The interpreter decides the type at run time, not a controller
- C printf needs a format: printf("%d", c)

**Notes:** [PDF](notes/day-03-2026-12-16-features-of-python.pdf)

### Day 2 - 15 Dec 2026
Topics: compiler vs interpreter, lexer, parser, bytecode, PVM, history of Python

**Mistakes fixed:**
- Parser checks syntax and builds the AST, it does not debug
- Lexer is a software stage, not a device
- Python first public release was 1991, not 1992

**Notes:** [PDF](notes/day-02-2026-12-15-translators-and-python-basics.pdf)

### Day 1 - 14 Dec 2026
Topics: what programming is, high level, assembly and low level languages

**Notes:** [PDF](notes/day-01-2026-12-14-programming-and-language-types.pdf)

## Full List of Corrections
All mistakes and fixes in one table: [PDF](notes/corrections.pdf)
