# Apple Sales Analysis Project Documentation

## Overview
This project analyzes Apple product sales data to identify specific customer purchasing patterns, focusing on iPhone and AirPods purchases using PySpark in Databricks.

## Key Objectives
- Track customers who purchased both iPhone and AirPods
- Identify customers who bought AirPods after purchasing an iPhone

## Data Flow Architecture

```mermaid
graph LR
    A[Source Files] --> B[Extractor]
    B --> C[Transformer]
    C --> D[Loader]
    D --> E[Delta Tables]
    
    subgraph Source Layer
    A1[Transaction Data] --> A
    A2[Customer Data] --> A
    A3[Product Data] --> A
    end
    
    subgraph Transform Layer
    C1[AirpodsAfterIphone Analysis] --> C
    C2[OnlyAirpodsAndIphone Analysis] --> C
    end
    
    subgraph Target Layer
    D --> E1[airpods_after_iphone]
    D --> E2[only_airpods_and_iphone]
    end
```

## Technical Architecture
The project follows a modular ETL architecture with the following components:

### Core Components
1. **Workflow Runner**: Orchestrates the ETL process
2. **Data Extractors**: Handles data ingestion
3. **Transformers**: Business logic implementation 
4. **Loaders**: Data persistence layer

### Implementation Details

#### Main Workflow Classes
```python
# filepath: python/appleAnalysis/apple_analysis.py
class AirpodsAfterIphoneWorkFlow:
    """ETL to Find Customers who bought Airpods after buying an Iphone"""
    def runner(self):
        inputDFs = SourceDataExtractor().extract()
        transformedDf = AirpodsAfterIphoneTransformer().transform(inputDFs)
        AirpodsAfterIphoneLoader(transformedDf).sink()

class OnlyAirpodsAndIphoneWorkFlow:
    """ETL to Find Customers who bought Only Iphone and Airpods"""
    def runner(self):
        inputDFs = SourceDataExtractor().extract()
        transformedDf = OnlyAirpodsAndIphoneTransformer().transform(inputDFs)
        OnlyAirpodsAndIphoneLoader(transformedDf).sink()
```

#### Workflow Orchestration
```python
class WorkFlowRunner:
    def __init__(self, name):
        self.name = name

    def runner(self):
        if self.name == "AirpodsAfterIphone":
            return AirpodsAfterIphoneWorkFlow().runner()
        elif self.name == "OnlyAirpodsAndIphone":
            return OnlyAirpodsAndIphoneWorkFlow().runner()
```

## Data Flow
1. **Source Data Extraction**
   - Customer data
   - Transaction data
   - Product data

2. **Transformations**
   - AirpodsAfterIphone analysis
   - OnlyAirpodsAndIphone analysis

3. **Data Loading**
   - Results stored in Delta tables
   - Tables: `default.airpods_after_iphone`, `default.only_airpods_and_iphone`

## Usage Guide

### Running the Analysis
```python
# Execute AirpodsAfterIphone workflow
name = "AirpodsAfterIphone"
workFlow = WorkFlowRunner(name).runner()

# Execute OnlyAirpodsAndIphone workflow
name = "OnlyAirpodsAndIphone"
workFlow = WorkFlowRunner(name).runner()
```

### Querying Results
```sql
-- View customers who bought AirPods after iPhone
SELECT * FROM default.airpods_after_iphone

-- View customers who only bought iPhone and AirPods
SELECT * FROM default.only_airpods_and_iphone
```

## Technical Stack
- **Platform**: Databricks
- **Language**: Python
- **Framework**: PySpark
- **Storage**: Delta Lake

## Project Structure
```
appleAnalysis/
├── apple_analysis.py    # Main workflow orchestration
├── extractor.py        # Data extraction logic
├── transform.py        # Transformation logic
└── loader.py          # Data loading logic
```

## Best Practices
- Modular code structure
- Clear separation of concerns
- ETL pattern implementation
- Use of Delta Lake for reliable storage
- SQL optimization for large-scale data processing

## Dependencies
- PySpark
- Delta Lake
- Databricks Runtime

## Note
This project was inspired by and developed following the YouTube tutorial series..!
