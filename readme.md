# Person Marking in South-Central Trans-Himalayan: Saikul Kom

This PARALEX set contains person markers in Saikul Kom, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database.
The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard.
For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthgoraphic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labeled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered. 

## Additional information specific to Saikul Kom

* Tone: Tone is unmarked, as tonal analysis is still pending.
* Mapping between database paradigm labels and Saikul descriptive labels based on Aimol 2007:

* Database label = Language-specific descriptive label
	* fut.aff = future affirmative
	* fut.neg = future negative
	* nfut.aff = simple (present) aspect
	* nfut.neg = simple (present) negative

* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language (variety) is still not yet described, for the time being, we only use \[a]. This is subject to further phonological analyses.
* Variation in this data set:

a) variation between -ni and -ning in 1PLE/1SG>2/3 future negative constructions: the two younger consultants often use -ning, while the older consultant mostly use -ni. However, there are some few instances where all consultants interchangeably use -ni and -ning. Therefore, we have tagged both forms as "unspecified". 

e.g.: 1PLE-2PL.FN
	hmu-mak-chei-ni-ung	(unspecified)
	hmu-mak-chei-ning-ung	(unspecified)

	1SG-2PL.FN
	hmu-mak-chei-ni-eng (unspecified)
	hmu-mak-chei-ning-eng (unspecified)

	1PLE-3PL.FN
	hmu-mak-hei-ni-ung (unspecified)
	hmu-mak-hei-ning-ung (unspecified)


b) variation between -tin and -ning in 2>1/3 and 3>2 future negative constructions: The older consultants always use -tin for 2SG/2PL in the future negative paradigm, whereas the two younger consultants interchangeably use -tin and -ning. Therefore, both variant forms both have been tagged as "unspecified".
 
e.g.: 2PL-3PL.FN
	hmu-mak-hei-tin-chei (unspecified)
	hmu-mak-hei-ning-chei (unspecified)
	
	2SG-1PLE.FN
	ei-hmu-mak-tin-che (unspecified)
	ei-hmu-mak-ning-che (unspecified)

	3PL-2SG.FN	
	hmu-mak-tin-che (unspecified)
	hmu-mak-ning-che (unspecified)

c) free variation between the 1SG/1PL object markers a- and ei- in 2/3>1 future negative constructions: According to the older consultant, ei- seems more appropriate when used with 1PLE/1PLI, and a- seems more appropriate when used with 1SG. However, the other consultants could not confirm/attest this claim. Therefore, both forms are tagged as "unspecified". Further study is needed to determine their functional context. 

e.g.: 2PL-1PLE.FN
	ei-hmu-mak-tin-chei (unspecified)
	a-hmu-mak-tin-chei (unspecified)

	2SG-1PLE.FN
	ei-hmu-mak-tin-che (unspecified)
	a-hmu-mak-tin-che (unspecified)

d) optional plural in 3PL>2 and 2>3PL negative constructions: All three consultants occasionally drop the third person plural suffix -hei in informal contexts, i.e. when they are talking/referring to friends/peers/younger people. However, in formal contexts, i.e. when they are talking/referring to older/unfamiliar people or during a community event or gathering, -hei is always used.

e.g.: 3PL-2PL.FN
	hmu-mak-hei-tin-chei (unspecified)
	hmu-mak-tin-chei (optional\_plural)

	2PL-3PL.FN
	hmu-mak-hei-tin-chei (unspecified)
	hmu-mak-tin-chei (optional\_plural)

	3PL-2SG.NFN
	hmu-mak-hei-che (unspecified)
	hmu-mak-che (optional\_plural)

	2PL-3PL.NFN
	hmu-mak-hei-chei (unspecified)
	hmu-mak-chei (optional\_plural)

e) variable order in 3PL>1/2/3 and 2>3PL future negative paradigms: The two younger consultants often vary the order of the third person plural markers -hei and -ning. According to the older consultant, this variation often occurs with younger speakers. Since it is observed only in the speech form of the younger consultants, it has been tagged as "sociolect" and "variable order". 

e.g.: 3PL-1PLE.FN
	ei-hmu-mak-hei-ning	(unspecified)
	ei-hmu-mak-ning-hei	(variable\_order)
	
	3PL-2PL.FN
	hmu-mak-hei-ning-chei (unspecified)
	hmu-mak-ning-hei-chei (variable\_order)

	2SG-3PL.FN
	hmu-mak-hei-ning-che (unspecified)
	hmu-mak-ning-hei-che (variable\_order)

N.B. An idosyncratic variation is noted in the speech of the older consultant in the 2>3PL future negative paradigm. He occassionally constructs a variable form where the third person plural marker -hei comes before the verb, see examples below. Since we could not verify the context/function of this variation with the other consultants, we have not included it in the data set. Nevertheless, it presents an interesting case for further research. 
	
	2PL-3PL.FN
	hmu-mak-hei-tin-chei (unspecified)
	hei-hmu-mak-tin-chei (variable\_order)

	2SG-3PL.FN
	hmu-mak-hei-tin-che (unspecified)
	hei-hmu-mak-tin-che (variable\_order)

## References

Aimol, Chongom Damrengthang. 2007. A Descriptive Grammar of Kom. PhD thesis. Canchipur: Manipur University.



Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. “A Database of Person Marking in South-central Trans-himalayan”. *Journal of Open Humanities Data* 12 (1): 58. https://doi.org/10.5334/johd.505.



Kom, Karung Tarun. 2009. A Description of the Kom speech with special emphasis on variation. PhD thesis. Shillong: North-Eastern Hill University.