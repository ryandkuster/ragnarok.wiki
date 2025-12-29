## Tips, Tutorials, and Troubleshooting

_Disclaimer: Ragnarok is under active development, so please report bug in the issues tab! We also welcome suggested improvements to the pipeline and its documentation!_

Here are some common errors and general tips based on user experience:

| Topic | Details |
| :--- | :--- |
| **Stringtie data limits** | On our servers, Stringtie tends to perform best under ~350Gb of input RNAseq. If you exceed this amount, we expect that it will take greater than 24 hours to run, so please plan accordingly. |
| **Managing the `work` directory** | Nextflow will produce a very large work directory in your results directory. Once you feel confident in your final results, we recommend removing the `work` directories. Do NOT remove your `work` directories until you are certain that you will not want to re-run the pipeline using Nextflow's `resume` functionality. |
| **Resume in Nextflow** | By default, when changing input parameters Ragnarok will recover and `resume` from its `work` directory, so that steps of the pipeline without changes, e.g., adapter trimming, are not repeated between runs. This is an excellent time-saver for tweaking input weights. |
| **Choosing to annotate a masked or unmasked genome** | By default, Ragnarok annotates a **hardmasked** genome using EDTA, which has improved annotations in repetitive regions in some species. We recommend that you evaluate your final annotation results versus the `publish/mikado/mikado_in/mikado_prepared.gtf` file. |
| **Helixer produces different gene models in masked versus unmasked annotations** | Helixer's evidence window is influenced by the masking of repetitive elements, so you may experience minor differences in gene presence-absence when annotating a masked versus unmasked genome. |
| **Using custom evidence weights** | The `mikado_conf.tsv` is designed to prioritize evidence-based predictions over _ab initio_ predictions (Helixer). When evaluating what the evidence for a given gene model is, make sure to refer to the `publish/mikado/mikado_in/mikado_prepared.gtf` file. Just because Helixer is selected as the "best" model, does not mean it was the only evidence for that gene! |
| **Plant R-gene annotation** | We incorporated an optional step for `FindPlantNLRs` in Ragnarok to assist with annotating these difficult--yet complex and impactful--genes. However, we have observed that Helixer generally performs well for predicting most NLRs. It is important to note that *most* RNAseq annotation sets will not provide a comprehensive, evidence-based annotation for plant R-genes due to their tight regulation and inducible expression. Thus, Helixer may be the sole source of gene models for many of these genes. |
| **Streamlining the ENTAP step** | It is advantageous (but not required) to pre-download the ENTAP database and pass the file path to Ragnarok via the `--entap_db` flag. For more information, see our tutorial here: https://github.com/ryandkuster/ragnarok/wiki/Setting-up-a-persistent-EnTAP-database |


***

### Tutorials:
1. Installing Nextflow and Apptainer: https://github.com/ryandkuster/ragnarok/wiki/Installing-Nextflow-and-Apptainer
2. Setting up a pre-downloaded ENTAP database: https://github.com/ryandkuster/ragnarok/wiki/Setting-up-a-persistent-EnTAP-database
3. Adapting Ragnarok for non-plant-usage*: https://github.com/ryandkuster/ragnarok/wiki/Considerations-for-non%E2%80%90plant-annotations

*_Please note that Ragnarok remains unvetted on non-plant organisms. If you choose to use Ragnarok for non-plants, please proceed with caution!_