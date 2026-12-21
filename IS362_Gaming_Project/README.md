# What Makes a Video Game Successful?
### IS 362 Final Project — Alyssa Ellis

I explore whether video game review scores, genres, and gaming platforms are associated with historical global software sales. The main notebook contains the code, graphs, statistical results, discussion, and conclusion.

## Files

```
IS362_Gaming_Project/
├── gaming_analysis.ipynb        # Main Jupyter Notebook; results and figures included
├── data/
│   ├── video_games.csv          # Historical video game sales and reviews (CSV)
│   └── console_sales_table.html # Saved web table of console hardware sales (HTML)
├── requirements.txt
├── README.md
└── presentation_script.md       # 3–5 minute speaking guide
```

## Reproduce the analysis

1. Download and extract this project (or clone the repository). Keep the notebook and the `data` folder together.
2. Open a terminal in the project folder. Use Python 3.11 or newer. In a virtual environment, install the dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
3. Start JupyterLab from the same directory:
   ```bash
   jupyter lab
   ```
4. Open `gaming_analysis.ipynb`, select the Python kernel, and choose **Kernel > Restart Kernel and Run All Cells**.

If you already have Jupyter and the required packages, you can skip installation. The data files are bundled; no API credentials or internet access are needed after installation.

## Data sources and attribution

1. **Video Game Sales with Ratings** — Rush Kirubi, Kaggle. Historical dataset dated December 22, 2016, containing game-platform release records, sales in millions of copies, scores, and other information. Sales originate from VGChartz and game ratings from Metacritic as described by the dataset publisher.
   - Dataset page: https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings
   - Exact CSV mirror downloaded: https://github.com/ChristopherSJames/Video-Game-Releases-DEC-2016/blob/master/Video_Games_Sales_as_at_22_Dec_2016.csv
   - Raw source: https://raw.githubusercontent.com/ChristopherSJames/Video-Game-Releases-DEC-2016/master/Video_Games_Sales_as_at_22_Dec_2016.csv
   - Retrieved December 20, 2026; 16,719 records before cleaning. The bundled copy is the original 16-column CSV.

2. **List of best-selling game consoles** — Wikipedia contributors. Source webpage: https://en.wikipedia.org/wiki/List_of_best-selling_game_consoles
   - Retrieved December 20, 2026; the first original HTML table (59 rows) was extracted and kept in `data/console_sales_table.html`. It includes platform names, types, manufacturers, release dates, and lifetime hardware sales, among other fields. The table snapshot was extracted from the downloaded HTML via lxml and is parsed in the notebook with `pandas.read_html()`.
   - Wikipedia content is attributed to its contributors (CC BY-SA 4.0: https://creativecommons.org/licenses/by-sa/4.0/). The source table is retained with its markup and source links, where present.
   - Lifetime hardware sales reflect the snapshot date and are not necessarily historical installed bases during the software dataset's time span.

These source files are provided for the educational analysis, not authored by me. The analysis uses its own cleaning, transformations, joins, graphs, and statistical workflow. The two saved snapshots are included to avoid changes in online data affecting the results.

## Assignment checklist

| Requirement | Where addressed |
| --- | --- |
| Motivation and questions | Notebook Section 1 |
| Two distinct source types: flat CSV and scraped HTML web table | Sections 1, 2 and 6; bundled raw data |
| Reproducible workflow | All sections; local relative paths |
| Transformation | Section 3: numeric scores and scale conversion, log sales; Section 6: numeric hardware units |
| Grouping / aggregation | Sections 4–6: score bands, genres, and platforms |
| Statistical analysis | Section 4: Spearman correlations and p-values; Section 6: exploratory console correlation |
| Visual descriptive / validation graphic | Section 3: sales distribution and rating coverage |
| Graphics supporting conclusions | Sections 4–6: grouped bars, genre ranking, console scatterplot |
| Additional feature | Section 5: ranking with pandas rank; Section 4: Spearman rank correlation |
| Challenge and solution | Sections 3, 6, 7 |
| 3–5 minute presentation | presentation_script.md |

## Important before submission

- Open the notebook yourself and rerun all cells in order. The code cells were tested sequentially using IPython, and the saved notebook includes captured output. The build environment could not start a separate Jupyter kernel because its local socket connections were restricted.
- Confirm that the ranking function or Spearman correlation is a feature your class did not cover (the assignment requires something new).
- Understand what each code section does and be prepared to explain it. The conclusions are based on historical observational data—not a causal model.
- Confirm your course's actual deadline and submission instructions. The assignment sheet's example dates may not correspond to the current semester.

## Submit the project on GitHub

1. Extract the ZIP on your computer.
2. On GitHub, create a new repository named `IS362_FinalProject` (separate from IS 211). If the instructor must access it without an invitation, use a public repository; otherwise follow the instructor's access instructions.
3. Open the new repository and choose **Add file > Upload files** (or the upload link in an empty repository).
4. Drag the contents of the extracted project folder into the upload area, including the `data` folder. Do not upload only the ZIP; GitHub must be able to display the notebook and access the actual data files. The speaking guide can stay private if your instructor only needs code and data.
5. Commit the files, then open `gaming_analysis.ipynb` on GitHub and verify the notebook's graphs appear.
6. Submit the repository's URL in Brightspace as directed by your instructor.

Review your course policy on AI assistance and disclose assistance if required.
