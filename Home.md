#ArPrData

## Introduction:

ArPrData is an application that execute the scheduled commands on a given database connection.  Its main objective is to run the archive data statement then the purge data statement.  This application is written in Python.


## Requirement Software

* Python 2.7 -- Main programming language for this application
* SQLAlchemy 1.0.8 -- A relational database abstraction layer `sudo pip install sqlalchemy`
* Database API -- For the list of supported database API please refer to [SQLAlchemy Database URL](http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls)
* PyYaml 3.10 -- a YAML parser and emitter for Python `sudo pip install pyyaml`

## Optional Software

* unittest -- Python unit test module
* Pylint -- Python code format

## Usage

1. Create the Policy file.
2. Run `python main.py` with the policy file above.