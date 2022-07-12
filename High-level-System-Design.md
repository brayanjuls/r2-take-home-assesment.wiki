# Welcome to the r2-take-home-assesment wiki!

### Abstract
This project aims to generate ingestions and transformations data pipeline to produce daily reports for management and commercial logistics purposes.  

### Requirements 
* [Challenge](https://docs.google.com/document/d/17qc8rup7swlvHebhlcomTRk7DLxki9b4R6knmmg8Wl8/edit)

### Assumptions
* Each marketplace stores their transactions in the same bucket but different folders.
* Each marketplace will have one instance of the ingestion and transformation pipelines.
* Each marketplace will store about 180 MB on sales transaction files and 70 MB on store data files. 

## Proposal
![Architecture Diagram](https://drive.google.com/uc?export=view&id=1AHZ7HKTF3IbYOvjax6Y_NZYJT2du1YqI)

The proposed solution will use airflow to orchestrate three different data pipelines, one for ingestion, one for quality and transformation and a final one for reporting. The proposed architecture will use an ELT approach to provide easy maintainability of the transformation and reports created using sql. 

### Extractor
This component aims to extract data from a filesystem and load it to a postgres database in its raw format. This component will support full and incremental loads, given its configurable ingestion path. In this component we will use pandas to read and manipulate or data given that the provided file size fit in memory and thinking in scalability, the files could grow x10 its size and still be supported by this extractor, obviously this will depend on the resources assigned to airflow and the number of parallel dags/operators running. 

Class Diagram
![Class Diagram](https://drive.google.com/uc?export=view&id=1aXD2CbiKInxfDMVCsXlLRsDCickDRJXH)

### Data Modeling
This data model has three parts:
 * raw: the first one is the raw tables which represents the data exactly as it is in the source, the idea of keeping them it is raw format is to make the extractor dump and easy to configure, additionally we transfer all the business logic to another component(sql) meaning that if we ever want to apply a change in the entire dataset we don't have to re-ingest all the data. 

* star schema: the second one is a small set of fact and dimension tables, the idea here is to organize the data in a standard way that can be easily used to apply analytics and generate reports. The store dimension has two additional columns start_date and end_date which will be used to identify changes in the store name or store group. 

* reports: the final tables are a set of independent reports that will serve the user's dashboard. Here indexes will be applied to date columns. 

Diagram

![Data Modeling](https://drive.google.com/uc?export=view&id=1oEDRnsjBnK2CuHzjEC_YsKPA4vVJC8tS)

### Data Quality and Transformation
*TBD*

Diagram

![Data Transformation](https://drive.google.com/uc?export=view&id=1VU0cKS2j6FoD0tCbg4MD3GNRV_v-AHhG)
