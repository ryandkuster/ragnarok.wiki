# Overview

While RAGNAROK was designed for plant annotation, some users may want to apply it to other taxa. In short, if you choose to do so, the following parameters will *need to be modified for your organism*.
- --scoring
- --homology
- --lineage
- --subseq_len
- --entap_run
- --busco_db


## Mikado

You'll need to provide the closest scoring file possible for the `--scoring` parameter, selecting from the existing Mikado [scoring files](https://github.com/EI-CoreBioinformatics/mikado/tree/master/Mikado/configuration/scoring_files).

The `--homology` parameter is typically a vetted set of proteins for your organism. For example you may head over to [UniProt](https://www.uniprot.org) and download a reviewed fasta of SProt proteins.

For example:

```
--homology uniprotkb_taxonomy_id_50557_AND_reviewe_2025_08_27.fasta.gz
```

## Helixer

You'll need to find an existing helixer model fit to your organism. An updated list can be found at
[Zenodo](https://zenodo.org/records/10836346). Use the full link to the file, for example:

```
--lineage https://zenodo.org/records/10836346/files/invertebrate_v0.3_a_0600.h5
```

Additionally, check the [helixer documentation]() for the best setting for the "subsequence-length" parameter. For example, in insect one might use:

```
--subseq_len 213840
```

## EnTAP

You'll want to consider the contents of your `--entap_run` file. For example, to annotate insects, the default `assets/template_entap_run.params` will be suboptimal based on both database and contam:

```
database=uniprot_sprot, refseq_plant
contam=insecta,fungi,bacteria
```

Choose your contaminant sources carefully, and be sure to use the existing EnTAP databases listed [here](https://entap.readthedocs.io/en/latest/Getting_Started/Configuration/configuration.html#preparing-your-reference-diamond-databases).

For example, with insect a `.params` file might be:

```
database=uniprot_sprot, refseq_invertebrate
contam=fungi,bacteria
```

## BUSCO

BUSCO supports many taxonomic groups at varying levels. Check out the [BUSCO archive](https://busco-archive.ezlab.org/data/lineages/) or run the following to see a comprehensive list:

```
apptainer exec docker://quay.io/biocontainers/busco:5.8.2--pyhdfd78af_0 busco --list-datasets
```

A list of dbs as of 2025-08-27 are available for convenience in `assets/list_of_busco_dbs.txt`.

To continue with an insect example:

```
--busco_db insecta_odb12
```

