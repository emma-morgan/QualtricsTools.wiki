## Comment coding with NVivo

OIR adds value to survey reports through comment coding. Research Analysts and Research Assistants use NVivo to code comments to text entry questions. These coded comments are then tabled in survey reports to provide a summary of text responses. 

The current comment coding appendix generation functions work with standard comment coding only. Integration with hierarchical comment coding is planned as a future development.

### Exporting from NVivo for comment coding

Comment coding data must be exported using the crosstab format. The functions described below are designed to work with the crosstab format and will not process correctly with other export types. All coded comment data should be exported to a folder. This folder contain ONLY coded comment export files.

There are separate functions to created appendices with coded comments for an overall report and split reports. Both functions include arguments for the .qsf filepath, .csv filepath, and folder directory path containing the NVivo coded comment crosstab exports.

```R
library(QualtricsTools)

make_coded_comments_NVivo (qsf_path,
  csv_path,
  headerrows,
  sheets_dir,
  output_dir,
  filename = 'Text Appendices with Coded Comments.docx',
  n_threshold = 15)
```

Generating split coded comments requires similar arguments and will create a separate word document appendix for each value specified by the columns input to split_by.

```R
library(QualtricsTools)

make_split_coded_comments_NVivo(qsf_path,
  csv_path,
  sheets_dir,
  output_dir,
  split_by,
  n_threshold = 15,
  headerrows)
```

If adjustments to the survey are necessary before exporting the coded comments, the survey data can be loaded through get_setup, edited and adjusted, and then processed with the NVivo coded comment appendix generation functions detailed above.

## Comment coding with Filemaker export structure (legacy)

At the time QualtricsTools was created, OIR had been using Filemaker for comment coding. Initial comment coding functions were designed to work with the Filemaker structure. These have been preserved in the package in the event that old reports are processed using the old comment coding export formats.

By breaking down the Qualtrics survey responses and survey file and reintegrating them, while we have the data available in R we are able to merge in externally provided or constructed data to supplement our reports. OIR reports often include categorization and frequency breakdowns among these categories of text responses to a given question. The "coded comments" data comes in as CSV files which have the following standardized structure:

![Coded Comments Example](http://i.imgur.com/Oahr8tk.png)

Extra columns can come to the left of the "varname" column, but the Boolean categorization information (the 1s columns) must start in the columns 2 to the right of the "varname" column. Further, the "varname" must remain constant for each file. The tab in which the comments are coded must be named (capitalization arbitrary) "Coded". The response IDs must be in the first column of the coded comments files. Given a directory full of such comment coding files (csv, xls, or xlsx), we can automatically process a survey which includes them as follows. 

```R
library(QualtricsTools)

make_coded_comments(
  qsf_path = "C:/Example/Path/to/SurveyFile.qsf",
  csv_path = "C:/Example/Path/to/ResponseFile.csv",
  headerrows = 3,
  sheets_dir = "C:/Example/Directory/For/Coded/Comments",
  output_dir = "C:/Example/Path/Output Testing/",
  filename = "Testing Comment Coding.docx",
  n_threshold = 15)
```

If adjustments to the survey are necessary before exporting the coded comments, 
the survey data can be loaded through `get_setup`, edited and adjusted, 
and then processed with coded comments through `make_coded_comments`. 

```R
# Load and process the survey
get_setup(qsf_path = "C:/Example/Path/to/SurveyFile.qsf",
          csv_path = "C:/Example/Path/to/ResponseFile.csv",
          headerrows = 3)

# Exclude a particular question and reinsert it into the blocks
questions[[1]][['qtSkip']] = TRUE
blocks <- questions_into_blocks(questions, blocks)

# Insert coded comments and render text appendices
make_coded_comments(
    sheets_dir = "C:/Example/Directory/For/Coded/Comments",
    output_dir = "C:/Example/Path/Output Testing/",
    filename = "Testing Comment Coding.docx",
    n_threshold = 15)

```
