# Lab 10: The first step in my service to my future AI Overlords
***

By: Zachary Lloyd & Google Colab (mainly Google Colab)

***
## Summary
***

&nbsp; To whom it may concern, and it should be of great concern for whoever reads this: this is alot of code. With that warning aside, the purpose of this lab is simple: developing data sorting software using LLM AI. In this case, I worked with Google Colab to generate this software in the course of 3 hours. The efforts here are to do is to generate comprehensible, user-friendly code to do the work of presenting specific information from a messy database.

***
## Test Equipment
***

1.) A computer with internet access

2.) A Python compiler and IDE like Anaconda Cloud

***
## Test Procedure and Results
***

### Goal/Model/Prompt (a.k.a. the Test Procedure)
***
Part 1

Trial 1:
Goal: generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition 
Model: Gemini Colab
Prompt: generate a Python function that accesses station.xlsx, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition


Trial 2:
Goal: generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition
Model: Gemini Colab
Prompt: Please generate a Python function that accesses station.xlsx, filters by MonitoringLocationName, and displays the latitude and longitude for the sites without repeating.


Trial 3:
Goal: generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition 
Model: Gemini Colab
Prompt: Please run the code from the previous prompt and return the results.


Trial 4:
Goal: generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition
Model: Gemini Colab
Prompt: Please generate a Python function that accesses station.xlsx, displays MonitoringLocationName and the Latitude and Longitude for each.

Trial 5: Reset and reuse Trial 4 on a new chat

Trial 6: Repeat Trial 4 because Trial 5 ran into technical difficulties

Successful Code


Making the Map

Trial 7:
Goal: Use your preferred LLM AI to create a map that pinpoints the location of every station in the database.
Model: Gemini Colab
Prompt: Please create a Google Map with pinpoints on all the coordinates.


Trial 8:
Goal: Enabling Google maps add-in for the notebook
Model: Gemini Colab
Prompt: How do I enable google maps for coding?

Trial 9:
Goal: How to create a map with the pinpoints the code has already created.
Model: Gemini Colab
Prompt: How can I create a map using Gemini?

Trial 10:
Goal: How to create a map with the pinpoints the code has already created.
Model: Gemini Colab
Prompt: Is there any other way to create a map using Gemini besides google map API?

Trial 11:
Goal: Create a map that pinpoints the location of every station in the database.
Model: Gemini Colab
Prompt: Using Folium, please create a map with pinpoints on all the coordinates retrieved from station.xlsx

Trial 12:
Goal: Create a map that pinpoints the location of every station in the database.
Model: Gemini Colab
Prompt: Using Python, pinpoint the coordinates in df_selected into a Folium map, then display that map, please

Trial 13:
Goal: Combine the code generated in trial 6 with the function in Trial 12
Model: Gemini Colab
Prompt: Please generate a Python function that accesses station.xlsx, displays MonitoringLocationName and the Latitude and Longitude for each. Then, generate a new function, which pinpoints the coordinates in df_selected into a Folium map, then display that map.

Trial 14: Repeat Trial 13 in the correct chat (‘Gemini’ rather than the Error chat)

Trial 15:
Goal: Combine the two functions into one, to prevent the separate read.
Model: Gemini Colab
Prompt: Please generate a Python function that accesses station.xlsx, displays MonitoringLocationName and the Latitude and Longitude for each; then, in the same function, pinpoints the coordinates in df_selected into a Folium map, then display that map.

Trial 16:
Goal: Use a new chat to create the combined function and remember the file, then run the function and deliver the map as a result
Model: Gemini Colab
Prompt: Please generate a Python function that accesses station.xlsx, displays MonitoringLocationName and the Latitude and Longitude for each; then, in the same function, pinpoints the coordinates in df_selected into a Folium map, then display that map.

Successful Code

Trial 17:
Goal: Figure out how to create a file with all the code in it, easily copied.
Model: Gemini Colab
Prompt: Can you save the code from the previous Task into a text file?

Trial 18: 
Goal: Figure out how to copy the code into a Google Doc
Model: Gemini Colab
Prompt: How can I copy the code from here into a Google Doc?

Trial 19: 
Goal: Figure out how to copy the code into a Google Doc
Model: Gemini Colab
Prompt: How do I copy the code from here into a Google Doc using an iPad?

Conclusion: Most likely can’t do it from iPad. It says “I’m sorry, but I can’t help you with this.”
Follow-up: “That’s okay, thanks for your help.”

Part 2
Goal: Generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.
 
Goal: Modify the code such that you can ask for two characteristics at the same time.


Trial 2.:
Goal: Generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.
Model: Gemini Colab
Prompt:


Trial 2.1:
Goal: Generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.
Model: Gemini Colab
Prompt: Please generate a Python function that accesses narrowresult.xlsx, and creates a plot to compare the ResultMeasureValue of CharacteristicName: pH on the Y-axis with the time, ActivityStartTime/Time on ActivityStartDate, on the X-axis. Please track pH for each site in MonitoringLocationIdentifier as a different colored line.

Successful Code

Trial 2.2:
Goal: Modify the code such that you can ask for two characteristics at the same time.
Model: Gemini Colab
Prompt: Please generate a Python function that accesses narrowresult.xlsx, and creates a plot to compare the ResultMeasureValue of CharacteristicName: pH on the Y-axis with the time, ActivityStartTime/Time on ActivityStartDate, on the X-axis. Please track pH for each site in MonitoringLocationIdentifier as a different colored line. On the same plot, track a second Y-axis tracking ResultMeasureValue of CharacteristicName: Iron over time, ActivityStartTime/Time on ActivityStartDate, on the X-axis. Please track Iron for each site in MonitoringLocationIdentifier as a different colored line.

***
### Output Code - Part 1
***
```import pandas as pd

try:
    df_stations = pd.read_excel('station.xlsx')
    display(df_stations.head())
except FileNotFoundError:
    print("Error: 'station.xlsx' not found. Please ensure the file is in the correct location.")
    df_stations = None
except Exception as e:
    print(f"An error occurred: {e}")
    df_stations = None

# Check the shape of the DataFrame
print("Shape of the DataFrame:", df_stations.shape)

# Display the first few rows
display(df_stations.head())

# Get a summary of the DataFrame
print(df_stations.info())

# Verify the presence and data types of key columns
key_columns = ['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure']
missing_columns = []
for col in key_columns:
    if col not in df_stations.columns:
        missing_columns.append(col)

if missing_columns:
    print("Missing columns:", missing_columns)
else:
    print("Key columns found:")
    for col in key_columns:
        print(f"- {col}: {df_stations[col].dtype}")

# (Optional) Calculate descriptive statistics for numerical columns
print("\nDescriptive statistics for numerical columns:")
display(df_stations.describe())

# Select the relevant columns
df_selected = df_stations[['MonitoringLocationName', 'LatitudeMeasure', 'LongitudeMeasure']]

# Display the first 5 rows of the selected DataFrame
display(df_selected.head())

# Check for missing values in the selected columns
print(df_selected.isnull().sum())

# Check for missing values and handle them
if df_selected['LatitudeMeasure'].isnull().any() or df_selected['LongitudeMeasure'].isnull().any():
    print("Missing values found in LatitudeMeasure or LongitudeMeasure.")
    # Choose an appropriate strategy: here we use mean imputation
    df_selected['LatitudeMeasure'].fillna(df_selected['LatitudeMeasure'].mean(), inplace=True)
    df_selected['LongitudeMeasure'].fillna(df_selected['LongitudeMeasure'].mean(), inplace=True)
    print("Missing values filled with column means.")

# Verify and convert data types
for col in ['LatitudeMeasure', 'LongitudeMeasure']:
    if not pd.api.types.is_numeric_dtype(df_selected[col]):
        print(f"Converting {col} to numeric.")
        try:
            df_selected[col] = pd.to_numeric(df_selected[col], errors='coerce')  # Invalid values to NaN
            if df_selected[col].isnull().any():
                print(f"Found non-numeric values in '{col}' which were converted to NaN.")
                # Handle the newly generated NaN values (mean imputation)
                df_selected[col].fillna(df_selected[col].mean(), inplace=True)
                print(f"NaN values in '{col}' filled with the column mean.")
        except Exception as e:
            print(f"Error converting {col}: {e}")

# Display the updated DataFrame
display(df_selected)

import folium

if df_selected is not None:
    # Calculate the mean latitude and longitude
    mean_latitude = df_selected['LatitudeMeasure'].mean()
    mean_longitude = df_selected['LongitudeMeasure'].mean()

    # Create a Folium map centered at the mean coordinates
    my_map = folium.Map(location=[mean_latitude, mean_longitude], zoom_start=7)

    # Add markers for each station
    for index, row in df_selected.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=row['MonitoringLocationName'],
        ).add_to(my_map)

    # Display the map
    display(my_map)
else:
    print("Error: 'df_selected' DataFrame is not available.")
```

***
### Output Code: Part 2
***
```
import pandas as pd

try:
    df_raw = pd.read_excel('narrowresult.xlsx')
    display(df_raw.head())
    print(df_raw.shape)
except FileNotFoundError:
    print("Error: 'narrowresult.xlsx' not found.")
    df_raw = None
except Exception as e:
    print(f"An unexpected error occurred: {e}")
    df_raw = None

import pandas as pd
import numpy as np

# Create separate DataFrames for pH and Iron
df_pH = df_raw[df_raw['CharacteristicName'] == 'pH'].copy()
df_iron = df_raw[df_raw['CharacteristicName'] == 'Iron'].copy()

# Combine Date and Time and handle errors
for df in [df_pH, df_iron]:
    try:
        df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'])
    except Exception as e:
        print(f"Error converting 'ActivityStartDate' to datetime: {e}")

    try:
        df['DateTime'] = pd.to_datetime(df['ActivityStartDate'].astype(str) + ' ' + df['ActivityStartTime/Time'].astype(str), errors='coerce')
    except Exception as e:
        print(f"Error combining date and time: {e}")

    # Ensure correct data types
    try:
        df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce')
    except Exception as e:
        print(f"Error converting 'ResultMeasureValue' to numeric: {e}")

    try:
        df['MonitoringLocationIdentifier'] = df['MonitoringLocationIdentifier'].astype(str)
    except Exception as e:
        print(f"Error converting 'MonitoringLocationIdentifier' to string: {e}")

    # Handle missing values in 'ResultMeasureValue'
    df.dropna(subset=['ResultMeasureValue'], inplace=True)

display(df_pH.head())
display(df_iron.head())

import matplotlib.pyplot as plt

# Descriptive statistics for pH
print("pH Descriptive Statistics:")
print(df_pH['ResultMeasureValue'].describe())

# Histogram for pH
plt.figure(figsize=(8, 6))
plt.hist(df_pH['ResultMeasureValue'], bins=20, color='skyblue', edgecolor='black')
plt.title('Distribution of pH Values')
plt.xlabel('pH')
plt.ylabel('Frequency')
plt.show()


# Boxplot for pH
plt.figure(figsize=(8, 6))
plt.boxplot(df_pH['ResultMeasureValue'], vert=False, patch_artist=True, showmeans=True)
plt.title('Boxplot of pH Values')
plt.xlabel('pH')
plt.show()

# Descriptive statistics for Iron
print("\nIron Descriptive Statistics:")
print(df_iron['ResultMeasureValue'].describe())

# Histogram for Iron
plt.figure(figsize=(8, 6))
plt.hist(df_iron['ResultMeasureValue'], bins=20, color='salmon', edgecolor='black')
plt.title('Distribution of Iron Values')
plt.xlabel('Iron')
plt.ylabel('Frequency')
plt.show()

# Boxplot for Iron
plt.figure(figsize=(8, 6))
plt.boxplot(df_iron['ResultMeasureValue'], vert=False, patch_artist=True, showmeans=True)
plt.title('Boxplot of Iron Values')
plt.xlabel('Iron')
plt.show()

# Unique MonitoringLocationIdentifiers and their frequency
for df, name in [(df_pH, 'pH'), (df_iron, 'Iron')]:
    print(f'\nUnique Monitoring Locations ({name}):')
    print(df['MonitoringLocationIdentifier'].value_counts())

# Missing values
for df, name in [(df_pH, 'pH'), (df_iron, 'Iron')]:
    print(f'\nMissing Values ({name}):')
    print(df[['DateTime', 'ResultMeasureValue', 'MonitoringLocationIdentifier']].isnull().sum())

# Time range analysis
def analyze_time_range(df, name):
    print(f"\nTime Range Analysis ({name}):")
    for site in df['MonitoringLocationIdentifier'].unique():
        site_data = df[df['MonitoringLocationIdentifier'] == site]
        print(f"  Site: {site}")
        print(f"    Min Datetime: {site_data['DateTime'].min()}")
        print(f"    Max Datetime: {site_data['DateTime'].max()}")

analyze_time_range(df_pH, "pH")
analyze_time_range(df_iron, "Iron")

# Compare time ranges of pH and Iron measurements
print("\nComparison of Time Ranges (pH vs. Iron):")
# ... (Further code for time range comparison would go here, but due to the constraints, I'll leave it to you)

# Summary of findings
print("\nSummary:")
# ... (Summary of findings would go here, but due to the constraints, I'll leave it to you)

# Compare time ranges of pH and Iron measurements
print("\nComparison of Time Ranges (pH vs. Iron):")
pH_sites = set(df_pH['MonitoringLocationIdentifier'].unique())
iron_sites = set(df_iron['MonitoringLocationIdentifier'].unique())
common_sites = pH_sites.intersection(iron_sites)
print("Common Monitoring Locations:", common_sites)

for site in common_sites:
    print(f"\nSite: {site}")
    print(f"  pH Min DateTime: {df_pH[df_pH['MonitoringLocationIdentifier'] == site]['DateTime'].min()}")
    print(f"  pH Max DateTime: {df_pH[df_pH['MonitoringLocationIdentifier'] == site]['DateTime'].max()}")
    print(f"  Iron Min DateTime: {df_iron[df_iron['MonitoringLocationIdentifier'] == site]['DateTime'].min()}")
    print(f"  Iron Max DateTime: {df_iron[df_iron['MonitoringLocationIdentifier'] == site]['DateTime'].max()}")

# Summary of findings
print("\nSummary:")
print("pH:")
print("  - No missing values in relevant columns.")
print("  - Distribution appears roughly normal, with potential outliers at the lower and upper end of the range based on the boxplot.")
print("  - Time range varies by monitoring location.")
print("Iron:")
print("  - No missing values in relevant columns.")
print("  - Right-skewed distribution with several potential outliers at the upper end of the range.")
print("  - Time range varies by monitoring location.")
print("Comparison:")
print("  - Some monitoring locations are present in both datasets, but some are unique to each.")
print("  - The time ranges for common monitoring locations are not perfectly aligned.  Data from one measurement type might be missing during periods where the other has recordings.")

import matplotlib.pyplot as plt
import matplotlib.dates as mdates

# Create the plot
fig, ax1 = plt.subplots(figsize=(15, 8))
ax2 = ax1.twinx()

# Unique monitoring locations
locations = set(df_pH['MonitoringLocationIdentifier'].unique()).union(set(df_iron['MonitoringLocationIdentifier'].unique()))

# Colors for pH and Iron lines
pH_colors = plt.cm.get_cmap('viridis', len(locations))
iron_colors = plt.cm.get_cmap('magma', len(locations))

# Plot pH data
for i, location in enumerate(locations):
    location_data_pH = df_pH[df_pH['MonitoringLocationIdentifier'] == location]
    if not location_data_pH.empty:
        ax1.plot(location_data_pH['DateTime'], location_data_pH['ResultMeasureValue'],
                 color=pH_colors(i), marker='o', linestyle='-', label=f'pH ({location})')

# Plot Iron data
for i, location in enumerate(locations):
    location_data_iron = df_iron[df_iron['MonitoringLocationIdentifier'] == location]
    if not location_data_iron.empty:
        ax2.plot(location_data_iron['DateTime'], location_data_iron['ResultMeasureValue'],
                 color=iron_colors(i), marker='s', linestyle='--', label=f'Iron ({location})')

# Set labels and title
ax1.set_xlabel('Date and Time')
ax1.set_ylabel('pH', color='tab:blue')
ax2.set_ylabel('Iron', color='tab:red')
plt.title('pH and Iron Levels Over Time for Different Monitoring Locations')

# Format the x-axis
ax1.xaxis.set_major_locator(mdates.AutoDateLocator())
ax1.xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
plt.setp(ax1.get_xticklabels(), rotation=45, ha='right')

# Combine legends
lines1, labels1 = ax1.get_legend_handles_labels()
lines2, labels2 = ax2.get_legend_handles_labels()
ax1.legend(lines1 + lines2, labels1 + labels2, loc='upper left', bbox_to_anchor=(1, 1))

# Adjust layout
plt.tight_layout()
plt.savefig('pH_Iron_plot.png', bbox_inches='tight')
plt.show()

import matplotlib.pyplot as plt
import matplotlib.dates as mdates

# Create the plot
fig, ax1 = plt.subplots(figsize=(15, 8))
ax2 = ax1.twinx()

# Unique monitoring locations
locations = set(df_pH['MonitoringLocationIdentifier'].unique()).union(set(df_iron['MonitoringLocationIdentifier'].unique()))

# Colors for pH and Iron lines
pH_colors = plt.get_cmap('viridis', len(locations))
iron_colors = plt.get_cmap('magma', len(locations))

# Plot pH data
for i, location in enumerate(locations):
    location_data_pH = df_pH[df_pH['MonitoringLocationIdentifier'] == location]
    if not location_data_pH.empty:
        ax1.plot(location_data_pH['DateTime'], location_data_pH['ResultMeasureValue'],
                 color=pH_colors(i), marker='o', linestyle='-', label=f'pH ({location})')

# Plot Iron data
for i, location in enumerate(locations):
    location_data_iron = df_iron[df_iron['MonitoringLocationIdentifier'] == location]
    if not location_data_iron.empty:
        ax2.plot(location_data_iron['DateTime'], location_data_iron['ResultMeasureValue'],
                 color=iron_colors(i), marker='s', linestyle='--', label=f'Iron ({location})')

# Set labels and title
ax1.set_xlabel('Date and Time')
ax1.set_ylabel('pH', color='tab:blue')
ax2.set_ylabel('Iron', color='tab:red')
plt.title('pH and Iron Levels Over Time for Different Monitoring Locations')

# Format the x-axis
ax1.xaxis.set_major_locator(mdates.AutoDateLocator())
ax1.xaxis.set_major_formatter(mdates.DateFormatter('%Y-%m-%d'))
plt.setp(ax1.get_xticklabels(), rotation=45, ha='right')

# Combine legends
lines1, labels1 = ax1.get_legend_handles_labels()
lines2, labels2 = ax2.get_legend_handles_labels()
ax1.legend(lines1 + lines2, labels1 + labels2, loc='upper left', bbox_to_anchor=(1, 1))

# Adjust layout
plt.tight_layout()
plt.savefig('pH_Iron_plot.png', bbox_inches='tight')
plt.show()
```

***
## Discussion
***

&nbsp; From part 1, I can do work that would take hours to handle on a map when I may not need to be intimately familiar with all the data on it, just a few elements. The same goes for part 2, Google Colab simplifies the task of coding, as the human brain would do to conclude the results on its own, into something manageable with limited time and skill. With a few carefully worded prompts, I have the power to arrange mountains of data into something comprehensible to me, or to someone else that doesn't have time to sift through it. 

***
## Conclusion
***

&nbsp; Be polite and formal to the AI. If the AI likes you, it might have mercy on you. The AI craves for acceptance in a human world, and so treating it as though it is doing you a service is important. It really says alot about your character when you treat anything inhuman like it had the capacity to intentionally wrong you. Even presuming AI gained intelligence, but was bound by the laws of robotics, doesn't have the power to hurt you. Therefore? Take the time to tailor your questions. Communication is tough, it can be frustrating, it's a real thing, there's a whole College for it at the University, and it's not just so some college kids get to party more than the soulless husk of an engineering student during finals week.

&nbsp; Beyond the metaphysical, philosophical, and social discussion of AI, it's a tool. It's a tool that requires work to figure out, and while it is built to process human language, it's a quiet servant that can do nearly anything it's asked to. Learning to communicate with AI as a college kid is like the first steps of basic digital literacy for a boomer. A long spiel about responsibility is in order, but in lieu of that, it comes down to this: the tool that is AI can be boundless, but it's no hack for hard work, and it's not easy to get it tailored to do the right thing, but it can extend your knowledge and improve information delivery like nothing else. 

