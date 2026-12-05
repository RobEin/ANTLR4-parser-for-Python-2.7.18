# Dec. 02, 2026
- Added support for ellipsis

# Aug. 08, 2026
- Added support for `from __future__ import print_function` statement to tokenize "print" keyword as NAME rather than PRINT, allowing it to be parsed as a function call

# Sep. 05, 2024
- Line continuation for string literals (backslash followed by a newline) is no longer resolved.  
  (backslash+newline is no longer removed from string literals)
