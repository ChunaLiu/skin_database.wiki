# Topics
## Ulcers diabetic and wounds
### 11) Longitudinal study of the diabetic skin and wound microbiome
https://www.ncbi.nlm.nih.gov/bioproject/PRJEB17696/ 258 samples. Is this one that you've seen before? from http://dx.doi.org/10.7717/peerj.3543. Seems like a good place to start.

Ten type II diabetic subjects with chronic foot ulcers were followed over a time course of 10 weeks

Some metadata, I'm guessing you've seen this or this is one of the studies you already have/want to use? Can mine info from the samples names: Sample Patient 5 skin adjacent to wound time 4

Chunan: Yes, this is one of the datasets in my analysis list at https://docs.google.com/spreadsheets/d/1OpD3WsfUmBlRdhM_OTvqkrRswEx5W2-AiZwzQeEgS20/edit#gid=0
I've summarized relevant datasets with features necessary for downstream analysis. Maybe we can expand it to a more general one by adding other types of skin diseases for database construction.

### 29) Microbiome samples derived from Buruli ulcer wounds and non-Buruli ulcer skin ulcerations
https://www.ncbi.nlm.nih.gov/bioproject/PRJEB14948/ 14 Samples topic is related to what you want. Has an associated paper, Metadata on MGNIFY isn't great but the paper might have stuff that's useful. NCBI Metadata is better. Worth checking out. Amplicon.

Chunan: Not diabetic foot ulcers, but can be used for the reference of our database.

### https://www.ncbi.nlm.nih.gov/bioproject/782120
human skin metagenome 58 samples 16S.

Skin microbiome of Japanese elderly in relation to the onset of pressure ulcers (Staphylococcus species-targeted sequencing) One of the most prevalence and challenging problems for elderly in Japan is the onset of pressure ulcers (PU) during being cared in hospitals and/or their home. Could be relevant.

### https://www.ncbi.nlm.nih.gov/bioproject/506988
Metagenomics samples from neuropathic diabetic foot ulcer (DFU) Metagenome 199 biosamples lots of metadata relevant to topic. Check it's the same as the MGNFIY study. YES look at this.

Chunan: Yes, this is another dataset included in the summary table. Illumina WGS data.

### https://www.ncbi.nlm.nih.gov/bioproject/494939
Saudi Diabetic foot ulcer microbiome "Investigation of the neuropathic and neuroischemic Diabetic Foot Ulcer Microbiome" 76 SRA 38 biosamples. ION Torrent WGS but one useful metadata field isolation source about the condition. SRA name also could be useful e.g. Neuroischaimic ulcer. Could work although it's not amplicon.

### https://www.ncbi.nlm.nih.gov/bioproject/325156
Temporal stability in chronic wound microbiota is associated with poor healing 382 samples. About diabetic foot ulcers. Lots of metdata (also lots of NA's) but could be interesting about wound healing, diabetes types etc. Timeseries though maybe a bit unclear how to work it out. Amplicon. Has this seemingly parallel project https://www.ncbi.nlm.nih.gov/bioproject/324668 about fungi same grants and researchers.

Chunan: This is the one that I'm doing ML analysis of, also in the summary table. To my knowledge, this is the published dataset with largest sample size and comprehensive metadata info in DFU longitudinal studies. Same cohorts with bioproject 506988, but using 16s.

### https://www.ncbi.nlm.nih.gov/biosample/3198317
The microbiological signature of human cutaneous leishmaniasis lesions chronic skin ulcers only 10 samples but maybe enough metadata to be interesting disease stage treatment age sex sample location.

Chunan: paper link: https://onlinelibrary.wiley.com/doi/10.1111/ced.14592

### https://www.ncbi.nlm.nih.gov/bioproject/375819
Genomics, Biomarkers, and Mechanisms of Healing in Chronic Wounds 82 samples chronic wounds maybe interesting. host: age, sex and disease fields. Could be cool.

Chunan: 454 pyrosequencing, lots of NAs in metadata.
Probably in our database design, sequencing type and platform are required features for each dataset. Thus, **people can understand the datasets without reviewing abstracts or full text.**

### https://www.ncbi.nlm.nih.gov/bioproject/612439
Microbial predictors of healing and short-term effect of debridement on the microbiome of chronic wounds 60 samples.

Wounds may be relevant but metadata is unclear to me. Looks like it has pre- and post-debridement and skin vs Wound exudate.

Chunan: 20 subjects, each has 3 samples from pre- and post-debridement wounds, as well as healthy skin. This would be a good reference for me to expand my DFU analysis to other types of chronic wounds. haha...



