# Introduction

Power DI has an API for adding new data sources, lookup tables, datasets, or reports templates to the mod. Below you'll find a description of how to interact with these endpoints.

To get access to the API simply call:

`local PDI = get_mod("Power_DI")`

# Endpoint overview

* PDI.Utilities
  - PDI.utilities.get_gameplay_time
* PDI.datasources
  - PDI.datasources.get_available_datasources
  - PDI.datasources.register_datasource
* PDI.datasets
  - PDI.datasets.get_available_datasets
  - PDI.datasets.register_dataset
* PDI.lookup_tables
  - PDI.lookup_tables.get_available_lookup_tables
  - PDI.lookup_tables.register_lookup_table = function(lookup_table_template)
* PDI.reports
  - PDI.reports.get_available_reports
  - PDI.reports.register_report = function 

# Utilities

# Data sources

# Datasets

# Lookup tables

# Reports