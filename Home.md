# Introduction
![Power DI](https://i.imgur.com/dMMECKK.png "Power DI")
Power DI is a framework for collecting, transforming and displaying Darktide statistical data.

## Notable features
* Allows users to customize reports to their liking, or even create them from scratch, all from within the UI.
* Records events as source data, which means you can create new reports even after a mission is complete.
* While in a mission the auto save feature will periodically save all recorded data to disk, so in the event of a game crash you can continue recording where you left off.
* Records players gear and build, which allows you to inspect what a player was using during a specific session.
* API available for adding new data sources, datasets and report templates to Power DI.

## Core concepts
Power DI is build around the following three core concepts:
1. Data sources. Events are recorded to data sources, these data sources will usually only have the minimum needed data available, and are usually in a form that need additional transformations to make them readable.
2. Data sets. One more data sources can be combined to create a dataset. A dataset is a formatted table containing all the information needed to create reports.
3. Reports. A report is generated from a dataset, and creates a specific view of that data by displaying it in a structured way.
