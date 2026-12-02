[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001050-blue)](https://doi.org/10.82901/nemar.nm001050)

# Neural Reorganisation of Dialect Perception in Four- and Six-Month-Old Infants [data]

BIDS-formatted FNIRS dataset prepared for open release on NEMAR under **CC-BY-4.0**.

## Source & Attribution

- **Source URL:** https://heidata.uni-heidelberg.de/dataset.xhtml?persistentId=doi:10.11588/data/A8SP7X
- **Source DOI:** 10.11588/data/a8sp7x
- **License:** CC-BY-4.0

## Ethics Approval

> The study protocol was reviewed and approved by the Ethics Committee of the Institute of Psychology of the Czech Academy of Sciences (approval reference number PSU-538/Brno/2024, dated June 3, 2024). All procedures performed in this study were conducted in accordance with the relevant laws, institutional guidelines, and the ethical standards outlined in the Declaration of Helsinki. (elsevier_xml:10.1016/j.neuroimage.2026.122006)

## Structure of this copy (version 1.0.2, 2026-11-28)
- One subject per infant of the source release: `sub-<NNN>` is the infant code that starts the source file name (02_fNIRS_rawData/<age>/<NNN>_dial_<age>_mono_<date>.snirf), zero-padded to three digits.
- `ses-4m` and `ses-6m`: the recording at four and at six months (source folders 4m and 6m). 37 infants, 73 recordings; 36 infants have both sessions.
- The acquisition dates in the source file names are not included in this copy.
- Up to version 1.0.1 each recording was a separate subject (sub-02 to sub-74). Files were renamed only, after each was matched to its source file by content; signal files are unchanged. The SubjectID tag inside each SNIRF file still holds the old label and should be ignored.
