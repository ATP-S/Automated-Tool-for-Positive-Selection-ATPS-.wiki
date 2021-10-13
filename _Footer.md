# Wiki content

### Who is it for?

### How it works?
The flowchart below explains briefly how the program works:

In the figure, we start with filling arguments from the table below depending on the preferred pipeline, the user chooses specie/s, gene/s, target specie/s, and the preferred MSA tool. The user could also state that they have a ready input file, in such case the fetch step will be skipped and it will start directly at MSA step.
- Note: Multiple sequence alignment (MSA) uses one of three most used software aligners (MAFFT, MUSCLE, ClustalO)


### Input
* To input your own **.FASTA** file manually, you need it in a specific format to work, we will provide you with it in this >link<.
* If you prefer to conduct your research using a fetched input, then the program will fetch the most accurate, highest-scoring, and longest(Not spliced) isoform of your gene.

### Arguments
Check the table below:

| Argument  |  Function | Mandotry  |
|---|---|---|
| -i  | Enter Gene or protein name. Alternatively, you can enter your FASTA file name and location here |  **Yes**|
|  -s |  Pass specie name or a list of species |  **Yes**|
| -c  | Amount of Data collected  | **No** (Default 100)  |
| -t  |  Thread count |  **No** (Default is full utilization) |
|  -o |  Location and the name of your final output file  | **Yes**  |


### Example for a test run