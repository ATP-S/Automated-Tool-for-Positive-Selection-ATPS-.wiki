# Wiki content

The flowchart below explains briefly how the program works:

In the figure, we start with filling arguments from the table below depending on the preferred pipeline, the user chooses specie/s, gene/s, target specie/s, and the preferred MSA tool. The user could also state that they have a ready input file, in such case the fetch step will be skipped and it will start directly at MSA step.
- Note: Multiple sequence alignment (MSA) uses one of three most used software aligners (MAFFT, MUSCLE, ClustalO)


### Input
* File format and sources for manual input
  The expected file formats for manual inputs are currently limited to **.FASTA**.
* Automated Data acquisition
  If the user decided to run the program automatically from start to finish, they should not worry about the input file format as APSP handles it.

### Arguments
The passed arguments in APSP are as straightforward as they can be. you pass the gene or protein name, the specie or a list of species, and the maximum number of data acquired in the first step.

| Argument  |  Function | Mandotry  |
|---|---|---|
| -i  | Enter Gene or protein name. Alternatively, you can enter your FASTA file name and location here |  **Yes**|
|  -s |  Pass specie name or a list of species |  **Yes**|
| -c  | Amount of Data collected  | **No** (Default 100)  |
| -t  |  Thread count |  **No** (Default is full utilization) |
|  -o |  Location and the name of your final output file  | **Yes**  |

After passing the arguments from the table above, you will be presented with a choice of which Multiple Sequence Alignment (MSA) tool to work within the next step. We offer: Muscle, ClustalO, and MAFFT. Simply type which of them you want and the program will continue 

### Examples


**_You can ignore specifying thread count and the amount of data collected as they are optional. Also, species must be passed between square brackets even if it isn't a list._**

1. **-i** P53 **-s** [mammlia] **-o** ~/Home/Downloads

2. **-i** P16 **-s** [Mammlia, Sus Sucrofa, Bos Taurus] **-c** 1000 **-t** 45 **-o** Home/APSP/test

### Output
* Tree visualization
A file for tree visualization will be created in the desired -o (Output) location.
* Result table
An excel sheet for the positively selected genes will be created in the desired -o (Output) location.