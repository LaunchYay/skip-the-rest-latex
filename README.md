# skiptherest

Shows what online software costs a team, in a budget, a proposal or a
comparison written with LaTeX. Each price comes with the page of the maker
that shows it and the day it was seen there.

```latex
\usepackage{skiptherest}
...
\begin{softwarecosts}[people=10]
  \tool{Calendly}
  \tool{Clockify}
  \tool[people=2]{Help Scout}
  \tool[amount=12]{Our own wiki}
\end{softwarecosts}
```

`\SoftwareCostNote[people=10]{Calendly}` gives one price in a sentence, with
its source in a footnote.

The data is one dated file, `skiptherest-team-costs-2026-12.csv`: 184 tools
for teams of 1, 5, 10, 25 and 50 people, prices read between 24 and 29
December 2026. It doesn't change behind your back: a document that you
compile next year gives the same sums, and its reader sees how old they are.
The prices of today are at <https://skiptherest.com/guides/free-plans>.

All commands are in `skiptherest-doc.pdf`.

## What it needs

LaTeX of June 2022 or newer, with pdfLaTeX, LuaLaTeX or XeLaTeX, and the
packages array, booktabs, tabularx and url. With hyperref loaded the sources
can be clicked. It doesn't go online.

## License

Copyright 2026 Skip The Rest, <https://skiptherest.com>.

This work may be distributed and/or modified under the conditions of the
LaTeX Project Public License, version 1.3c or later:
<https://www.latex-project.org/lppl.txt>. It has the LPPL maintenance status
"maintained", and its Current Maintainer is Skip The Rest.

The data in `skiptherest-team-costs-2026-12.csv` is under CC BY 4.0,
<https://creativecommons.org/licenses/by/4.0/>: name Skip The Rest when you
use it. The line under the table does that.

An AI agent helped to write this package.
