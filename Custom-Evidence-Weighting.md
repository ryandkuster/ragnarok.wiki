## Custom Evidence Weighting Explanation and Tutorial

#### So you want to add more evidence to your genome annotations! Here's how to configure a Mikado2 transcript selection weighting file to prioritize specific types of annotation evidence on a tool-by-tool basis.

#### Ragnarok has several options for tuning transcript model scoring, but this section focuses on the TSV parsed via the `--design` flag.

From our [Guide to Optimizing Annotation Evidence](https://github.com/ryandkuster/ragnarok/wiki/Guide-to-Optimizing-Annotation-Evidence):

> This TSV file allows you to adjust the weights of your lines of extrinsic evidence during mikado transcript selection.These weights are applied statically AFTER mikado's scoring algorithm.

> By default, we heavily upweight RNAseq (Stringtie) and protein (Miniprot) evidence over Helixer's ab initio annotations.

> The net effect of our default evidence weighting strategy is that sites with extrinsic-evidence-based transcript models (RNA and protein evidence) will be selected when in competition with ab initio prediction from Helixer. Thus, a helixer model must drastically outperform extrinsic-evidence-based transcript models to be selected. Sites with ONLY ab initio annotations will naturally be represented solely by those gene models. 

*** 

### Required Aliases for running Ragnarok in Consensus Mode

| Tool | Alias |
| - | - |
| hx_um | Helixer (Unmasked Genome) |
| hx  | Helixer (Masked Genome) |
| st | Stringtie |
| tr | Transdecoder |
| mp | Miniprot |

*** 

### Mikado2 Evidence Weighting TSV Structure for Ragnarok:
| File Location (Required) | File Alias (Required) | Strand-specific Evidence (Boolean) (Required) | Post-transcript scoring bonus weight (Optional) | Trusted Reference Annotation (Boolean) (Optional) | Exclude redundant models (Boolean) (Optional) |
| - | - | - | - | - | - |
| MUST REMAIN BLANK | hx_um | True | 1 | False | False |
| MUST REMAIN BLANK | hx | True | 0 | False | False |
| MUST REMAIN BLANK | st | True | 10 | False | True |
| MUST REMAIN BLANK | tr | False | -0.5 | False | False |
| MUST REMAIN BLANK | mp | True | 10 | False | False |
| `/your/file/path` | `alias` | bool | Suggested values: `0 to 10` | bool | bool |

> [!NOTE]
> **Scoring Note:** _Generally, the score of "good" genes models are approximately 20-30. Thus, +10 adds a ~30-50% bonus score to models from more trusted lines of evidence AFTER transcript model scoring by Mikado2. Negative weighting should be used with caution, but models are only removed if their scores drop below 0._

More information can be found in the Mikado2 documentation here: [Mikado2 Documentation](https://mikado.readthedocs.io/en/stable/Tutorial/)

*** 

### Real-world Weighting File Example:

```
	hx_um	True	1	False	False
	hx	True	0	False	False
	st	True	10	False	True
	tr	False	-0.5	False	False
	mp	True	10	False	False
```

*** 

### For clarity, the exact structure of this file is:
```
\thx_um\tTrue\t1\tFalse\tFalse
\thx\tTrue\t0\tFalse\tFalse
\tst\tTrue\t10\tFalse\tTrue
\ttr\tFalse\t-0.5\tFalse\tFalse
\tmp\tTrue\t10\tFalse\tFalse
```

*** 
