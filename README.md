# One Line From a Houseplant That Has Given Up

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-purple.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-a-houseplant-that-7015ca22)

A small deterministic Python program for the make.fun bounty: one resigned houseplant, one line, no explanation. Running it writes that single line to `entry.txt`, creating the output directory if needed and setting the file mode to `0644`.

## Run

```bash
python3 main.py
```

By default the program writes to `/output/entry.txt`. Set `MAKEFUN_OUTPUT_DIR` to choose another output directory:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/houseplant-output python3 main.py
```

The output is UTF-8 text with no trailing newline. No input, network access, or external dependencies are required.
