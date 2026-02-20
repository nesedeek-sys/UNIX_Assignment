## Maize Data Processing
# UNIX Assignment - Data Processing Workflow

## Data Inspection

### fang_et_al_genotypes.txt
**Commands used:**
bash
ls -lh fang_et_al_genotypes.txt
wc -l fang_et_al_genotypes.txt
head -n 1 fang_et_al_genotypes.txt | awk '{print NF}'
head -n 3 fang_et_al_genotypes.txt | cut -f 1-10 | column -t


**Results:**
 **File size:** 11M (11 megabytes)
 **Number of lines:** 2,783 lines (1 header + 2,782 samples)
 **Number of columns:** 986 columns

**File structure:**

Sample_ID  JG_OTU    Group  abph1.20  abph1.22  ae1.3  ae1.4  ae1.5  an1.4  ba1.6
SL-15      T-aust-1  TRIPS  ?/?       ?/?       T/T    G/G    T/T    C/C    ?/?
SL-16      T-aust-2  TRIPS  ?/?       ?/?       T/T    ?/?    T/T    C/C    A/A

### snp_position.txt

**Commands used:**
bash
ls -lh snp_position.txt
wc -l snp_position.txt
head -n 1 snp_position.txt | awk '{print NF}'
head -n 5 snp_position.txt | column -t


**Results:**
 **File size:** 81K (81 kilobytes)
 **Number of lines:** 984 lines (1 header + 983 SNPs)
 **Number of columns:** 15 columns

**File structure:**

SNP_ID    cdv_marker_id  Chromosome  Position   alt_pos  mult_positions  amplicon  cdv_map_feature.name  gene  candidate/random  Genaissance_daa_id  Sequenom_daa_id  count_amplicons  count_cmf  count_gene
abph1.20  5976           2           27403404   abph1    AB042260        abph1     candidate             8393  10474             1                   1                1
abph1.22  5978           2           27403892   abph1    AB042260        abph1     candidate             8394  10475             0                   0                0
ae1.3     6605           5           167889790  ae1      ae1             ae1       candidate             8395  10477             1                   1                1
ae1.4     6606           5           167889682  ae1      ae1             ae1       candidate             8396  10478             1                   1                1
```


## Data Processing Workflow


### First step: Extract Maize Samples

#Extract only samples from maize groups (ZMMIL, ZMMLR, ZMMMR) from the genotype file.
bash
grep -E "ZMMIL|ZMMLR|ZMMMR" fang_et_al_genotypes.txt > maize_genotypes.txt


**header line:**
bash
head -n 1 fang_et_al_genotypes.txt > header.txt
cat header.txt maize_genotypes.txt > temp.txt
mv temp.txt maize_genotypes.txt

### Step 2: Transpose Maize Data

#Transpose the data so that SNPs become rows and samples become columns.
bash
awk -f transpose.awk maize_genotypes.txt > transposed_maize.txt

### Step 3: Prepare SNP Position File

#Extract only the needed columns (SNP_ID, Chromosome, Position) from the position file.
bash
cut -f 1,3,4 snp_position.txt > snp_position_trimmed.txt

### Step 4: Sort Files for Joining

Both files must be sorted by SNP_ID (column 1) before joining.
bash
sort -k1,1 snp_position_trimmed.txt > sorted_snp_position.txt
sort -k1,1 transposed_maize.txt > sorted_transposed_maize.txt

### Step 5: Join Files

#Combine the position data with genotype data using SNP_ID as the key.
bash
join -1 1 -2 1 -t $'\t' sorted_snp_position.txt sorted_transposed_maize.txt > maize_joined.txt

### Step 6: Create Output Directories
bash
mkdir -p maize_output/increasing
mkdir -p maize_output/decreasing

### Step 7: Create Chromosome Files with Increasing Position
#I chose to run the loop because it is easier
#For each chromosome (1-10), extract SNPs and sort by increasing position. Missing data remains encoded as "?".
bash
for chr in 1 2 3 4 5 6 7 8 9 10; do
  awk -v chr="$chr" '$2 == chr' maize_joined.txt | \
    sort -k3,3n > maize_output/increasing/maize_chr${chr}_increasing.txt
  echo "Created maize_chr${chr}_increasing.txt"
done

***Basically I repeated the same steps with a small change

### Step 8: Create Chromosome Files with Decreasing Position

for chr in 1 2 3 4 5 6 7 8 9 10; do
  awk -v chr="$chr" '$2 == chr' maize_joined.txt | \
    sort -k3,3nr | \
    sed 's/?/-/g' > maize_output/decreasing/maize_chr${chr}_decreasing.txt
  echo "Created maize_chr${chr}_decreasing.txt"
done

### Step 9: Create Unknown Position File

#Extract all SNPs with unknown chromosome positions.
bash
awk '$2 == "unknown"' maize_joined.txt > maize_output/maize_unknown_position.txt

### Step 10: Create Multiple Positions File

#Extract all SNPs with multiple chromosome positions.
bash
awk '$2 == "multiple"' maize_joined.txt > maize_output/maize_multiple_positions.txt

***** 
I repeated the same steps for the teosinte files.
*****

