#ArPrData

## Introduction:

ArPrData is an application that execute the scheduled commands on a given database connection.  Its main objective is to run the archive data statement then the purge data statement.  This application is written in Python.

## Requirement Software

* **Python 2.7** -- Main programming language for this application
* **SQLAlchemy 1.0.8** -- A relational database abstraction layer 
  
  `sudo pip install sqlalchemy` or `sudo apt-get install python-sqlalchemy`
* **Database API** -- For the list of supported database API please refer to [SQLAlchemy Database URL](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls)
* **PyYaml 3.10** -- a YAML parser and emitter for Python 
  
  `sudo pip install pyyaml` or `sudo apt-get install python-yaml`
* Any operating system that supports Python 2.7 (tested on Ubuntu 14.04)

## Optional Software

* **Unittest** -- Python unit test module
* **Pylint** -- Code style checker for Python code

## Usage

1. Define a set of archive and purge policies in a YAML format
  ```
- "name": "Sample A"
  description: "Sample Archive and Purge policy"
  archive_statement: >
    INSERT INTO ArchiveDestionationTable (Col1, Col2, ..., Col3) 
        SELECT Col1, Col2, ..., Col3 
        FROM SourceTable 
        WHERE <some_filter_conditions>;
  purge_statement: >
    DELETE FROM SourceTable 
        WHERE <some_filter_conditions>;
  run_every_n_second: 3600
  start_datetime: 2015-08-01 00:00:00

- "name": "Sample B"
  description: "Sample Purge Only"
  archive_statement:
  purge_statement: >
    DELETE FROM AnotherSourceTable 
        WHERE <some_filter_conditions>;
  run_every_n_second: 600
  start_datetime: 2015-08-01 00:00:00
  ```
2. Set the database connection string

   `Export ArPrDATA_DB_URL="dialect+driver://username:password@host:port/database"`
3. Run `python main.py` with the policy file defined above.