# FabGuard - FabFlee Input File Verification with Pandera

## Introduction

**FabGuard** is a Python library that simplifies input file verification. It is based on the data validation library **Pandera** and adapted for FabFlee. This documentation will guide you through the steps to use FabGuard for input file verification.

## Prerequisites

Before you get started with FabGuard, make sure you have the following prerequisites in place:

- The Pandas library installed.
- The Pandera library installed.

## Project Structure

FabGuard is a plugin for FabFlee. The structure of the FabGuard folder is asa follows: 

- **tests** Folder: Contains schemes (tests) for various input files. For example, the *closure_scheme* folder contains verification tests for the *closure* file.

- **config.py**: Contains configuration information, including the names of test files.

- **error_messages.py**: Contains error messages used in your verification checks.

- **fab_guard.py**: The main wrapper for Pandera tests. It defines decorators, such as `fg.log` for functions defining error messages and `fg-check` for functions that should be executed as part of the test suite. It also provides utility functions like `load_files` for reading a CSV file and returning a DataFrame, and `transpose` for transposing a CSV file.

Each scheme file contains a class that inherits from `pa.DataFrameModel`.

## Important Util Functions

To ensure efficient use of resources, all test files are loaded into memory only once. This prevents unnecessary file loading, and you can achieve this by using the singleton class **FabGuard**. Load all files using the following method:

```python
FabGuard.get_instance().load_file(config.routes)
```

## How-To: Creating Tests for an Input File

In this guide, we will create tests for the *locations.csv* file as an example. Follow these steps to create your validation tests:

1. Add a new Python file location_test.csv and add it to the FaabGuard\tests folder. 
2. Create a Python class Location_SchemeTest that inherits from `pa.DataFrameModel`.
```
class LocationsScheme(pa.DataFrameModel):
```
2. In this class, define constraints for each column as fields of the class. For example, if you have a *location* file with columns like *region*, *country*, *lat*, and *lon*, you can specify their data types as follows:

```python
region: Series[pa.String] = pa.Field()
country: Series[pa.String] = pa.Field()
lat: Series[pa.Float] = pa.Field()
lon: Series[pa.Float] = pa.Field()
```

You can refine the data-type constraints further by passing parameters to the `Field` constructor. 
All build-in Pandera checks are available as name arguments to `Field`.
For example, teh code snippets below use some of the built-in Pandera checks such as `ge` (greater than or equal to) and `isin` (in a list).

```python 
location_type: Series[pa.String] = pa.Field(
     isin = ["conflict_zone", "town","camp", "forwarding_hub", "marker", "idpcamp"])
conflict_date: Series[float] = pa.Field(nullable=True)
population: Series[float] = pa.Field(ge=0,nullable=True)
```



Above we are using the build-in **Pandera** constraints `ge` (Greater than or equal to) and `isin` (In a list). Check the full list of build-in methods [here](https://pandera.readthedocs.io/en/stable/reference/generated/pandera.api.checks.Check.html#pandera.api.checks.Check): 

To specify that a filed cannot be null, set the `nullable` argument is `True.`. 


Here's how to use these constraints when defining column constraints in your tests. For example, if you have a column named *distance* and you want to ensure that all distances are non-negative, you can use the `ge` constraint:

```python
distance: Series[int] = pa.Field(ge=0)
```
