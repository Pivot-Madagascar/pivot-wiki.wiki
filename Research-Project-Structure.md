For research projects, we encourage team members to use the following folder structure (or something similar):

```
project_directory/
├─ data/
│  ├─ raw/
│  ├─ clean/
│  ├─ metadata.md
├─ results/
│  ├─ figures/
│  ├─ tables/
├─ scripts/
├─ manuscript/
├─ README.md
```

The `project_directory` should correspond to the name of your project repository. It is best to not have spaces in any folder or project names, as these are difficult to read by computers. You can use an underscore (`_`) or hyphen (`-`) to represent a space. If the project is associated with a larger project or fund, we recommend using a prefix for that project to help organize the repos (for example `smaller-geo-incidence`, `smaller-dynamic`).

## data

This folder includes a `raw` data folder, which contains raw data that should never be manually changed or edited. This is data that is read into R scripts, cleaned, and then saved into the `clean` folder.

You can use sub-folders within the `raw` and `clean` folders to organize your data. Some sub-folders we often use are `environmental`, `social`, `admin`, `health-system`, but you can use whatever naming conventions you would like.

Make sure that you have a `metadata.md` file within your data folder (or sub-folders) that contains metadata on where your raw data has come from. Important information to include are the data owners, links to the source data, the year it was collected, what columns refer to, and any pre-processing that was done before it came to you. You can also call this `README.md` if you'd like it to appear on the github page.

## results

This where the results of your analyses will be saved. We suggest using sub-folders `figures` and `tables`, but you can use others as you need to organize your results. All results should be reproducible by code or scripts.

## scripts

This folder contains the code used to clean your data, run analyses, and create any figures or tables used in your manuscript. It is  recommended to use a numbering system to organize your code in the order it should be run, i.e. `01_clean-data.R`, `02_analysis.R`, `03_create-figures.R`. If you have many scripts, you may want to use sub-folders to help organize your code further, numbering each script within the sub-folder. 

## manuscript

This folder contains any files needed for the writing of the manuscript. This may include the manuscript itself, the cover letter, etc. We recommended using a sub-folder for each journal submission, to keep formats and versions better organized.

## README.md

This is the file that contains information about your project. It should include a description, requirements, installation guide, usage, contacts, and license section.