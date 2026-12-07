# Rfam Database Queries and Bash Scripts

This repository holds two small exercises:

1. `Rfam_data.py`: Python queries against the public Rfam MySQL database.
2. `bash.sh`: a Bash script that downloads the AMFI mutual fund NAV file and saves the scheme name and net asset value of each scheme to `output.csv`.

## Part 1: Rfam MySQL queries in Python

The queries run against the public Rfam MySQL database (`mysql-rfam-public.ebi.ac.uk`), described at https://docs.rfam.org/en/latest/database.html. Rfam is a collection of RNA families with data on the structure, function and evolution of RNA molecules.

### Questions answered

- How many types of tiger are in the `taxonomy` table, and what is the `ncbi_id` of the Sumatran tiger? (The query uses the biological name, Panthera tigris.)
- Which columns can be used to join the tables in the database?
- Which type of rice has the longest DNA sequence? (The query uses the `rfamseq` and `taxonomy` tables.)
- Give a query that paginates family names and their longest DNA sequence lengths, in descending order of length, for families with a sequence length greater than 1,000,000. Return page 9 at 15 results per page. (The result holds the family accession ID, the family name and the maximum length.)

### Assumption

A column "connects" tables when it appears in two or more tables.

### Code

`Rfam_data.py` defines a `RfamDatabase` class. Its constructor takes `host`, `user`, `port` and `database` and opens a connection with `mysql.connector`. The class has these methods:

- `count_of_different_types_of_species(species)`: counts the distinct taxonomy entries whose species name matches `species`.
- `ncbi_id(species)`: returns the NCBI ID for `species`.
- `type_of_species_with_longest_dna_sequence(species)`: returns the type of `species` with the longest DNA sequence.
- `get_common_columns()`: returns, for each pair of tables, the column names they share, as a list of tuples (table, table, columns).
- `get_paginated_families(page_num=9, page_size=15)`: returns one page of families with a maximum DNA sequence length greater than 1,000,000, sorted by length in descending order, as tuples of Rfam ID, description and length.

### Requirements

- Python 3
- `mysql-connector-python` (`pip install mysql-connector-python`)

### Usage

```
python Rfam_data.py
```

### Output

```
Count of different type of species of panthera tigris in taxonomy table : 8
-------------------------------------------------------------------------------------------------------------------
NCBI ID of Sumatran Tiger : 9695
-------------------------------------------------------------------------------------------------------------------
Common columns between all pairs of tables(printing first 10 rows):
_annotated_file:_family_file cm rfam_acc seed
_annotated_file:_overlap_membership rfam_acc
_annotated_file:_post_process rfam_acc
_annotated_file:alignment_and_tree rfam_acc
_annotated_file:clan_membership rfam_acc
_annotated_file:database_link rfam_acc
_annotated_file:dead_family rfam_acc
_annotated_file:family rfam_acc
_annotated_file:family_author rfam_acc
_annotated_file:family_literature_reference rfam_acc
-------------------------------------------------------------------------------------------------------------------
Types of species with longents DNA in Oryza sativa : Oryza sativa Indica Group
-------------------------------------------------------------------------------------------------------------------
Paginated Data query that will return the page.no-9 when there are 15 results per page
SNORD50 Small nucleolar RNA SNORD50 541556283
SNORA15 Small nucleolar RNA SNORA15 541556283
SNORD83 Small nucleolar RNA SNORD83 541556283
SNORA51 Small nucleolar RNA SNORA51 541556283
SNORD78 Small nucleolar RNA SNORD78 541556283
mir-186 microRNA mir-186 541556283
SNORD39 Small nucleolar RNA SNORD55/SNORD39 541556283
mir-135 mir-135 microRNA precursor family 541556283
SNORD66 Small nucleolar RNA SNORD66 541556283
mir-144 microRNA mir-144 541556283
mir-10 mir-10 microRNA precursor family 541556283
mir-148 mir-148/mir-152 microRNA precursor family 541556283
SNORD48 Small nucleolar RNA SNORD48 541556283
mir-193 microRNA mir-193 541556283
snoZ17 Small nucleolar RNA Z17 541556283
-------------------------------------------------------------------------------------------------------------------
```

## Part 2: Bash script for AMFI NAV data

`bash.sh` reads https://www.amfiindia.com/spages/NAVAll.txt and writes the "Scheme Name" and "Net Asset Value" fields to `output.csv`.

### How the script works

1. `wget -qO-` downloads the file and writes it to standard output, which the script stores in a variable.
2. `head -n 1` takes the header line, and `awk -F ';'` finds the positions of the "Scheme Name" and "Net Asset Value" fields. The script stores them in `SCHEME_POS` and `ASSET_POS`.
3. A second `awk` command prints those two fields, separated by a comma, for each line that has enough fields. Lines with fewer fields (blank lines and section headings) are skipped.
4. The result is written to `output.csv`, and the script prints a confirmation message.

### Usage

```
bash bash.sh
```

The repository includes a sample `output.csv`.
