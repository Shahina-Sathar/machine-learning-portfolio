# Data Analysis

Learning the fundamentals of data analysis with NumPy, Pandas, and Matplotlib from the Zero to Mastery course. This folder contains my notes, exercises, and practice projects.

## What's in here?

- **NumPy** - Working with arrays and numerical operations
- **Pandas** - Loading data, cleaning it, and exploring it
- **Matplotlib** - Creating visualizations to see patterns in data

Each section has an introduction notebook and practice exercises to solidify the concepts.

## NumPy

Arrays and numerical computing. NumPy makes it easy to work with large collections of numbers efficiently.

- Arrays instead of lists - way faster for math
- Mathematical operations (mean, sum, std, etc.)
- Random number generation
- Linear algebra stuff

Files:
- `introduction-to-numpy.ipynb` - The basics
- `numpy-exercises.ipynb` - Practice problems

## Pandas

The go-to tool for working with data. DataFrames are basically tables (like Excel) that you can manipulate with code.

- Read and write CSV, Excel, JSON files
- Create and manipulate DataFrames
- Cleaning data (handling missing values, duplicates)
- Grouping and aggregating data
- Merging datasets

Files:
- `introduction-to-pandas.ipynb` - DataFrames, Series, core operations
- `pandas-exercises.ipynb` - Real data manipulation

## Matplotlib

Making plots and visualizations so you can actually see what's going on with your data.

- Line plots, scatter plots, bar charts
- Histograms and distributions
- Subplots and custom styling
- Annotations and labels

Files:
- `introduction-to-matplotlib.ipynb` - Different plot types
- `matplotlib-exercises.ipynb` - Visualizing real data

## Folder Layout

```
data-analysis/
├── numpy/
│   ├── introduction-to-numpy.ipynb
│   └── numpy-exercises.ipynb
├── pandas/
│   ├── introduction-to-pandas.ipynb
│   └── pandas-exercises.ipynb
├── matplotlib/
│   ├── introduction-to-matplotlib.ipynb
│   └── matplotlib-exercises.ipynb
├── data/
│   ├── car-sales.csv
│   ├── car-sales-missing-data.csv
│   ├── car-sales-missing-dropped.csv
│   ├── car-sales-changed.csv
│   └── heart-disease.csv
└── images/
    └── (saved plots and visualizations)
```

## How to Use

1. Set up your environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install -r ../requirements.txt
   ```

3. Start Jupyter:
   ```bash
   jupyter notebook
   ```

4. Go through the introduction notebooks first, then do the exercises

## Learning Order

1. NumPy basics → NumPy exercises
2. Pandas basics → Pandas exercises (use the CSVs in the data folder)
3. Matplotlib basics → Matplotlib exercises (visualize the data)

The datasets are there to practice with:
- **car-sales**: Good for getting comfortable with cleaning and grouping data
- **heart-disease**: More complex data to practice on
