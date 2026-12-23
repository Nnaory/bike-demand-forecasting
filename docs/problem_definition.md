# Problem Definition

## 1. Problem Statement

### 1.1 Situation

A company has many bicycle stations in various location. One of their operational problem is the imbalance of bicycle availability.

### 1.2 Problem

- Requested bicycle increase drastically in specific hour.
- But there are many bicycles unused in other hour.
  Weather and calendar condition affect the rent amount.
- The company want to predict the request in order to able to manage bicycle distribution.

### 1.3 Affected Parties

- Bicycle Distributor
- Distribution Planner
- Customer

### 1.4 Research Questions

- What is the most influential features with bicycle demand in specific hour or day?
- How is environment can affect the bicycle demand?
- How calendar condition can make the different data in record?

## 2. Unit of Observation

Every row in dataset is rental record in hour (`hour.csv`) and day (`day.csv`). The recorded data can consist of several columns, such as date (dteday, year, month, hour, season), environment (weathersit, temp, hum, windspeed), calendar condition (holiday, weekday, etc), and customer status (casual, registered).

## 3. Analysis Scope

### 3.1 Object of Analysis

We want to analyze the bicycle demand based on all feature in the dataset. So, we can build the machine learning model to predict the bicycle demand in specific hours or days.

### 3.2 Population

Bicyle demand by customer in the recorded data.

### 3.3 Research Scope

The research includes an analysis of bicycle demand for specific hours or days based on the dataset features. The research doesn't includes an analysis of other feature outside the dataset.

### 3.4 Temporal Context

The recorded data time period is from 2011-01-01 until 2012-12-31.

## 4. Project Objectives

Build a Machine Learning model that is able to predict the number of bicycle based on time, weather, and calendar information.

## 5. Success Criteria

**Data quality** : The quality and completeness of the data successfully examined.
**EDA** : The demand pattern identified.
**Modeling** : The model succesfully trained and produce the prediction.
**Evaluation** : The model performance evaluated.
**Interpretation** : The analysis result explained and interpretable.
**Reproducibility** : The pipeline can be run again with consistent result.
