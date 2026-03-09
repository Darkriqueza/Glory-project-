import pandas as pd
import numpy as np

# Load the dataset (Excel file)
data = pd.read_excel("Exporters-of-Crude-Petroleum-2020-Click-to-Select-a-Country.xlsx")

# Extract Trade Value column
trade = data["Trade Value"]

# Statistical calculations
mean_value = trade.mean()
std_value = trade.std()
min_value = trade.min()
max_value = trade.max()

# Range calculation
data_range = max_value - min_value

# Print results
print("Mean:", mean_value)
print("Standard Deviation:", std_value)
print("Minimum:", min_value)
print("Maximum:", max_value)
print("Range:", data_range)