Welcome to the Python-Notes wiki!

#These are ways to import data using pandas

Step 1: read the file
pd.read_csv() for csv files
pd.read_excel() for excel files
pd.read_html() for html files
pd.read(json() for json files

Step 2: Create dataframe

dataframe = pd.read_csv(filepath)

Step 3: Use a loop to append multiple dataframes

filenames = ['sales-jan-2015.csv','sales-feb-2015.csv]
dataframes = []
for f in filenames:
   dataframes.append(pd.read_csv(f))
