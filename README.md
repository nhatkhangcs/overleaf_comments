# sidecomments — see review comments in the PDF

A tiny LaTeX package that puts review comments **in boxes on both sides of the
page, with arrows pointing at the commented phrase, figure, table or
equation**. Nobody has to open the Overleaf comment panel: compile, and the
comments are in the PDF.

Note that the page is made wider, so the venue's layout (line numbers, rulers, columns,
page breaks) is left as it is. One option switches everything off for
submission.

| ARR (ACL) | ICLR | CVPR | AAAI |
|---|---|---|---|
| ![ARR](docs/arr.png) | ![ICLR](docs/iclr.png) | ![CVPR](docs/cvpr.png) | ![AAAI](docs/aaai.png) |

Journals work the same way. Computational Linguistics (`clv2025.cls`), with
its small 6.75 × 10 in page and odd/even layout:

![Computational Linguistics](docs/cl.png)

Highlights follow the text wherever it goes: across lines, from one column
into the next, onto the next page (below any full-width figure there), and
into tables shrunk with `\resizebox`:

![Highlights across a column break, a page break, and in a resized table](docs/spanning.png)

Tested with the official templates: ACL/ARR `acl.sty` (review mode), ICLR 2027,
the CVPR author kit (review mode), AAAI-27, and the Computational Linguistics
journal class `clv2025.cls` (regular articles, and the two-column `brief` and
`pubrec` formats). It works with any other class
too (NeurIPS, ICML, IEEE, plain `article`), on pdfLaTeX, XeLaTeX and LuaLaTeX.

## Quick start

1. Copy `sidecomments.sty` next to your `main.tex` (on Overleaf: *Upload*).
2. In the preamble, **after** the template's style package:

   ```latex
   \usepackage{sidecomments}
   \screviewer{KV}{Khang}{blue}             % defines \KV, \KVnote, \KVbox
   \screviewer{AB}{Reviewer 2}{red!80!black} % one line per person
   ```

3. Comment:

   ```latex
   We propose \KV{a simple calibration method}{Name it, and cite the closest work.}.

   This needs one extra pass.\ABnote{Missing citation here.}

   \begin{figure}[t]\centering
     \ABbox{\includegraphics[width=.9\linewidth]{plot}}{Axis labels are too small.}
     \caption{...}
   \end{figure}

   \begin{table}[t]\centering
     \KVbox{\begin{tabular}{lcc} ... \end{tabular}}{Add standard deviations.}
   \end{table}

   \begin{equation}
     \KVbox{$\displaystyle L = \sum_i \ell_i$}{Define $\ell_i$.}
   \end{equation}
   ```

4. Compile **twice** (Overleaf and `latexmk` do this automatically). Arrow
   positions come from the previous run.

5. Before submitting: `\usepackage[final]{sidecomments}`. The comments disappear,
   the page returns to its original size, and the commented text stays.

## Commands

For each `\screviewer{XY}{Name}{color}`:

| Command | Use it for |
|---|---|
| `\XY[opts]{phrase}{comment}` | Highlights the phrase and points at it. The phrase may run over several lines, columns or pages |
| `\XYnote[opts]{comment}` | Marks the current position with a caret ("insert something here") |
| `\XYbox[opts]{content}{comment}` | Puts a dashed frame around a figure, table, equation or any box |

Generic forms that don't need `\screviewer`: `\sccomment`, `\scnote`, `\scbox`.
They take the same arguments, plus `reviewer=XY`.

Per-comment options (`opts`):

- `left` / `l`, `right` / `r`, or `side=auto`: which margin the box goes in.
  `auto` is the default. It picks the margin closer to the target, so a
  two-column paper gets left-column comments on the left and right-column
  comments on the right.
- `color=green!60!black`: override the reviewer's colour for one comment.
- `name=Reply`: override the name shown in the box header.

The comment text can hold any LaTeX: math, `\emph`, `\ref`, `\cite`, several
paragraphs.

Commenting on one number in a table works even when the table is scaled to
fit the column:

```latex
\resizebox{\linewidth}{!}{%
  \begin{tabular}{lccc}
    ...
    StreamFraudNet & \KV{0.7313}{Previously was 0.7131.} & 0.8333 & 0.6122 \\
  \end{tabular}}
```

## Package options

```latex
\usepackage[width=6cm, sides=right]{sidecomments}
```

| Option | Default | Meaning |
|---|---|---|
| `final` (or `hide`) | off | Hide all comments, keep the original page size |
| `width` | `5.5cm` | Width of each extra margin |
| `sides` | `both` | `both`, `left` or `right`; with one side, every comment goes there |
| `pad` | `0.3cm` | Space between the boxes and the edge of the extra margin |
| `gap` | `4pt` | Vertical space between stacked boxes |
| `font` | `\footnotesize\sffamily` | Font of the comment boxes |

These can also be set later in the preamble with `\scsetup{width=6cm}`.

## How it works

- At `\begin{document}` the paper is widened by `width` on each side and the
  content is moved over with `\hoffset`. Nothing inside the text area moves.
- Each comment saves the position of its target with `zref-savepos`. A
  highlighted phrase also gets an invisible mark after every space, so the
  package knows every line the phrase lands on, in whichever column and on
  whichever page. Each of those lines is highlighted; the inner ones across
  the full column width.
- `\scalebox` and `\resizebox` record where they start and by how much they
  scale, so positions measured inside them (which TeX reports unscaled) are
  mapped back to where the content really appears.
- While each page ships out, the package collects that page's comments, sorts
  them top to bottom, and stacks them per side. Boxes start level with their
  target and get pushed down (or up near the page bottom) so they never
  overlap. It then draws the boxes, the arrows (under the text) and the
  highlights with TikZ.

## Examples

`examples/<venue>/main.tex` is a short mock paper with comments on text, a
figure, a table and an equation, built on the official style files.
`examples/cl/main.tex` is a mock Computational Linguistics journal article,
with comments in the abstract, a numbered list, a quotation, an equation, a
figure, a resized table, a phrase that crosses a page break, and the
two-column reference list CL starts mid-page.
`examples/spanning/main.tex` is a plain two-column paper with a comment on a
cell of a resized table, a phrase that crosses a column break, and one that
crosses a page break (the image above).

```sh
make            # build all demos (needs latexmk)
make arr        # just one
make zips       # dist/<venue>.zip: self-contained, ready for Overleaf "Upload Project"
make clean
```

## Limitations

- The first compile shows no comments; they appear on the second run.
- Math inside a phrase (`$...$`, `\(...\)`) is fine. A phrase with a `[`
  outside math gets no word marks, so that no mark ends up inside an optional
  argument such as `[width=3cm, height=2cm]`. Within one column all its lines
  are still highlighted, but if it crosses a column or page break, only its
  first and last lines are. The box and arrow always stay on the page where
  the phrase starts.
- Positions inside `\rotatebox`, `\reflectbox` or `adjustbox` scaling are not
  corrected; comment next to such a box, or use `\XYbox` around it.
- If a page has more comments than fit in the margin height, boxes overlap
  and a warning is written to the log. Use `sides=both`, a wider `width`, or
  shorter comments.
- Comments in a `\caption` or a `\section` title are left out of the list of
  figures and the table of contents. A comment in a section title would also
  show up in running heads, so put it next to the title instead.
- The AAAI and other camera-ready checkers expect the original page size:
  always submit with `[final]`, or with the package removed.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Author

**Khang Vo**, MBZUAI ([@nhatkhangcs](https://github.com/nhatkhangcs))

Released under the [MIT License](LICENSE).

## Acknowledgement

Inspired by `labreview.sty` from the [SPOT AI Lab](https://github.com/spotai-mbzuai).
