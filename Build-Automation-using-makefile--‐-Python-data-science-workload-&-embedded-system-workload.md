## Automation using Makefile for python data science workload

# What Is a Makefile?
A Makefile automates a series of steps — like compiling code or running a data pipeline — by checking file dependencies and executing commands only when needed.

It’s powered by a tool called make. 

#Simulated Python Data Workflow Using Makefile 

## 1. Create Folder & Files

* mkdir -p ds_project/{data,scripts,models,results}
* cd ds_project 

## 2. Create Sample CSV Dataset
Create data/raw.csv:

Name,Marks

Alice,85

Bob,72

Charlie,90



## 3. Create Python Scripts
🔹 scripts/preprocess.py

import pandas as pd
import sys=
df = pd.read_csv('data/raw.csv')

df['Marks'] = df['Marks'] + 1  # simulate "cleaning"

df.to_csv('data/clean.csv', index=False)

print("✅ Preprocessing complete.") 

🔹 scripts/train.py


import pandas as pd

import pickle

df = pd.read_csv('data/clean.csv')

avg = df['Marks'].mean()


with open('models/model.pkl', 'wb') as f:
    pickle.dump({'avg_marks': avg}, f)

print(f"✅ Model trained. Average: {avg}")