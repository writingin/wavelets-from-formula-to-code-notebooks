# Wavelets: From Formula to Code – notebooks

**Arkadiusz Liber**

- Book page: <https://writingin.com/en/books/wavelets-from-formula-to-code/>
- Source code guide: <https://writingin.com/en/books/wavelets-from-formula-to-code/code/>
- Interactive experiments: <https://writingin.com/en/playground/wavelets/>

Jupyter notebooks for the book *Wavelets: From Formula to Code* (2026, ISBN 978-83-981200-1-2). There is one notebook per chapter, and each contains:

- all the programs from the chapter text, in the same order and with the same numbers as in the book,
- the exercises with solutions (together with the helper functions the solutions use).

The notebooks are saved with their outputs, so they can be read directly on the repository page without running anything.

## Chapters

| No. | Notebook | Google Colab |
|---:|---|---|
| 1 | [Introduction](chapter-01.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-01.ipynb) |
| 2 | [Signals and wavelets as vectors](chapter-02.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-02.ipynb) |
| 3 | [Hilbert spaces, projections, and approximations](chapter-03.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-03.ipynb) |
| 4 | [Spectral analysis](chapter-04.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-04.ipynb) |
| 5 | [Spectral analysis with wavelet expansions](chapter-05.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-05.ipynb) |
| 6 | [Wavelet analysis as a filtering process](chapter-06.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-06.ipynb) |
| 7 | [The basics of wavelet analysis](chapter-07.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-07.ipynb) |
| 8 | [Multiresolution wavelet analysis](chapter-08.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-08.ipynb) |
| 9 | [Wavelets](chapter-09.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-09.ipynb) |
| 10 | [Two-dimensional approximation and transforms](chapter-10.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-10.ipynb) |
| 11 | [Choosing and combining wavelets in practice](chapter-11.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-11.ipynb) |
| 12 | [Preparing data for spectral analysis](chapter-12.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-12.ipynb) |
| 13 | [A sharper time–frequency picture](chapter-13.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-13.ipynb) |
| 14 | [Wavelets on graphs, on the sphere, and in any direction](chapter-14.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-14.ipynb) |
| 15 | [Wavelets, neural networks, and language models (LLMs)](chapter-15.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/writingin/wavelets-from-formula-to-code-notebooks/blob/main/chapter-15.ipynb) |

## Running the notebooks

**Google Colab.** Click *Open in Colab* next to a chapter and run the cells in order (*Run all*). The first cell installs PyWavelets, and the data files are downloaded from this repository when they are needed.

**Locally.** You need Python 3 (the notebooks were checked with version 3.13).

```
git clone https://github.com/writingin/wavelets-from-formula-to-code-notebooks.git
cd wavelets-from-formula-to-code-notebooks
pip install -r requirements.txt
jupyter lab
```

Run the notebooks from the root folder of the repository, because the data are read from the relative path `data/`.

The examples use only NumPy, SciPy, SymPy, Matplotlib, and PyWavelets.

## Data

| File | Chapters | Contents |
|---|---|---|
| `data/sdo-20240115.npz` | 10, 11, 14, 15 | Cutouts from images of the Sun taken by the Solar Dynamics Observatory (AIA and HMI instruments) on January 15, 2024. Courtesy of NASA/SDO and the AIA, EVE, and HMI science teams. |
| `data/darwin.txt` | 15 | An excerpt from Charles Darwin, *On the Origin of Species by Means of Natural Selection*, London: John Murray, 1859 (the Introduction and Chapters I–IV; public domain; transcript of the Smithsonian Libraries copy, Internet Archive). The text is reduced to lower case and 29 symbols: the letters a–z, the space, the comma, and the full stop. |

The data are used for educational purposes only.

## License

- **Code** in the code cells of the notebooks: MIT License (file `LICENSE`).
- **Descriptions** (text cells, the wording of the exercises, this file): all rights reserved.
- Details, including the data credits: file `NOTICE.md`.

## Version

1.0.0 – matches the first edition of the book (2026).

© 2026 Arkadiusz Liber
