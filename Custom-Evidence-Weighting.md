### Custom Evidence Weighting

So you want to add more evidence to your genome annotations! Here's how to configure a mikado2 transcript selection weighting file.

From our [Guide to Optimizing Annotation Evidence](https://github.com/ryandkuster/ragnarok/wiki/Guide-to-Optimizing-Annotation-Evidence):

> This TSV file allows you to adjust the weights of your lines of extrinsic evidence during mikado transcript selection. These weights are applied statically AFTER mikado's scoring algorithm. By default, we heavily upweight RNAseq and protein evidence over helixer's ab initio annotations. The net effect of our default evidence weighting strategy is that sites with extrinsic-evidence-based transcript models (RNA and protein evidence) will be selected when in competition with ab initio prediction from Helixer. Thus, a helixer model must drastically outperform extrinsic-evidence-based transcript models to be select. Sites with ONLY ab initio annotations will naturally be represented solely by those gene models.

Mikado2 Evidence Weighting TSV Structure:
| Path to GFF/GTF | GFF/GTF Abbreviation | Post-transcript scoring bonus weight | | |
| - | - | - | - | - |
| | | | |
| | | | |

> [!NOTE]
> _Generally, the score of "good" genes models are approximately 20-30. Thus, +10 adds a ~30-50% bonus score to models from more trusted lines of evidence AFTER transcript model scoring by Mikado2. Negative weighting should be used with caution, but models are only removed if their scores drop below 0._

More information can be found here: [Mikado2 Documentation](https://mikado.readthedocs.io/en/stable/Tutorial/)

Here's a real-world example:

```
	hx_um	True	1	False	False
	hx	True	0	False	False
	st	True	10	False	True
	tr	False	-0.5	False	False
	mp	True	10	False	False
```