import pandas as pd
import numpy as np

df = pd.read_csv("StudentsPerformance.csv")
print("First 5 Rows:")
print(df.head())

print("\n Missing Values:")
print(df.isnull().sum())
df = df.dropna()

print("\n Average Scores:")
print("Math:", df["math score"].mean())
print("Reading:", df["reading score"].mean())
print("Writing:", df["writing score"].mean())

print("\n Maximum Scores:")
print("Math:", df["math score"].max())
print("Reading:", df["reading score"].max())
print("Writing:", df["writing score"].max())

print("\n Minimum Scores:")
print("Math:", df["math score"].min())
print("Reading:", df["reading score"].min())
print("Writing:", df["writing score"].min())
