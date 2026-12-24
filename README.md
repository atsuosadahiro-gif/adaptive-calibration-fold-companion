# Adaptive calibration at a fold: Sharp constants for shared and varying input errors

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Companion v1.0.0

[Read the preprint on Hexagon](https://hexagonmath.org/2612.06849v1). The file main.tex is the submitted v1 source.  Run `pdflatex -no-shell-escape main.tex` three times with a current TeX Live installation to resolve references.

## Verify the archive

Run `sha256sum -c SHA256SUMS` from the extracted directory before making changes. The original Hexagon upload ZIP had SHA-256 `1b46adbd584eb761f4f25dbc85edd0d20aa31fb2dac3664801ef279145f634a7`. This companion includes additional materials and has a different digest.

Use Bash and CPython 3.12 with assertions enabled. Create a virtual environment and run `python -m pip install -r requirements.txt` inside it. The calculations run offline.

## Reproduce the bounds

The v1 source combines the article and its technical supplement. The code and numerical data come from the P2 RC1 reproduction archive. Historical TeX files under certificates/ are regression inputs, not the current manuscript.

Use a fresh working copy because the checks regenerate tables.

- Run `python check_main.py` for the quadratic example and rational bounds.
- Run `bash reproduce.sh` for the main checks, both partitions of the application and a SHA-256 comparison of 165 CSV files. The comparison covers stored inputs as well as regenerated results.
- Run `bash reproduce.sh extended` to include stages 20–46 and the integration audit. See logs/ for the outputs. Both partitions share some inputs and code.
- To regenerate earlier panels separately, enter certificates/ in a disposable copy and run `bash replay19.sh`, `python check34.py --full` and `python check35.py --full` before returning to the root for the extended run. These expensive steps are outside the standard replay.

The replay uses stored panel inputs. See the technical supplement for the analytical assumptions. Platform-dependent numeric formatting may affect byte comparisons.

## Scope and credit

These finite checks do not independently verify the general proofs. ChatGPT contributed substantially to the manuscript, mathematical arguments and checks. See the paper for the author's disclosure.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Give credit, link the license and indicate changes.
