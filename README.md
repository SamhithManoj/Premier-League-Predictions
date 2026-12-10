# Predicting Premier League Match Outcomes Using Machine Learning

## 1. Software Requirements

The following software and Python libraries are required:

- Python 3
- Jupyter Notebook in Codebench or Visual Studio Code with the Jupyter extension
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SQLite3

SQLite3 is included in the Python standard library and does not require separate installation.

If the required external libraries are not already installed, run:

`pip install pandas matplotlib seaborn scikit-learn notebook`

## 2. Project Structure

- `Project/PLPredictions.ipynb` - Complete project implementation.
- `Project/data/` - Original seasonal datasets, SQLite database, and generated CSV files.
- `README.md` - Project documentation and execution instructions.

The data folder contains the following original datasets:

- season-1617.csv
- season-1718.csv
- season-1819.csv
- season-1920.csv
- season-2021.csv
- season-2122.csv
- season-2223.csv
- season-2324.csv
- season-2425.csv
- season-2526.csv

## 3. Execution Instructions

### Primary Method — CodeBench

1. Open the submitted project in CodeBench.
2. Ensure that the notebook and data folder are maintained in their original directory structure.
3. Open `PLPredictions.ipynb` found inside the Project folder.
4. Ensure the required Python libraries are available in the environment. All necessary library imports are included in the notebook.
5. Restart the kernel and select Run All to execute every cell sequentially. (Note: Historical feature calculations and model experimentation may take longer to execute than other sections of the notebook). The notebook should be executed from the Project/ directory so that relative paths to the data folder resolve correctly.

The SQLite database and generated CSV files are automatically created through notebook execution. No separate database configuration or authentication credentials are required.

### Alternative Method — Visual Studio Code

1. Download and extract the project folder.
2. Open the Project/ folder in Visual Studio Code.
3. Ensure Python and the Jupyter extension are installed.
4. Install the required libraries using:

   `pip install pandas matplotlib seaborn scikit-learn notebook`

5. Open `PLPredictions.ipynb` and select the appropriate Python kernel.
6. Restart the kernel and select Run All.

Maintain the original project directory structure to ensure that relative file paths resolve correctly.

## 4. Database Setup and Access

The project uses a local SQLite database stored at Project/data/PL.db (data/PL.db relative to the notebook's working directory). The database consists of three related tables: teams, matches, and match_statistics.

The SQLite database and generated CSV files are automatically created through notebook execution. The database is accessed using Python's sqlite3 module and SQL queries.

No separate database server, configuration, or authentication credentials are required.