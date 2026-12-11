# ANTLR4 parser for Python 2.7.18 &nbsp; [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

### About files:
 - PythonParser.g4
   is the ANTLR4 parser grammar that based on the last official [Python 2 grammar](https://docs.python.org/2.7/reference/grammar.html)

  - PythonLexerBase:
    - handles the Python indentations
    - and manage many other things
   
### Recent changes:
- added Dart port
- removed the check for inconsistent use of tabs and spaces in indentation in PythonLexerBase class
- added support for allipsis
- added support for `__future__` import statement
  After the following statement, "print" is tokenized as NAME rather than PRINT, allowing it to be parsed as a function call:
```python
from __future__ import print_function
print("Hello", end="!")  # This is a function call, not a print statement.
```

### Tokenization Compatibility:
The lexer was tested against the complete source code of the [Python 2.7 Standard Lib](https://github.com/certik/python-2.7/tree/master/Lib) directory. After some conversion, the token text list generated from all source files was compared with the token text list produced by Python's tokenizer ([tokenize.py](https://github.com/certik/python-2.7/blob/master/Lib/tokenize.py)).
The two lists matched 100%. Naturally, this does not rule out the possibility that the lexer may still contain bugs.

### Limitations:
This lexer/parser is not intended to detect and report all syntax errors in the Python source code being analyzed.
The lexer and parser handle erroneous input only to the extent necessary for parsing. Therefore, when processing syntactically invalid source code, the lexer/parser does not guarantee that all errors will be detected or reported.
For reliable analysis, it is recommended to verify before running the lexer/parser that the source code conforms to the Python language rules, for example by using the appropriate version of the Python interpreter.


### Related links:
[ANTLR 4](https://www.antlr.org/)

[ANTLR4-tools](https://github.com/antlr/antlr4/blob/master/doc/getting-started.md#getting-started-the-easy-way-using-antlr4-tools)

[ANTLR 4 Documentation](https://github.com/antlr/antlr4/tree/master/doc)

[ANTLR 4 Runtime API](https://www.antlr.org/api/Java/)

[Python 2.7 Lexical Analysis](https://docs.python.org/2.7/reference/lexical_analysis.html)

[ANTLR4 parser for Python 3.8](https://github.com/RobEin/ANTLR4-parser-for-Python-3.8)

[ANTLR4 Python parser based on the official PEG grammar](https://github.com/RobEin/ANTLR4-Python-parser-by-PEG)
