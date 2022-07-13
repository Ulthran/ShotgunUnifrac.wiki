NOTE: Docs have been moved to ReadTheDocs [here](https://shotgununifrac.readthedocs.io/en/latest/quickstart.html). This wiki will no longer be maintained/updated.

In this example we'll be building a phylogenetic tree for Escherichia coli, Buchnera aphidicola, Cellulomonas gilvus, Dictyoglomus thermophilum, and Methanobrevibacter smithii (a randomly selected group of gut bacteria plus Methanobrevibacter smithii as an outgroup for tree rooting). The first steps are to clone this repo onto your machine `git clone git@github.com:Ulthran/ShotgunUnifrac.git` and then install conda and snakemake (guides linked in README).

### CorGE collect_genomes & extract_genes

Next we want to prepare a list of the genomes we want to use to build our tree with. These genomes can come from NCBI or be stored locally, in this case we will get them all from NCBI with the following two files,

EX_TXIDS.txt

```
7
9
2173
```

EX_ACCS.txt

```
GCF_000218545.1
GCF_000020965.1
```

EX_TXIDS.txt contains three species level taxon ids, which correspond to Escherichia coli, Buchnera aphidicola, and Methanobrevibacter smithii, and EX_ACCS.txt contains two NCBI genome accessions, which correspond to Cellulomonas gilvus and Dictyoglomus thermophilum. Create these files on your machine and then run the following to install CorGE (Core Genes Extraction),

```
cd CorGE
pip install .
```

To collect our genomes from NCBI, 

```
CorGE collect_genomes --ncbi_species EX_TXIDS.txt --ncbi_accessions EX_ACCS.txt ./
```

This tells CorGE to gather the species listed in EX_TXIDS.txt and the accessions listed in EX_ACCS.txt from NCBI and put them in the current directory. By default it will choose 2173 as the outgroup, enter None to use a different outgroup. You can also use local files, just add `--local /path/to/files` where you have matching .faa/.fna pairs of genomes. Once you've collected genomes, it's time to extract SCCGs,

```
CorGE extract_genes ./
```

The ./ argument tells CorGE where to look for collected genomes from the previous step. We could also specify an output directory and tell the program to output nucleotide sequences instead of proteins. This step also writes a config.yml for the next step of the process.

### Tree building & merging

This is where we build trees based on each of the extracted genes and then merge them together. To do this,

```
snakemake all -c --use-conda --conda-prefix .snakemake/
```

This should create your output, a file called `RAxML_outgroupRootedTree.final`.

### tl;dr

Follow instructions to install [anaconda](https://docs.anaconda.com/anaconda/install/)/[miniconda](https://docs.conda.io/en/latest/miniconda.html) and [snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) then, 

```
git clone git@github.com:Ulthran/ShotgunUnifrac.git
cd ShotgunUnifrac
echo $'7\n9\n2173' > EX_TXIDS.txt
echo $'GCF_000218545.1\nGCF_000020965.1' > EX_ACCS.txt
cd CorGE
pip install .
cd ..
CorGE collect_genomes --ncbi_species EX_TXIDS.txt --ncbi_accessions EX_ACCS.txt ./
CorGE extract_genes ./
snakemake all -c --use-conda --conda-prefix .snakemake/
```

You should now have an output called `RAxML_outgroupRootedTree.final`.