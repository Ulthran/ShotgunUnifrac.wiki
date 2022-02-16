In this example we'll be building two trees using the `secE` and `secG` genes for ten bacterial species. After cloning this repo onto our local machine and navigating to its directory, we need to install the prerequisite programs for running this pipeline (`conda` and `snakemake`, you can follow the guides linked in the README to do this). Next, we need two files to input to the pipeline, a list of taxon ids representing our bacterial species and a list of genes to build trees from. You can put these files anywhere, I usually put them in `workflow/data`, and they should look like this:

### workflow/data/EX_TXIDS.txt

```
7
9
11
14
17
19
21
23
24
25
33
```

### workflow/data/EX_GENES.txt

```
secE
secG
```

Once these are created, we're ready to run the pipeline:

`python run.py workflow/data/EX_TXIDS.txt workflow/data/EX_GENES.txt True`

Adding `True` on to the end will run tests first to make sure the pipeline is installed properly.

N.B. The first line in this script is `#!~/anaconda3/bin/ python3` which points it to a local python interpreter. If this is not where you have python installed, run `which python3` and then replace `~/anaconda3/bin/` with the output of that (if `python` is stuck on the end, remove that; e.g. if `which python3` outputs `/home/user/anaconda3/bin/python`, the first line of run.py should be `#~/home/user/anaconda3/bin/ python3`).

`run.py` should create two files, config.yml and run_assembly.txt and they should look something like this:

### config.yml

```
# Config file for tree building pipeline
# Genome accessions (NCBI)
IDS: ["GCF_001735525.1_ASM173552v1", "GCF_016406325.1_ASM1640632v1", "GCF_007197645.1_ASM719764v1", "GCF_900111765.1_IMG-taxon_2693429886_annotated_assembly", "GCF_001375595.1_Draft_genome_of_P._immobile_strain_E_DSM_1986_", "GCA_000009605.1_ASM960v1", "GCF_000020965.1_ASM2096v1", "GCF_000012885.1_ASM1288v1", "GCF_000010525.1_ASM1052v1", "GCF_000218545.1_ASM21854v1", "GCF_000378225.1_ASM37822v1", ]
# Genes to build trees from
GENES: ["secE", "secG", ]
```

### run_assembly.txt

```
assembly_accession	bioproject	biosample	wgs_master	refseq_category	taxid	species_taxid	organism_name	infraspecific_name	isolate	version_status	assembly_level	release_type	genome_rep	seq_rel_date	asm_name	submitter	gbrs_paired_asm	paired_asm_comp	ftp_path	excluded_from_refseq	relation_to_type_material	asm_not_live_date
GCF_001735525.1	PRJNA224116	SAMN05384437	MCBT00000000.1	representative genome	23	23	Shewanella colwelliana	strain=CSB03KR		latest	Scaffold	Major	Full	2016/09/19	ASM173552v1	Chonnam National University	GCA_001735525.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/735/525/GCF_001735525.1_ASM173552v1			na
GCF_016406325.1	PRJNA224116	SAMN17120581		representative genome	24	24	Shewanella putrefaciens	strain=ATCC 8071		latest	Complete Genome	Major	Full	2020/12/27	ASM1640632v1	Ocean University of China	GCA_016406325.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/406/325/GCF_016406325.1_ASM1640632v1		assembly from type material	na
GCF_007197645.1	PRJNA224116	SAMN12272628	VKGK00000000.1	representative genome	25	25	Shewanella hanedai	strain=JCM 20706		latest	Contig	Major	Full	2019/07/20	ASM719764v1	Third Institute of Oceanography, State of Oceanic Administration	GCA_007197645.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/007/197/645/GCF_007197645.1_ASM719764v1		assembly from type material	na
GCF_900111765.1	PRJNA224116	SAMN05443572	FOIB00000000.1	representative genome	33	33	Myxococcus fulvus	strain=DSM 16525		latest	Scaffold	Major	Full	2016/11/01	IMG-taxon 2693429886 annotated assembly	DOE - JOINT GENOME INSTITUTE	GCA_900111765.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/900/111/765/GCF_900111765.1_IMG-taxon_2693429886_annotated_assembly		assembly from type material	na
GCF_001375595.1	PRJNA224116	SAMEA3309515	CVJQ00000000.1	representative genome	31967	21	Phenylobacterium immobile (ATCC 35973)	strain=(strain E)		latest	Contig	Major	Full	2015/04/06	Draft genome of P. immobile strain E (DSM 1986)	Institute of Technical Biochemistry	GCA_001375595.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/375/595/GCF_001375595.1_Draft_genome_of_P._immobile_strain_E_DSM_1986_			na
GCA_000009605.1	PRJNA245	SAMD00061095		na	107806	9	Buchnera aphidicola str. APS (Acyrthosiphon pisum)		Tokyo1998	latest	Complete Genome	Major	Full	2004/05/11	ASM960v1	Rikken GSC	GCF_000009605.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/009/605/GCA_000009605.1_ASM960v1			na
GCF_000020965.1	PRJNA224116	SAMN02603928		representative genome	309799	14	Dictyoglomus thermophilum H-6-12	strain=H-6-12; ATCC 35947		latest	Complete Genome	Major	Full	2008/09/26	ASM2096v1	The J. Craig Venter Institute	GCA_000020965.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/020/965/GCF_000020965.1_ASM2096v1		assembly from type material	na
GCF_000012885.1	PRJNA224116	SAMN02598295		representative genome	338963	19	Syntrophotalea carbinolica DSM 2380	strain=DSM 2380		latest	Complete Genome	Major	Full	2006/03/30	ASM1288v1	DOE Joint Genome Institute	GCA_000012885.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/012/885/GCF_000012885.1_ASM1288v1		assembly from type material	na
GCF_000010525.1	PRJNA224116	SAMD00060925		representative genome	438753	7	Azorhizobium caulinodans ORS 571	strain=ORS 571		latest	Complete Genome	Major	Full	2007/10/16	ASM1052v1	University of Tokyo	GCA_000010525.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/010/525/GCF_000010525.1_ASM1052v1		assembly from type material	na
GCF_000218545.1	PRJNA224116	SAMN02232005		representative genome	593907	11	Cellulomonas gilvus ATCC 13127	strain=ATCC 13127		latest	Complete Genome	Major	Full	2011/06/15	ASM21854v1	US DOE Joint Genome Institute	GCA_000218545.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/218/545/GCF_000218545.1_ASM21854v1		assembly from type material	na
GCF_000378225.1	PRJNA224116	SAMN02440991	ARJW00000000.1	representative genome	1122236	17	Methylophilus methylotrophus DSM 46235 = ATCC 53528	strain=ATCC 53528		latest	Scaffold	Major	Full	2013/04/23	ASM37822v1	DOE Joint Genome Institute	GCA_000378225.1	identical	https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/378/225/GCF_000378225.1_ASM37822v1		assembly from type material	na
```

Once these are created, the pipeline should run and generate a file called `RAxML_rootedTree.final` which looks something like this:

```
((19:0.689155,((21:0.416701,11:0.612116):0.114843,(7:0.455601,33:0.559914):0.039005):0.235916):0.202943, (17:0.616820,(((24:0.000002,9:1.098039):0.105191,(23:0.097124,25:0.127424):0.080545):0.422468,14:0.975004):0.048088):0.000000);
```