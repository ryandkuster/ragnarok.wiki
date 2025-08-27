## EnTAP

You'll want to consider the contents of your entap_run file. For example, to annotate insects, the default `assets/template_entap_run.params` will not work to your favor:

```
database=uniprot_sprot, refseq_plant
contam=insecta,fungi,bacteria
```

Choose your contaminant sources carefully, and be sure to use the existing EnTAP databases listed [here](https://entap.readthedocs.io/en/latest/Getting_Started/Configuration/configuration.html#preparing-your-reference-diamond-databases).

For example, with insect a `.params` file might be:

```
database=uniprot_sprot, refseq_invertebrarte
contam=fungi,bacteria
```
