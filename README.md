# Analysis of 311 Call Data with a Focus on Illegal Dumping in Washington DC

## Introduction
Washington DC, the capital of the United States, was founded in 1790 and became the permanent capital in 1800. Originally designed as a 100-square-mile diamond-shaped district, part of the land in Virginia (Arlington and Alexandria) was returned in 1846.

Currently, the city is bordered by the Potomac River to the west, with Rock Creek Park in the north and the Anacostia River in the south. For administrative purposes, Washington DC is divided into **eight wards**, as shown in the following map:

![dc_wards_1](https://github.com/user-attachments/assets/38923814-d491-4756-9d40-ac5fafd0d875)


### DC 311 Program Overview
The DC 311 program serves as a **non-emergency contact point** for residents to access city services and report issues like illegal dumping. Managed by the **Office of Unified Communications (OUC)**, it operates **24/7, 365 days a year**. Common 311 requests include:

- Bulk Collection
- Parking Enforcement
- Trash Collection – Missed
- Illegal Dumping

In 2023, approximately **16,500 calls** were logged regarding **Illegal Dumping**, which is the **unauthorized disposal of waste** in undesignated areas. This issue creates **environmental and public health concerns** and requires city intervention.

![311_city_service_requests_in_2023](https://github.com/user-attachments/assets/40d99a48-cd93-4673-8718-63c0aefce04c)


The **DC Open Data portal** ([https://opendata.dc.gov](https://opendata.dc.gov)) provides access to historical **311 service request logs**. This report analyzes the 311 call logs for **2022, 2023, and 2024**, with a particular focus on **Illegal Dumping**.

### Data Dictionary
| Attribute Label            | Definition                                                                                                  | Definition Source   |
|:---------------------------|:------------------------------------------------------------------------------------------------------------|:--------------------|
| OBJECTID                   | Internal feature number.                                                                                    | Esri                |
| SERVICECODE                | The unique identifier for the service request type.                                                         | OUC                 |
| SERVICECODEDESCRIPTION     | The human readable name of the service request type.                                                        | OUC                 |
| SERVICETYPECODEDESCRIPTION | A full description of the request or report submitted.                                                      | OUC                 |
| ORGANIZATIONACRONYM        | Agency code of the service requested e.g. CFSA.                                                             | OUC                 |
| ADDDATE                    | Date and time when the service request was made.                                                            | OUC                 |
| RESOLUTIONDATE             | Date and time when the service request was resolved.                                                        | OUC                 |
| SERVICEDUEDATE             | The date and time when the service request can be expected to be fulfilled.                                 | OUC                 |
| SERVICEORDERDATE           | Date and time when the service request was made.                                                            | OUC                 |
| INSPECTIONFLAG             | Indicates if the latest updated completed activity was an inspection.                                       | OUC                 |
| INSPECTIONDATE             | Date of latest completed activity.                                                                          | OUC                 |
| SERVICEORDERSTATUS         | Current status of the service request.                                                                      | OUC                 |
| STATUS_CODE                | Current status of the service request. This field was replaced by  for requests resolved as of 6/15/19.     | OUC                 |
| SERVICEREQUESTID           | Unique ID of the service request created.                                                                   | OUC                 |
| PRIORITY                   | Priority of the service request.                                                                            | OUC                 |
| STREETADDRESS              | Address of the service requested.                                                                           | DC OCTO             |
| XCOORD                     | Master Address Repository (MAR) X Coordinates (Maryland State Plane Meters).                                | DC OCTO             |
| YCOORD                     | Master Address Repository (MAR) Y Coordinates (Maryland State Plane Meters).                                | DC OCTO             |
| LATITUDE                   | Master Address Repository (MAR) latitude (decimal degrees).                                                 | DC OCTO             |
| LONGITUDE                  | Master Address Repository (MAR) longitude (decimal degrees).                                                | DC OCTO             |
| ZIPCODE                    | United States Postal Service ZIP code.                                                                      | DC OCTO             |
| MARADDRESSREPOSITORYID     | Master Address Repository (MAR) Geocoder Unique Address Identifier.                                         | DC OCTO             |
| WARD                       | Washington DC electoral ward location.                                                                      | DC OCTO             |
| DETAILS                    | Information about the action expected to fulfill the request or otherwise address the information reported. | OUC                 |

### Key Data Attributes Used in the Analysis
- **LATITUDE & LONGITUDE**: Geolocation for mapping illegal dumping.
- **WARD**: Helps analyze illegal dumping in specific administrative areas.
- **ADDDATE**: Timestamp of each 311 call request.
- **SERVICECODEDESCRIPTION**: Identifies service request type (Illegal Dumping, Bulk Collection, etc.).

---

## Methods & Results
### Data Acquisition & Preparation
- **Data was downloaded** from [opendata.dc.gov](https://opendata.dc.gov)
- A **Python virtual environment** was created for the analysis using Anaconda:

```sh
$ conda create --name 311_calls_analysis
$ conda activate 311_calls_analysis
$ conda install pandas bottleneck numexpr matplotlib
$ pip install scikit-learn geopandas xgboost jupyter statsmodels seaborn
```

- The project directory structure was organized into:
  - **raw_datasets/** (original CSV files from Open Data DC)
  - **cleaned_datasets/** (processed data with consistent column formatting)
  - **curated_datasets/** (final datasets for visualization and modeling)
    
![load and analyze data](https://github.com/user-attachments/assets/bb76a5d0-8169-402e-802f-9b13ce5cc06c)

### Data Cleaning
- Only common columns were retained across all datasets.
- Records from **2025 were excluded** (since the focus is on 2022-2024 data).
- **Non-numeric values in the "ward" column** were removed.
- **Neighborhood-level analysis** was not possible since the dataset lacked a "neighborhood" field.

![311 clean data](https://github.com/user-attachments/assets/acd40073-6c19-44f9-9b74-a1124c0df970)

### Illegal Dumping Trends
#### **Yearly & Monthly Breakdown**
- The data indicates a **steady increase in illegal dumping reports** over time.
- The **lowest number of calls** was recorded in **January 2022 (1,030 calls)**.
- The **highest number of calls** was in **October 2024 (1,822 calls)**.

#### **Illegal Dumping by Ward**
- **Ward 5** had the highest number of illegal dumping reports.
- **Ward 1** (the smallest in size) had the second-highest cases.
- **Wards 3 and 2** had the lowest illegal dumping cases.

#### **Illegal Dumping by Day of the Week**
- More **illegal dumping reports occur on weekdays** than weekends.
- 
![311 descriptive analytics](https://github.com/user-attachments/assets/a7902b41-fd25-40db-b1d0-b928d50931bd)

---

## Predictive Modeling
### **Objective**
To predict **future illegal dumping incidents** based on historical 311 call data, helping city agencies **optimize resources**.

### **Models Tested**
- **Logistic Regression**
- **Random Forest**
- **XGBoost**

### **Initial Results & Model Adjustment**
- Initial models achieved **96% accuracy**, but this was misleading due to class imbalance (only **4.2% of cases** were illegal dumping).

 ![311 predictive modeling 1](https://github.com/user-attachments/assets/1c2ab205-4e23-4a66-9485-ef1a2c482e34)

- **Under-sampling** was applied to balance the dataset, reducing bias.

  ![311 predictive modeling](https://github.com/user-attachments/assets/841583fc-dabd-4331-a182-5e86c002a7e3)

- After adjusting for imbalance:
  - **Random Forest Precision:** **61.8%** (Correctly predicted illegal dumping in ~62% of cases).
  - **Random Forest Recall:** **44.1%** (Captured ~44% of actual illegal dumping cases).
  - **XGBoost Recall:** **23.2%** (Missed many illegal dumping cases).
  - **F1-Score for Random Forest:** **51.4%** (Balanced precision & recall).

### **Final Conclusion on Models**
- **Random Forest was the best performing model**, as it handled large datasets and extracted important features for classification.
- **Feature Importance Scores:**
  - **Longitude:** **0.40** (Strongest predictor of illegal dumping locations)
  - **Latitude:** **0.35**
  - **Ward:** **0.15**
![311 feature importance](https://github.com/user-attachments/assets/4d5fe80a-b38b-4247-98d2-924dd4d3b7aa)

![311 illegal dumping hotspots](https://github.com/user-attachments/assets/ac768e6e-910c-4407-a1a1-3ab8252e96c3)

---

## Resource Allocation Plan
One major benefit of forecasting illegal dumping incidents is **resource planning for waste collection crews**.

### **Time Series Forecasting for 2025**
- **Holt-Winters Exponential Smoothing** was used to predict **2025 illegal dumping cases**.
- Forecasting was limited to **weekdays** since **crews do not work on weekends**.
- **Crew capacity assumption**: **1 team (3 people) can handle 15 incidents/day**.
- **Results**:
  - **Estimated 16,000 illegal dumping cases in 2025**.
  - **Daily crew demand was computed** based on the forecasted workload.

![311 forecasted illegal dumping and work demand](https://github.com/user-attachments/assets/f36b79f6-e5ed-4904-970f-04a26dd95b20)

![311 forecast table](https://github.com/user-attachments/assets/2d5bb618-4252-4ea7-b387-7bbeea42221a)

### **Key Takeaways**
- **Forecasting helps allocate crews efficiently**.
- **High-risk areas can be prioritized**.
- **City resources can be deployed in advance** to prevent illegal dumping.

---

## Conclusion
This study analyzed **311 service requests from 2022-2024** to understand illegal dumping patterns and develop predictive models for **2025 forecasting**. Key insights:

- **Illegal dumping has been increasing** over the years.
- **Ward 5 & Ward 1 have the highest illegal dumping cases**.
- **Random Forest was the best model** for predicting illegal dumping locations.
- **Time series forecasting** allows for **better crew allocation**.

It is my hope that this study aids city officials in **proactively addressing illegal dumping** to create a cleaner, more sustainable Washington DC.

---

## **References**
1. [DC Open Data Portal - 311 Service Requests](https://opendata.dc.gov/search?categories=%252Fcategories%252F311%2520city%2520service%2520requests)
2. [Demographics of Washington, D.C.](https://en.wikipedia.org/wiki/Demographics_of_Washington,_D.C.)
3. [DC Wards Map](https://planning.dc.gov/whatsmyward)


## Capstone-style project documentation

See the [capstone dossier](docs/capstone/README.md) for the project question, evidence, requirements, architecture diagram, ethical and sustainability considerations, illustrative code, evaluation plan and reflection. This is a documentation framework; it does not imply course approval or validated deployment.
