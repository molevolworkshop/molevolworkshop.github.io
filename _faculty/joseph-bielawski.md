---
layout: faculty
title: "Joseph Bielawski"
name: "Joseph Bielawski"
role: "Professor"
department: "Department of Biology; Department of Mathematics & Statistics; Institute of Comparative Genomics"
institution: "Dalhousie University"
headshot: "https://github.com/user-attachments/assets/def43f04-9b57-4951-840d-842127f759cf"
arrival_date: "TBD"
departure_date: "TBD"
other_links:
  - label: "https"
    url: "//github.com/evoworks"
  - label: "https"
    url: "//www.bielawski.info/"
---

## About

I am a computational biologist trained in evolutionary genetics, cross-appointed in Biology and Mathematics & Statistics at Dalhousie University. My research integrates probabilistic modelling and comparative genomics to investigate functional divergence across biological scales. My current interests include the joint evolution of genes and phenotypes, multilevel selection, and the role of biological interactions in the evolution of complex systems.


## Institutional home pages

* [Research group page](http://www.bielawski.info)

* [Dept of Mathematics & Statistics](https://www.dal.ca/faculty/science/math-stats/faculty-staff/our-faculty.html)

* [Dept of Biology](http://www.dal.ca/faculty/science/biology/faculty-staff/our-faculty/joe-bielawski.html)

* [GitHub](https://github.com/evoworks/)



<br>


## 1. &nbsp; Content for THIS workshop

* 1.1 &nbsp; [Quick start: Models & Methods](#anchor_1.1)

* 1.2 &nbsp; [Quick start: Codon models](#anchor_1.2)

* 1.3 &nbsp; [Lecture slides](#anchor_1.3)

* 1.4 &nbsp; [PAML lab: English](#anchor_1.4)

* 1.5 &nbsp; [PAML lab: Translated](#anchor_1.5)
  
* 1.6 &nbsp; [Applied Scientific Ethics](#anchor_1.6)

<br>

## 2. &nbsp; Content for additional activties

* 2.1 &nbsp; [Additional reading on codon models](#anchor_2.1)
  
* 2.1 &nbsp; [Advanced PAML lab](#anchor_2.2)

* 2.3 &nbsp; [Best practices in genome scans](#anchor_2.3)

* 2.4 &nbsp; [Alternative software for codon models in the ML framework](#anchor_2.4)


<br>
<br>

# 1. &nbsp; Content for workshop
<a name="anchor_1.1"></a>
## 1.1 &nbsp; Quick start for models and methods

**Are you completely new to models of sequence evolution?** &nbsp; Start with this...

* *Bielawski, J. P. (2016). [Models of Molecular Evolution.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/00209.PUBLISHED.pdf) In Encyclopedia of Evolutionary Biology. Vol 1, pp. 61-70. Oxford: Academic Press.* (Section 2 can be skipped without any loss of continuity.)

<br>

**Do you have some background in phylogenetics and DNA sequence models, but you are new to the area of detecting adaptive sequence evolution?** &nbsp; Start with this...

* *Bielawski & Jones (2016). [Adaptive Molecular Evolution: Detection Methods.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/00171.PUBLISHED.pdf) In Encyclopedia of Evolutionary Biology. Vol 1, pp. 16-25. Oxford: Academic Press.*

<br>

<a name="anchor_1.2"></a>
## 1.2 Quick start for codon models 

**Are you completely new to codon models?** &nbsp; Start with this...

* *Delport, Scheffler, & Seoighe (2009). [Models of coding sequence evolution.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Delport_etal_2008.pdf) Briefings in bioinformatics, 10(1), 97-109.*

<br>

**Do you want to take a deep dive into the theory and legitimate (and illegitimate) interpretation of codon models?** &nbsp; The review below combines evolutionary theory and statistical theory to explain the major inference challenges under codon models. 

* *Jones C.T., Susko E., Bielawski J.P.,  2019. [Looking for Darwin in genomic sequences: validity and success depends on the relationship between model and data.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Jones_etal_2019_Chapter13.pdf)  In Evolutionary Genomics: Statistical and Computational Methods. Maria Anisimova (ed.) 2nd edition, Human press.]*  
<br>

<a name="anchor_1.3"></a>
## 1.3 &nbsp; Lecture slides 
Note: Current slides are from 2025. There will only be minor updates for 2026, whcih will be posted during the workshop

* **Lecture slides (Part 1), Intro to the Neutral & Nearly Neutral Theories of Molecular Evolution:** [slide set 1](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/slides/Bielawski_lecture_PART_1.pdf)
<br>

* **Lecture slides (Part 2), Intro to Codon Models:** [slide set 2](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/slides/Bielawski_lecture_PART_2.pdf)

<br>


<a name="anchor_1.4"></a>
## 1.4 &nbsp; PAML lab in English 

* **PAML lab**: [PAML Lab website](https://awarnach.mathstat.dal.ca/~joeb/PAML_lab/lab.html) &nbsp; (In 2025, we will do excercises **1, 3, and 4** only.)

* **PAML lab resources**: [webpage](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/Resources.html)

* **PAML lab slides**: [slides (PDF)](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/slides/pamlDEMO.pdf)

If you want doing the lab independently (at home, on your own computer), then download all the files from an archive [here](https://bitbucket.org/EvoWorks/protocol-paml-lab-at-mbl-workshop/downloads/), or individually [here](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/PAML_Lab_files.html).

**NOTE: If you are doing the PAML Lab at the workshop, then use the VM and the 
symlink in your home directory named "moledata" to obtain the course data files!!!**

<br>

<a name="anchor_1.5"></a>
## 1.5 &nbsp; Translated PAML Tutorials

Do the tutorial in **Portuguese** via [this link](https://awarnach.mathstat.dal.ca/~joeb/PAML_lab_PT/Lab_PT.html).  

Do the tutorial in **Spanish** via [this link](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/blob/main/translated_tutorials/SP/Tutorial_uno.md). 

Do the tutorial in **French** via [this link]( https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/blob/main/translated_tutorials/FR/Tutoriel-avanc%C3%A9-sur-Codeml.md). 

Do the tutorial in **Arabic** via [this link](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/blob/main/translated_tutorials/AR/advanced_tutorial.md). 

Translations developed as part of the [Bioinfromatics-4-Everyone](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone) (B4E) project
*  If you have any suggestions or comments on these translations, please send them to Letícia Magpali (leticiamagpali@dal.ca).
*  If you would like to contribute a B4E translation, please contact me or Letícia Magpali (leticiamagpali@dal.ca).
*  B4E is part of **E4E**... the [Evolution for Everyone Project](https://evolution-for-everyone.github.io/evolution4everyone/) offering **free workshops and workshop resources**.

<br>

<a name="anchor_1.6"></a>
## 1.6 &nbsp; Applied Scientific Ethics 

* 2026 Lecture on **Ethics in Science:** [slides](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/slides/Ethics_intro_2025_A.pdf)

* 2026 Lecture on **Science under pressure:** [slides](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/slides/Values_Pressure_Ethics_2026.pdf)

* 2025 Lecture on **Scientific Values, Diversity and the Social Conract between Science and Society:** [slides](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/slides/Values_Diversity_2025.pdf)

* Free copy of the "**Applied Ethics Primer**": [https://caul-cbua.pressbooks.pub/aep/](https://caul-cbua.pressbooks.pub/aep/)
<br>

**Supplemental Reading** (how "the rules of the science game" can privilege members of some groups and serve as a barrier others) 

*  &nbsp; We recently wrote a paper called ["Ten simple rules for succeeding as an underrepresented STEM undergraduate"](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010101) to help make explicit the "*hidden curriculum*" of science.

* &nbsp; Many of the *unwritten rules* of science are the same as those that operate in society at large, including racism operating within people who adhere to egalitarian attitudes. In the essay [“Science in the Belly of the Beast: my Career in the Academy”](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Belly_of_the_Beast_2012.pdf) Joseph L. Graves, Jr. describes his personal experience with the "*unwritten rules*" of the academy, including the "*one and one-quarter rule*".

* &nbsp; Here is a copy of [“Snow Brown and the Seven Detergents: A Metanarrative on Science and the Scientific Method.”](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/SnowBrown.pdf) by Banu Sbramaniam (Women's Studies Quarterly, Vol. 28, No. 1/2, (2000), pp. 296-304.)
  
<br> &nbsp; 

<br>

# 2. &nbsp; Content for additional activties
<a name="anchor_2.1"></a>
## 2.1 &nbsp; Additional readings and advanced topics 

* A novel phenotype+genotype codon-model (PG-BSM) formulated to test and identify sites within a gene involved in phenotypic adaptation.  This method does NOT require dN/dS>1 to infer adaptive molecular evolution!:<br>
(_[Jones, C. T., Youssef, N., Susko, E., & Bielawski, J. P. (2020). A Phenotype–Genotype Codon Model for Detecting Adaptive Evolution. Systematic biology, 69(4), 722-738.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Jones_Susko_Bielawski-2020_PG-BSM.pdf)_)

* Phenomenological load (PL) and biological conclusions under codon models:<br>
(_[Jones C.T., Youssef N., Susko E., Bielawski J.P., 2018. Phenomenological Load on Model Parameters Can Lead to False Biological Conclusions. Mol Biol Evol. 35(6):1473-1488.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Jones_PL_MBE2018.pdf)_)

* Review of major inference challenges under codon models:<br>
(_[Jones C.T., Susko E., Bielawski J.P.,  2019. Looking for Darwin in genomic sequences: validity and success depends on the relationship between model and data. In Evolutionary Genomics: Statistical and Computational Methods. Maria Anisimova (ed.) 2nd edition, Human press.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Jones_etal_2019_Chapter13.pdf)_)

* Positive selection, purifying selection, shifting balance & fitness landscapes:<br>
(_[Jones, C., Youssef, N., Susko, E. and Bielawski, J., 2017.  Shifting balance on a static mutation-selection landscape: a novel scenario of positive selection. Molecular Biology and Evolution, 34(2):391-407.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/ShiftBalance_MBE_2016.pdf)_)

* Improved inference of site-specific positive selection under a generalized parametric codon model when there are multi-nucleotide mutations and multiple nonsynonymous rates: <br>
(_[Dunn KA, Kenney T, Gu H, Bielawski JP. Improved inference of site-specific positive selection under a generalized parametric codon model when there are multinucleotide mutations and multiple nonsynonymous rates. BMC Evol Biol. 2019 Jan 14;19(1):22.](https://bmcevolbiol.biomedcentral.com/articles/10.1186/s12862-018-1326-7)_)

* ModL: restoring regularity when testing for positive selection: <br>
(_[Mingrone J, Susko E, Bielawski JP. ModL: exploring and restoring regularity when testing for positive selection. Bioinformatics. 2019 Aug 1;35(15):2545-2554.](https://academic.oup.com/bioinformatics/article/35/15/2545/5239994)_)

* Smoothed Bootstrap Aggregation (SBA) for assessing and correcting parameter estimate uncertainty in codon models:<br>
(_[Mingrone, J., Susko, E. and Bielawski, J., 2016. Smoothed bootstrap aggregation for assessing selection pressure at amino acid sites. Molecular Biology and Evolution, 33(11):2976-2989.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Mingrone_SBA_MBE2016.pdf)_)

* Protocols, experimental design, and best practices for inference under complex codon models:<br>
(_[Bielawski, J.P., Baker, J.L. and Mingrone, J., 2016. Inference of episodic changes in natural selection acting on protein coding sequences via CODEML. Current Protocols in Bioinformatics, pp.6-15.](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/UNIT6.15.pdf)_)

<br>

<a name="anchor_2.2"></a>
## 2.2 &nbsp; Alternative lab and advanced inferences 

If you have some experience with codon models, and want to try out a tutorial for more advanced materials then use the link below to download an archive for a complete different set of PAML activities.  This tutorial focuses on detecting episodic protein evolution via **Branch-Site Model A**.  The tutorial also includes activities about (i) detecting **MLE instabilities**, (ii) carrying out **robustness analyses**, and (iii) use of **smoothed bootstrap aggregation (SBA)**.  The protocols for each activity are presented in Protocols in Bioinformatics UNIT 6.15.  The included PDF file for UNIT 6.16 also presents recommendations for "best practices" when carrying out a large-scale evolutionary survey for episodic adaptive evolution by using PAML.  The files required for this "alternative lab" are available via Bitbucket repository.  The repository link is given below.

**Advanced PAML demo:** [Bitbucket repository](https://bitbucket.org/EvoWorks/protocol-inference-of-episodic-selection/downloads)

**codeml_SBA:**  a program that implements Smoothed Bootstrap Aggregation (SBA) for assessing selection pressure at amino acid sites. [https://github.com/Jehops/codeml_sba](https://github.com/Jehops/codeml_sba)<br>

**DendroCypher:** a program to assist labelling the branches of a Newick-formatted tree-file for use with a “branch model” or a “branch-site codon model": [Bitbucket repository](https://bitbucket.org/EvoWorks/dendrocypher/downloads/)

<br>

<a name="anchor_2.3"></a>
## 2.3 &nbsp; Best practices in large-scale evolutionary surveys

Large-scale evolutionary surveys are now commonplace. But with the use of progressively more complex codon models, these surveys are fraught with perils. Complex models are more prone to statistical problems such as MLE irregularities, and some can be quite sensitive to model misspecification.  UNIT 6.16 (see above) provides some recommended "best practices" for a **2-phase approach** to quality control and robustness in evolutionary surveys.  We have applied these to a large scale survey for functional divergence in nuclear receptors during homing evolution, and we used experimental approaches to investigate hypotheses about the role of a particular nuclear receptor (NR2C1) as a key modulator of developmental pluripotnetiality during hominid evolution. The paper that illustrates the power of such an evolutionary surgery, and the importance of an experimental design having explicit protocols for "best practices", is given below.

**Example large-scale survey**: [PDF](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/Baker.905.full.pdf)

<br>

<a name="anchor_2.4"></a>
## 2.4 &nbsp; Alternative software for codon models in the ML framework

**HyPhy:**  comparative sequence analysis using stochastic evolutionary models; [http://www.hyphy.org/](http://www.hyphy.org/)

**DataMonkey:**  a server that supports a variety of HYPHY tools at no cost; [http://www.datamonkey.org/](http://www.datamonkey.org/)

**COLD:**  a program that implements a general-purpose parametric (GPP) codon model. Most codon models are special cases of the GPP codon model. [https://github.com/tjk23/COLD](https://github.com/tjk23/COLD)

**codeml_SBA:**  a program that implements smoothed Bootstrap Aggregation for Assessing Selection Pressure at Amino Acid Sites.[https://github.com/Jehops/codeml_sba](https://github.com/Jehops/codeml_sba)

**ModL:**  a program for restoring regularity when testing for positive selection using codon models [https://github.com/jehops/codeml_modl](https://github.com/jehops/codeml_modl)

**NOTE:**  We are actively developing codon models in **IQTREE**. They will be available soon and we anticipate using them in the 2026 workshop.

<br>
