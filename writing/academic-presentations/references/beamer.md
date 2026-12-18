# Building a Beamer talk

Start with the venue or lab template when provided. Otherwise the [three-frame example](../assets/route-example.tex) is a complete file with a running graph, two mutually exclusive live states, and speaker notes. It uses standard Beamer, TikZ, and a widescreen canvas. Match the venue aspect ratio. In Beamer, a *frame* is a logical unit in the source. Each overlay of a frame normally becomes another PDF page.

## Compose a readable frame

- Put the explanatory question or result in `\frametitle` or the frame’s title argument. Give the largest share of space to the exhibit that answers it. For a new graph, explain what the vertices, edges, and labels mean before interpreting a highlighted path.
- Size equations, indices, diagram labels, and captions for the projected page. A nominal point size depends on the physical canvas. Evaluate how much of the displayed frame a label occupies. If material overflows, split at a reasoning step or remove secondary detail before changing font size. Beamer’s `shrink` option can conceal an unreadable frame.
- Keep a diagram’s geometry fixed through a reveal. Use vector plots or diagrams when available. Scale the lettering and line weights along with the figure. Strip unused navigation symbols if they consume space. Use a visible short citation near a borrowed figure or theorem.

## Choose overlay behavior deliberately

| Intent | Beamer construct | Consequence |
| --- | --- | --- |
| Add a line after the audience predicts it | `\uncover<2->{...}` | Reserves space before the reveal. Its covered appearance follows the theme. |
| Show content on selected pages | `\only<2>{...}` | Takes no space when absent. Neighboring content can move. |
| Replace one explanation or drawing with another | `overprint` with disjoint `\onslide` specifications | Reserves the height of the largest alternative. Choose a single coherent handout state explicitly. |
| Display literal source code | `\begin{frame}[fragile]{...}` with `verbatim` or `lstlisting` | Put `\end{frame}` on its own line for the standard fragile form. |

For a replacement like the graph in the example, `\onslide<1|handout:0>` selects the first live state and suppresses it in the handout. The second state uses `\onslide<2|handout:1>` and contains the comparison that a reader needs. Ordinary overlay specifications can all become active in handout mode. If the reader needs both states, design two labeled states or panels that remain intelligible together.

## Build and inspect

Copy the example to a working directory. These commands build the live PDF and, when wanted, a separate handout without editing the talk:

```sh
latexmk -pdf -halt-on-error -file-line-error route-example.tex
printf '%s\n' '\PassOptionsToClass{handout}{beamer}' '\input{route-example.tex}' > handout.tex
latexmk -pdf -halt-on-error -file-line-error handout.tex
```

Use a fresh directory or choose an unused name for the small wrapper. Respect an existing project’s build and engine choices. Inspect the PDF in presentation mode or render all pages. Look at the log for missing glyphs, missing assets or references, and overfull boxes. Advance the live example through four PDF pages. In the three-page handout, the middle frame should contain the final route comparison exactly once.

By default, `\note{...}` stays off the audience slides. `\setbeameroption{show notes}` adds note pages, while `show notes on second screen=right` makes a composite output for a compatible presenter setup. Build a separate speaker copy if needed. Check that the audience and circulated PDFs have the intended page dimensions and contents. If the deliverable must be a tagged accessible PDF, verify tagging and reading order with a suitable tool. CTAN lists tagged PDF as unsupported for the checked Beamer release. [CTAN package record, v3.78, August 20, 2026](https://ctan.org/pkg/beamer)

## Beamer readings

- The maintainers’ user guide gives design advice in §5 and the precise mechanics of frame options, overlays, notes, and handouts in §§8–9, 19, and 21. Section 9.5 gives the handout-safe replacement pattern. [Beamer User Guide, v3.78, August 20, 2026](https://ctan.net/macros/latex/contrib/beamer/doc/beameruserguide.pdf)
- Andrew Mertz and William Slough pair LaTeX source with its rendered output. Read §§2–3 for a first talk and §6 for overlays. Use the current manual for option semantics. [Beamer by Example, revised October 25, 2005](https://www.tug.org/pracjourn/2005-4/mertz/mertz.pdf)
