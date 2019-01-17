### Introduction of Spark
* Evolution of distributed systems
* Why we need new generation of distributed system? Limitation with Map Reduce in Hadoop,
* Understanding need of Batch Vs. Real Time Analytics
* Batch Analytics - Hadoop Ecosystem Overview, Real Time Analytics
* Options Introduction to stream and in memory analysis What is Spark?
* A Brief History: Spark

### Creating Spark Application
* Invoking Spark Shell
* Creating the SparkContext
* Loading a File in Shell
* Performing Some Basic Operations on Files in Spark Shell
* Building a Spark Project with sbt or Maven
* Running Spark Project with sbt or Maven, Caching Overview
* Distributed Persistence
* Spark Streaming Overview
* Example: Streaming Word Count
* Performance Tuning Tips in Spark
* Shared Variables: Broadcast Variables
* Shared Variables: Accumulators

### Running SQL queries using Spark SQL
* Starting Point: SQLContext
* Creating DataFrames
* DataFrame Operations
* Running SQL Queries Programmatically
* Interoperating with RDDs
* Inferring the Schema Using Reflection
* PInferring the Schema Using Reflection

### Data Sources
* Difference between Data set and Data Frame
* Generic Load/Save Functions
* Save Modes
* Saving to Persistent Tables
* Parquet Files
* Loading Data Programmatically
* Partition Discovery
* Schema Merging
* JSON Datasets
* Hive Tables
* JDBC To Other Databases
* Troubleshooting

### Performance Tuning
* Caching Data In Memory
* Compatibility with Apache Hive
* Unsupported Hive Functionality

### Spark Streaming
* Micro batch
* Discretized Streams (DStreams)
* Input DStreams and Receivers
* Dstream to RDD
* Basic Sources
* Advanced Sources
* Transformations on DStreams
* Output Operations on DStreams
* Design Patterns for using foreachRDD
* DataFrame and SQL Operations
* Checkpointing
* Socket stream
* File Stream
* Stateful operations
* How stateful operations work?
* Window Operations
* Join Operations

### Spark ML Programming
* Main Concepts
* ML Dataset
* ML Algorithms
* Model Selection via Cross-Validation

### Tuning Spark
* Data Serialization
* Memory Tuning
* Determining Memory Consumption
* Tuning Data Structures
* Serialized RDD Storage
* Garbage Collection Tuning
* Other Considerations
* Level of Parallelism
* Memory Usage of Reduce Tasks
* Broadcasting Large Variables
* Data Locality

### Job Scheduling and Monitoring
* Overview
* Scheduling Across Applications
* Dynamic Resource Allocation
* Configuration and Setup
* Resource Allocation Policy
* Request Policy
* Remove Policy
* Graceful Decommission of Executors
* Scheduling Within an Application
* Fair Scheduler Pools
* Default Behavior of Pools
* Configuring Pool Properties