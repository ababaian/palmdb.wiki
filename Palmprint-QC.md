## Quality control for palmprints and `palm_annot`

### Poly-A

**Cause**

Several palmprints contained runs of `A`s within them, which is not biologically correct. It turned out to be a bug within `palmscan2`, where `N` sites where incorrectly translated as `A`s instead of `X`s.

**Example**

```
>u294390
IENDLSRNDSTQTTWMRKYEAMFYHKLGATKWWVREFVKNTSVDVWTRFGISAHIEGQRWSGEVPTTPGNGHTNXAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAISPKLGXLSRFQXYTVKHKSVNVWTRFGISATIEGQRWSGEVPTTPGNGHTN
ACHILSYLPEVGVTESVSVVYGDDRSE
```

**Resolution**

[https://github.com/rcedgar/palmscan2/commit/708ab8b4f38c0395af0502026301cd9e51629bdc](Bug fixed). Marked as `PALM_ANNOT_BUG`.

### Single X residues

**Cause**

Low QC reads or missing loci from sequence libraries end up being annotated as `X`s (any residue).

**Example**

```
>SRR5252356 NODE_135_length_1048_cov_6.653333
FCFDLSAATDRVPAILQRDIISMVLNKEQSIFSQI\*YELLVHRDWYHGFEKHNPGTPIRYAVGQPMGALSS\*GMLALTHHIIVQVAAIRVGKHRFSAYALLGDDIVI
```

May end up as something like:

```
>u211088
FCFDLSAATDRVPAILQRDIISMVLNKEQSIFSQIXYELLVHRDWYHGFEKQNPGTPIRYAVGQPMGALSSXGMLALTHHIIVQVAAIRVGKHRFSAYALLGDDIVI
```

**Resolution**

Many examples of this were picked manually and traced them back to their origin, at some point the chain of provenance breaks and we do not really know from where/why do these single-spot Xs show up.

Current solution is to rebuild palmdb v2 and evaluate the prevalence of these spots agaib.

Marked as `NO_PROVENANCE` for the moment being.

### Runs of X residues

**Cause**

Several palmprints show runs of consecutive `X` residues of varying length (from 2 to 50+). These regions could be the result of either low quality read regions from the data source or gaps in the sequence which have not been resolved but annotated (properly?) as `X`s.

**Example**

```
>u35280
LYTDVSQWDASQHNTEPYRSAWINAIEEARQELTIRKVDEPTVAGMNVLDKMKDIQQMLLNSDLIVESRGSNRAXXXXXXXXXVASGEKTTKIGNSYANVALITTVLAKIEQQIPDLRVTHLRVDGDDNVI
```

**Resolution**

Some on the palmprints manually inspected turned out to show `NO_PROVENANCE`.

With the regards to the others, all palmprints with X-runs in them were aggregated and counted to get a sense of their distribution. A run of **5 or more** Xs in a sequence was arbitrarily chosen as the treshold to exclude them from being a valid palmprint; about 0.01% of the total number of palmprints found in palmdb2 fir this criteria and are such marked as `BIG_GAP`.

### Presumed Indels, Sequence Repeats, ...

**Cause**

Biological processes typically rearrange genomic sequences by adding, removing and duplicating pieces of it. This could happen within or around the boundaries of where the `A`, `B` and `C` domains are present, leading to the incorrect annotation and clustering of these domains.

**Situation A. Domain ambiguity.**

<img src="img/palmprint_qc_a.png" width="800">

Two "valid" palmprints, as reported by `palm_annot`; but only one of the `C` domains could be functionally active\*. Which one is the true positive and which one is the false positive?

*\* disregarding domain promiscuity, which could well be a thing*

**Situation B. Centroid ambiguity.**

<img src="img/palmprint_qc_b.png" width="800">

<br/>

A collection of palmprints clustered together. Which one is the appropriate centroid? `b)` could be assigned as such, based only on sequence, but this may not be biologically significant as some of those domains may be false positives or spurious.

**Example**

...

**Resolution**

...

## Error Codes

* `BIG_GAP`
  Tag for palmprints where a large run of `X`s is found within and it is, thus, discarded as non-informative.

* `NO_PROVENANCE`
  Tag for palmprints for which the original (or an unambiguous) sequence origin cannot be found.

* `PALM_ANNOT_BUG`
  Tag for palmprints that were erroneously annotated due to a bug in the code of the `palm_annot` tool.
