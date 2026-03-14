# 2.5-Performance-Assessment-Data-Cleaning-and-Visualization-Using-R
# Airbnb Data Analysis Assignment
# Student ID: jonhay2001
# ----------------------------------------

# Display student ID and current date/time
from datetime import datetime

student_id = "jonhay2001"
current_time = datetime.now()

print("Student ID:", student_id)
print("Current Date and Time:", current_time)


# ----------------------------------------
# Import required library
# ----------------------------------------
import pandas as pd


# ----------------------------------------
# Load the Excel dataset
# Make sure the file is in the same folder
# as the Jupyter Notebook
# ----------------------------------------

df = pd.read_excel("AirBnBSummary_v2.xlsx")


# ----------------------------------------
# Display first rows of the dataset
# ----------------------------------------
print("\nFirst 5 rows of dataset:")
print(df.head())


# ----------------------------------------
# Display dataset information
# ----------------------------------------
print("\nDataset Information:")
df.info()


# ----------------------------------------
# Display summary statistics
# ----------------------------------------
print("\nSummary Statistics:")
print(df.describe())


# ----------------------------------------
# Calculate average listing price
# ----------------------------------------
average_price = df["price"].mean()

print("\nAverage Listing Price:")
print(average_price)


# ----------------------------------------
# Count listings by room type
# ----------------------------------------
print("\nListings by Room Type:")
room_counts = df["room_type"].value_counts()

print(room_counts)


# ----------------------------------------
# Top neighborhoods with most listings
# ----------------------------------------
print("\nTop Neighborhoods with Most Listings:")
neighborhood_counts = df["neighbourhood"].value_counts().head()

print(neighborhood_counts)


# ----------------------------------------
# Listings availability statistics
# ----------------------------------------
print("\nAvailability Statistics:")
availability_stats = df["availability_365"].describe()

print(availability_stats)


# ----------------------------------------
# Minimum nights statistics
# ----------------------------------------
print("\nMinimum Nights Statistics:")
min_nights_stats = df["minimum_nights"].describe()

print(min_nights_stats)


print("\nAnalysis Complete.")
