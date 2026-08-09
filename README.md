# Cloud-Based Crime Data Analysis

## 📌 Project Overview

Cloud-Based Crime Data Analysis is a cloud computing and data analysis project that stores crime records in a cloud database and analyzes the data using Python.

The project uses **Supabase** as the cloud database and **Google Colab** as the analysis environment. Crime data is retrieved from the cloud database, processed using Pandas, and visualized using Matplotlib.

## 🎯 Objectives

- Store crime records in a cloud database
- Retrieve crime data from the cloud
- Analyze crime patterns
- Identify common crime types
- Analyze crimes by location
- Analyze crime severity
- Analyze solved and pending cases
- Analyze monthly crime trends
- Visualize crime data using charts

## ☁️ Cloud Technology

### Supabase

Supabase is used as the cloud database for storing crime records.

The `crime_data` table contains:

- Crime Type
- Location
- Crime Date
- Severity
- Status

The data is stored in the Supabase cloud database and accessed from Google Colab using the Supabase API.

## 🐍 Data Analysis

Google Colab is used for Python programming and data analysis.

### Libraries Used

- **Pandas** – Data processing and analysis
- **Matplotlib** – Data visualization
- **Supabase Python Client** – Connecting Google Colab with Supabase

## 🔄 Project Workflow

```text
Crime Data
    ↓
Supabase Cloud Database
    ↓
Supabase API
    ↓
Google Colab
    ↓
Python + Pandas
    ↓
Data Analysis
    ↓
Matplotlib
    ↓
Charts and Results
