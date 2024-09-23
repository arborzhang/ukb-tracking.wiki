# Load primary care data
In my project I need to get access to primary care data, which seems an easy task. However, I have struggled for several months to find a solution, as most people used the local downloaded data rather than work on the UKB RAP. 
The story changed after came across the ukbrapR package [ukbrapR](https://github.com/lcpilling/ukbrapR). So there is a way to download the GP data using ukbrapR::export_tables() to save the raw medical records files to the RAP persistent storage for the project. ~10Gb of text files are created. This will cost ~£0.15 per month to store in the RAP standard storage.
I successfully download the data under the ukbrap folder. The next question is how to read it. 

## Where to find the data 
[All Projects]-[DARE]-ukbrapr_data

## load data on UKBRAP
You can easily use read.table to load the data after you get into your project.

```{r}
test <- read.table("/mnt/project/ukbrapr_data/cancer_registry.tsv", 
                   header = TRUE,     # Set to TRUE if the first row contains column names
                   sep = "\t",        # Specifies that the file is tab-separated
                   stringsAsFactors = FALSE) # Prevents automatic conversion to factors
```
### *issues*
BUT, there are several issues so far. 
1) As the example shows, it can easily read a small-sized dataset, such as the cancer_register.tsv, which is 60MB. However, if I load the gp_clinical.tsv, which is around 4GB, the UKBRAP system crashes. It is even less likely to clean all the data on UKB RAP to create a clean dataset for analysis. What I do now is read a small fraction of the data. This approach could be used for testing the code but will need a solution when work on the full sample.  

code below:
```{r}
test <- fread("/mnt/project/ukbrapr_data/gp_clinical.tsv", 
              sep = "\t", 
              header = TRUE, 
              nrows = 1000000) # Adjust this number to approximately 10% based on file size
```
### *suggestion or quesiton*
Nuno and I had a meeting today, we talked about whether it is possible to use other more powerful tools to clean the dataset before we load them on the UKBRAP, like SQL, or python. There is redundant information in the GP file, for instance, the last three columns are not needed, and records of conditions are not on the LTCs list. This pre-cleaning will reduce the reliance on the server computation.


2) Another critical issue is that there is an #ID# (eid) for each participant, but there is no ID for the Parquet data we downloaded using UKBAID. Many problems will arise when merging the datasets for the next step. 

## Option 2
Alternatively, I could give up the current UKBAID package, and transit to use ukbrapR package.
https://github.com/lcpilling/ukbrapR/tree/main
The workflow is first to define the disease by its source, and code. Then retrieve all the data for each diseases. 
Below is an example of depression. I could use the same approach to repeat for the 80 diseases, also use this package for other phenotype variables.
but may require python environment. 

```{r}
codes_df_depression <- data.frame(
  vocab_id = c("ICD10", "ICD10"),  # Specify the vocabularies used (e.g., ICD10)
  code = c("F32", "F33"),          # Diagnostic codes (e.g., codes for Depression)
  stringsAsFactors = FALSE          # Prevents factors if using older R versions
)


depression <- ukbrapR:::codes_df_depression
# Retrieve data using the codes data frame
result <- ukbrapR:::get_diagnoses(codes_df_depression)  # Replace 'get_emr_data' with the actual function name if different
```
