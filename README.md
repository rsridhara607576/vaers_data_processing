# Datapipeline 
This script processes CSV files from specified folders, adds audit columns, and inserts the data into a MySQL database. It moves processed files to an archive folder and handles errors gracefully. 

## Features 
- **Database Integration**: Establishes a connection to a MySQL database using environment variables. 
- **CSV Processing**: Reads CSV files, adds audit columns (like `create_at`, `updated_at`, `processed_by`), and inserts them into the database. 
- **Error Handling**: Handles empty, or encoding error issues in CSV files.
- **File Movement**: Moves processed files to an archive folder after successful processing. 
- **Logging**: Logs all operations, warnings, and errors for easy tracking. 
 
 ## Flow Diagram 
 
 
```mermaid 
flochart TD;
A[Start] --> B[Load Environment Variables];
B --> C[Establish DB Connection];
C --> D[Process Each Folder];
D --> E[Process Each CSV File];
E --> F[Read CSV File];
F --> G{Is CSV File Empty?};
G -- Yes --> H[Log Empty File and Skip];
G -- No --> I[Add Audit Columns];
I --> J[Insert Data into Database];
J --> K[Move CSV File to Archive];
K --> L[Log Success];
E --> M{Error in Processing?};
M -- Yes --> N[Log Error and Skip File];
M -- No --> K;
L --> O[End];
```

## Prerequisites 

Before running the script, ensure you have the following:

- Python 3.x
- Required Python libraries 
- A MySQL database and connection details (hostname, username, password, etc.). 
- The required folders and CSV files should be located in a source directory, and an archive directory should be set up. 

## Environment Setup 

Create a .env file in the root of your project with the following environment variables: 

BASE_SOURCE_PATH = <path_to_your_source_folder> 
BASE_DESTINATION_PATH = <path_to_your_archive_folder> 
DB_HOSTNAME = <database_hostname> DB_USER=<database_user> 
DB_PASSWORD = <database_password> 
DB_NAME = <database_name> 
DB_PORT = <database_port> # Default to 3306 if not provided 

## Script Usage 

1. Configure your table mappings: In the main() function, modify the table_mapping dictionary to match your folder structure and the table names you want to insert data into. 
table_mapping = 
{ 'folder1': {'table_name': 'table_1','expected_columns':{<add all table_1 columns with datatype>}}, 
'folder2': {'table_name': 'table_2','expected_columns':{<add all table_2 columns with datatype>}}, 
'folder3': {'table_name': 'table_3','expected_columns':{<add all table_3 columns with datatype>}}
 } 

 
2. Run the script: Execute the script to process all CSV files in the source folders and insert them into the corresponding tables in the database. python process_data_to_db.py 
 
 
## Script Functions 

### Datapipeline 

#### __init__(self) 

Initializes paths for the source and archive directories using environment variables. 

#### establish_db_connection(self)

Establishes a connection to the MySQL database using pymysql for testing and SQLAlchemy for database interactions. 

#### process_csv_file(self, csv_file, engine, table_name, expected_columns) 

Processes a CSV file by reading it, adding audit columns, and inserting it into the specified table in the database.

#### move_csv_files(self, source_file, destination_path) 

Moves a processed CSV file from the source directory to the archive folder. If a file with the same name exists in the destination, it renames the file.  

#### process_all_csv_files(self, table_mapping) 

Processes all CSV files in the folders specified in the table_mapping dictionary. If any file encounters an error, it skips only that file, and the rest are processed normally. 

#### main() 

Defines the table mappings and processes all the csv files in the folders. 

## Error Handling 

- Empty CSV files: The script skips empty files. 
- Encoding issues: If the default UTF-8 encoding fails, it retries using ISO-8859-1. 

## Logging 

All operations are logged using Python’s logging module, including errors and warnings. Logs can be found in the console output. 


