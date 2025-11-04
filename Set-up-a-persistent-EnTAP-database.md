## Pre-configure EnTAP database

The parameter `entap_db` defines a full path to a pre-made EnTAP configured database, which can be very helpful if you need to use the same database multiple times without re-downloading each time.

Here are the steps to follow *outside of the pipeline* to prepare your database.

First, you'll need a copy of the entap_config.ini and entap_run.params files. Simply copy the ragnarok templates from `assets` to your working directory and rename them.

```
mkdir entap_db
cd entap_db

cp ~/nextflow/ragnarok/assets/template_entap* .
mv template_entap_run.params entap_run.params
mv template_entap_config.ini entap_config.ini
```

If you want fasta references other than the default refseq plants and uniprot sprot files, follow the [EnTAP documentation](https://entap.readthedocs.io/en/latest/Getting_Started/Configuration/configuration.html) to update the entap_run.params file as needed (see notes below if you want to manually download fastas). You shouldn't need to update the entap_config.ini file for this approach.

Now run the configuration step of EnTAP.

```
mkdir -p entap_db

apptainer exec -B $PWD docker://plantgenomics/entap:2.3.0 \
    EnTAP \
        --config \
        --run-ini ./entap_run.params \
        --entap-ini ./entap_config.ini \
        --out-dir entap_db \
        -t 24 
```

If this step succeeded, you should now be able to provide the path to `entap_db` to the RAGNAROK pipeline.


## Manually download database fastas

If you need to manually download the fasta files to make your own database, here's an example of that with the refseq plants and uniprot sprot files. You'll do this before the config step above.

```
mkdir -p ref
mkdir -p tmp

wget -r -A '*.protein.faa.gz' ftp://ftp.ncbi.nlm.nih.gov/refseq/release/plant -P ./tmp --no-host-directories --no-directories
zcat ./tmp/*.gz > ref/refseq_plant.faa
rm -rf ./tmp

wget -O ref/uniprot_sprot.fasta.gz ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot.fasta.gz
gunzip ref/uniprot_sprot.fasta.gz
```

Before running the config step of EnTAP, you'll want to first provide the full paths to the fasta files (uncompressed) in your entap_run.params file. For example:

```
database=/path/to/fasta_a.fna, /path/to/fasta_b.fna
```
