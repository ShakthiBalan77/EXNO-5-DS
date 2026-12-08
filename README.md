# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
import pandas as pd
import matplotlib.pyplot as plt
from google.colab import files

uploaded = files.upload()
filename = list(uploaded.keys())[0]
df = pd.read_csv(filename)

print(df.head())

plt.figure(figsize=(7, 4))
df['Survived'].value_counts().sort_index().plot(
    kind='bar', color=['salmon', 'green']
)
plt.xticks([0, 1], ['Not Survived', 'Survived'], rotation=0)
plt.title('Titanic Passenger Survival Count')
plt.xlabel('Survival Status')
plt.ylabel('Number of Passengers')
plt.show()

plt.figure(figsize=(7, 4))
df.groupby('Sex')['Survived'].mean().plot(
    kind='bar', color=['blue', 'purple']
)
plt.title('Survival Rate by Sex')
plt.xlabel('Gender')
plt.ylabel('Survival Rate')
plt.ylim(0, 1)
plt.show()

plt.figure(figsize=(7, 4))
df.groupby('Pclass')['Survived'].mean().plot(
    kind='bar', color='orange'
)
plt.title('Survival Rate by Passenger Class')
plt.xlabel('Passenger Class')
plt.ylabel('Survival Rate')
plt.ylim(0, 1)
plt.show()

plt.figure(figsize=(7, 4))
df['Age'].dropna().plot(
    kind='hist', bins=20, color='skyblue', edgecolor='black'
)
plt.title('Age Distribution of Passengers')
plt.xlabel('Age')
plt.ylabel('Frequency')
plt.show()

print("Data Visualization Completed Successfully")
```

<img width="782" height="495" alt="image" src="https://github.com/user-attachments/assets/dc6d44bd-2c7d-4667-a4fd-78a7861afdc9" />

<img width="767" height="527" alt="image" src="https://github.com/user-attachments/assets/b2d71628-c81c-4186-a5b8-b5416aa9c833" />

<img width="752" height="480" alt="image" src="https://github.com/user-attachments/assets/d6a80ce1-ea12-48e7-aac6-0f5c4b36e58f" />

<img width="772" height="515" alt="image" src="https://github.com/user-attachments/assets/0aec1b85-fe95-436b-aaf7-ca519052f6bc" />


# Result:
Thus, data visualization was successfully performed on the Titanic dataset using Matplotlib. Various graphs were plotted to identify passenger survival patterns, gender-based survival, passenger class, and age distribution.


# Summary:

<img width="925" height="415" alt="image" src="https://github.com/user-attachments/assets/d94eedf3-0b0a-485b-a1ac-80688df2477e" />

Data visualization was successfully performed on the Titanic dataset using the Matplotlib Python library. Various graphical techniques were used to analyze passenger survival patterns, gender-based survival rates, passenger-class survival rates, and age distribution.

The dataset contained 891 passengers, of whom 342 survived and 549 did not survive. The overall survival rate was approximately 38.38%. The analysis showed that female passengers had a significantly higher survival rate than male passengers. Similarly, first-class passengers had the highest survival rate, followed by second-class and third-class passengers.

The age distribution histogram indicated that most passengers were between 20 and 40 years of age. Bar charts and histograms helped represent the data clearly, making it easier to identify patterns, compare categories, and understand relationships between different passenger attributes.

Thus, Matplotlib proved to be an effective visualization tool for exploring and interpreting the Titanic dataset. Data visualization simplified the analysis and presented meaningful information in an understandable graphical format.
