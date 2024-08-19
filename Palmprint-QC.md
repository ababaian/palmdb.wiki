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
FCFDLSAATDRVPAILQRDIISMVLNKEQSIFSQI\*YELLVHRDWYHGFEKHNPGTPIRYAVGQPMGALSS\*GMLALT
HHIIVQVAAIRVGKHRFSAYALLGDDIVI
```

May end up as something like:

```
>u211088
FCFDLSAATDRVPAILQRDIISMVLNKEQSIFSQIXYELLVHRDWYHGFEKQNPGTPIRYAVGQPMGALSSXGMLALTHH
IIVQVAAIRVGKHRFSAYALLGDDIVI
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
LYTDVSQWDASQHNTEPYRSAWINAIEEARQELTIRKVDEPTVAGMNVLDKMKDIQQMLLNSDLIVESRGSNRAXXXXXX
XXXVASGEKTTKIGNSYANVALITTVLAKIEQQIPDLRVTHLRVDGDDNVI
```

**Resolution**

Some on the palmprints manually inspected turned out to show `NO_PROVENANCE`.

With the regards to the others, all palmprints with X-runs in them were aggregated and counted to get a sense of their distribution. A run of **5 or more** Xs in a sequence was arbitrarily chosen as the treshold to exclude them from being a valid palmprint; about 0.01% of the total number of palmprints found in the `palmdb2` table for this criteria and are such marked as `BIG_GAP`.

### Presumed Indels, Sequence Repeats, ...

**Cause**

Biological processes typically rearrange genomic sequences by adding, removing and duplicating pieces of it. This could happen within or around the boundaries of where the `A`, `B` and `C` domains are present, leading to the incorrect annotation and clustering of these domains.

**Situation A. Domain ambiguity.**

<img src="img/palmprint_qc_a.png" width="800">

Two "valid" palmprints, as reported by `palm_annot`; but only one of the `C` domains could be functionally active\*. Which one is the true positive and which one is the false positive?

*\* disregarding domain promiscuity, which could well be a thing*

**Situation B. Centroid ambiguity.**

<img src="img/palmprint_qc_b.png" width="800">

...

A collection of palmprints clustered together. Which one is the appropriate centroid? `b)` could be assigned as such, based only on sequence, but this may not be biologically significant as some of those domains may be false positives or spurious.

These artifacts could be singled out if we look at sequences that are clsutered together but differ significantly in length, further analysis is needed to single out if they're true or false positives.

**Example** (of sequence length dissimilarity, not an actual domain duplication)

```
>u598252 (length 1,139)
FDGGDMLLGVLKGFELVLTRVSQFYSTGRWDTLFHSESTYAKFDEMCRQVKVDYIKLRRHDPCINKHDLLVTIRDLIQQA
NNMISMASRLKLKDKAVVEVFSHLIELERLNSEISVKIDAQKPRETPYGMIVCGQSSVGKTSFLNCVHMYKEHLRGRKNA
SPQDIYIRNPEDAYWTNHDSTKTTIVVDDAANVRPQRVVGVDKTMNEIIFIVNCVQAMPPYADLADKGQNPLMNDLAVFS
TNVENLNIPLYFNCPLAVARRLPVKVELSVRPEFRVPGSHMLNSELVPDVSYPDVWCIKVSKCKVRPGEEELMCQNFVYE
TVGEFTLPQFLAWFKKDVTQHKKNQAGMIKSIESLAVVEFCSECDLPSNLCACQVEVQAGEESNTLLDALKVLAVYHGFT
FARGWVEMAVAQAAGLTTITLAELVTHVLVALVSQGMVMAAGVALVVVNRDEILSSAVTICKDFVISKVASTFTETREAA
VGSIAELGRKVHSLLGGTTKALVVLGLVTAAIGARVIYNHASSGDQADMIGFKPVSKNERESVWKKDEYPLSNFDIPRQT
GSLRTLGLDEQVNFLARNICHNNAQSLTDPTRGVVSSMLCVKGNVFIGCGHTIPEKRSQNMKMVWQEGTKGVTANHDVNF
DSTARRKVNTDLYTYFITDAQPRKSCEELFMPRVFSSKGKKFDGVLVGRNKDGKVYTNMVYECEFKKTSFDGETFDSWVP
AKCERKTVRGDCGSVLLLFTHSGPMIAGFHRLLFENFFSWHIAITACHREDLPDLSNVVGRGDPKLDSPSSRFGELQALH
PNSHVRFIESDLRAEVFGSFNVWRSEHRSKMRKTVFYDDLVAQGIDPQMLPAVMSGWKADQRNLKKLTTNNVQINEVILR
AAGEAMLKSWEPALPFAREEMMIYDVNSSLNGVAGLRFVDRMNFSSSAGWPYCTSKKAFLIPDPTDEDEHRVRVTDEIMS
DVEHILDEYAKNNTSCTVFQYAKKDEMRPIQKVLDENTRGINGGQFGFTIVMRQLTLAMTRIMQLNPDIFNLCVGLEAQT
AQWSELLARLKRKGFTKWVAIDFTGFDSSFMTKCMKEAFRVVLAFMDKSGATEQHKKYFKCMSYDLMYYMVNFCGTLMQL
CGKNPSGHAWTVIINSIVN
>u610213 (length, 187)
VLTDEIMADVEHVLDSYAENNTSCTIFQSSKKDEMRPIQKVLDENTRNINGAQFGFTVVMRQLTMAMTRIMQLNPDIFNL
CVGLEAQTAQWSELLARLKRKGFTKWVAIDFTGFDSSFMTKCMKEAFRVVLAFMDKAGATEQHKKYFKCMSYDLMYYMVN
FCGTLMQLCGKNPSGHAWTVIINSIVN
>u659118 (length, 187)
VLTDEIMADVEHVLDEYAKNNTSCTIFQSSKKDEMRPIQKVLDENTRNINGAQFGFTVVMRQLTMAMTRIMQLNPDIFNL
CVGLEAQTAQWSELLARLKRKGFTKWVAIDFTGFDSSFMTKCMKEAFRVVLAFMDKAGATEQHKKYFKCMSYDLMYYMVN
FCGTLMQLCGKNPSGHAWTVIINSIVN
>u754103 (length, 182)
IMSDVEYILDEYAKNNTSCTVFQYAKKDEMRPIQKVLDENTRGINGGQFGFTIVVRQLTLAMTRIMQLNPDIFNLCVGLE
AQTAQWSELLARLKRKGFSKWVAIDFTGFDSSFMTKCMKEAFRVVLAFMDKSGATEQHKKYFKCMSYDLMYYMVNFCGTL
MQLCGKNPSGHAWTVIINCIVN
>u985730 (centroid, length 1,139)
FDGGDMLLGVLKGFELVLTRVSQFYSTGRWDTLFHSESTYAKFDEMCRQVKVDYIKLRRHDPCINKHDLLVTIRDLIQQA
NNMISMASRLKLKDKAVVEVFSHLIELERLNSEISVKIDAQKPRETPYGMIVCGQSSVGKTSFLNCVHMYKEHLRGRKNA
SPQDIYIRNPEDAYWTNHDSTKTTIVVDDAANVRPQRVVGVDKTMNEIIFIVNCVQAMPPYADLADKGQNPLMNDLAVFS
TNVENLNIPLYFNCPLAVARRLPVKVELSVRPEFRVPGSHMLNSELVPDVSYPDVWCIKVSKCKVRPGEEELMCQNFVYE
TVGEFTLPQFLAWFKKDVTQHKKNQAGMIKSIESLAVVEFCSECDLPSNLCACQVEVQAGEESNTLLDALKVLAVYHGFT
FARGWVEMAVAQAAGLTTITLAELVTHVLVALVSQGMVMAAGVALVVVNRDEILSSAVTICKDFVISKVASTFTETREAA
VGSIAELGRKVHSLLGGTTKALVVLGLVTAAIGARVIYNHASSGDQADMIGFKPVSKNERESVWKKDEYPLSNFDIPRQT
GSLRTLGFDEQVNFLARNICHNNAQSIADPTRGVVSSMLCVKGNVFIGCGHTIPEKRSQNMKMVWQEGTKGVTANHDVNF
DSTARRKVSTDLYTYFITDAQPRKSCEELFMPRVFSSKGKKFDGVLVGRNKDGKVYTNMVYECEFKKTSFDGETFDSWVP
ARCERKTVRGDCGSVLLLFTHSGPMIAGFHRLLFENFFSWHIAITACHREDLPDLSNVVGRGDPKLESPSSRFGELQALH
PNSHVRFIESDLRAEVFGSFNVWRSEHRSKMRKTVFYDDLVAQGIDPQMLPAVMSGWKADQRNLKKLTTNNVQINEVILR
AAGEAMLKSWEPALPFAREEMMIYDVNSSLNGVAGLRFVDRMNFSSSAGWPYCTSKKAFLIPDPTDDDEHRVRVTDEIMS
DVEHILDEYAKNNTSCTVFQYAKKDEMRPIQKVLDENTRGINGGQFGFTIVMRQLTLAMTRIMQLNPDIFNLCVGLEAQT
AQWSELLARLKRKGFSKWVAIDFTGFDSSFMTKCMKEAFRVVLAFMDKSGATEQHKKYFKCMSYDLMYYMVNFCGTLMQL
CGKNPSGHAWTVIINSIVN
```

MSA

<img src="img/palmprint_qc_c.png" width="800">

**u610213**, **u659118**, **u754103** align with each other with very high identity.

**u598252** and **u985730** align with each other with very high identity.

The first three align to the end region of the latter two with very high identity.

Running these sequences again through `palm_annot`, yields the following headers:

```
>u598252 A:1059:VAIDFTGFDSSF B:1126:SGHAWTVIINSIVN C:1:FDGGDMLL
>u610213 A:107:VAIDFTGFDSSF B:174:SGHAWTVIINSIVN
>u659118 A:107:VAIDFTGFDSSF B:174:SGHAWTVIINSIVN
>u754103 A:102:VAIDFTGFDSSF B:169:SGHAWTVIINCIVN
>u985730 A:1059:VAIDFTGFDSSF B:1126:SGHAWTVIINSIVN C:1:FDGGDMLL
```

The three small palmprints have no `C` domain, while the two large ones have it set on position 1, which is incorrect (or underlying, permuted palm domains?).

**Resolution**

`NO_PROVENANCE` on **u598252** which seems to have just appeared on `2023-04-24`.

**u985730** does have some entries on `2023-04-24`:

```
2023-04-24/palmprint/edgar2023.palmprint.faa:>edgar2023.SRR11932627_NODE_548_length_738_cov_1.455285 A:124:VAIDFTGFDSSF B:191:SGHAWTVIINCIVN C:23:IMSDVEYI
```

Still unusual, `C` before `A` although now much closer to the three other small palmprints.

No idea where the 1,139 long sequence comes from (data was taken from the `palmdb2` table on the db).

I believe this particular case to be a `PALM_ANNOT_BUG`.

## Error Codes

* `BIG_GAP`

  Tag for palmprints where a large run of `X`s is found within and it is, thus, discarded as non-informative.

* `NO_PROVENANCE`

  Tag for palmprints for which the original (or an unambiguous) sequence origin cannot be found.

* `PALM_ANNOT_BUG`

  Tag for palmprints that were erroneously annotated due to a bug in the code of the `palm_annot` tool.
