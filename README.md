# Gene Expression Data Analysis

This command-line tool compares gene expression between liver cancer (HCC) samples and samples labelled `normal`, using microarray data from GSE14520 (Affymetrix U133A, 357 samples).

For each gene you enter, it reports:

- the mean, median and standard deviation of its expression across all samples
- the difference between the two groups (mean of the `normal` samples minus mean of the HCC samples)
- the samples in which its expression is above a threshold you choose

### What the results do and do not show

The difference describes how the average expression of a gene varies between the two groups in this dataset. It does not show that a gene is switched on or off, and it does not identify a gene as an oncogene or a tumour suppressor gene. That would need statistical testing and independent biological evidence, which are outside the scope of this tool.

## Table of Contents
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Classes and Methods](#classes-and-methods)
- [Contact](#contact)
## Dependencies
- Python 3

Libraries:
* statistics (standard Python library)
* argparse (standard Python library)

Ensure that your Python environment is set up with the necessary modules before running the program.

## Installation

Clone the repository and go to its folder:

```bash
git clone https://github.com/aliakhlaghiii/expression-pattern-analysis.git
cd expression-pattern-analysis
```

## Usage

```bash
python3 main.py <file_path> <destination> <threshold> <gene_name> [<gene_name> ...]
```

- `file_path`: path to the CSV file with the expression data
- `destination`: `screen`, or the path of a file to write the results to
- `threshold`: expression value used to filter the samples
- `gene_name`: one or more gene (probe set) names, separated by spaces

Example:

```bash
python3 main.py /users/data/liver_cancer_gene_expression.csv screen 5.4 1007_s_at
```

## Project Structure

- GeneExpressionData.py:
In this class I try to manipulate, store and read the data(file).

- StatisticalAnalysis.py:
Make a class in order to do some statistical operations. I made an object(gene_data) of GeneExpressionData class as
a parameter of statisticalAnalysis class.
- AnalysisReport.py:
Displays and outputs analysis results in a suitable format.
- main.py:
Main script to run the program
- README.md:
Project documentation and help
## Classes and Methods
### GeneExpressionData 
#### purpose:
Reads, manipulates, and stores gene expression data from a CSV file(Liver_GSE14520_U133A)
#### Attributes:
1. file_path: As the problem said, I put file_path as a parameter to initialize
2. samples: A list to keep the first column(samples)
3. gene_exp: A dictionary to keep values of each gene regardless of type(normal or HCC)
4. normal_dict: A dictionary to divide gene expressions corresponding to 'normal' type
5. hcc_dict: A dictionary to divide gene expressions corresponding to 'HCC' type
#### Methods:
1. read_file: Read the expression data file and store the data

### StatisticalAnalysis 
#### purpose:
A class in order to do some statistical operations. I made an object(gene_data) of GeneExpressionData class as
a parameter of statisticalAnalysis class. Also, you can find gene values that are above the threshold that the user wants.
#### Attributes:
gene_data: An object of GeneExpressionData class.
#### Methods:
1. calculate_mean(gene): Calculate the mean expression of a specific gene.
2. calculate_sd(gene): Calculate the standard deviation of expression values for a specific gene.
3. calculate_median(gene): Calculate the median expression value for a specific gene.
4. calculate_differential(gene): Calculate the difference in mean expression of a specific gene (normal mean - HCC mean).
5. above_threshold(gene, threshold): filter the gene expressions above the threshold with its sample name.
### AnalysisReport
#### purpose:
Manages the display and output of analysis results in a suitable format.

#### Attributes:
destination: Output destination for results (screen or file path).
#### Methods:
display(analysis, gene, threshold): Performs the analysis for one gene, and displays or saves the results.

## Contact
- Author: Ali Akhlaghi
- Email: a.akhlaghi@st.hanze.nl
