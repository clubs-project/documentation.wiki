###  MT Architectures
1. Statistical MT
   * General domain (SMT BL)
   * Domain adapted with first PubPsych corpus (SMT PP)
2. Neural MT
   * General domain (NMT BL)
   * Domain adapted with first PubPsych corpus (NMT PP)

#### Evaluation Summary 

The following table shows the BLEU scores for the _best representative_ of the previous 4 architectures on PubPhsyc titles and abstracts (arrows mark statistical significance)

![Evaluation Summary](https://raw.githubusercontent.com/clubs-project/documentation/master/year1/img/SMTvsNMT.png)

Comments:

* NMT systems outperform SMT already with current vocabulary
* Need for the test sets on language pairs not involving English (we have like 10 different systems for the adpatation but we cannot continue with the 10 in parallel)

* Current best NMT architecture:
   * Trained with Nematus: BSD 3-clause "New" or "Revised" License
   * Allows a faster and on CPU translation (only decoding) with Marian: MIT License 
* Ongoing experiments on a new NMT focused on interlinguality
   * Training and decoding only with Nematus: BSD 3-clause "New" or "Revised" License
   * These systems must substitute current BabelNet synsets by the CLuBS thesauri when available
   * With current results, maybe the change is not worth

* NOTE: Although the adaptation of NMT systems is fast, we need 3-4 months for the basic training with the new vocabulary


###  Translation examples

#### Abstract content#### 

ORIGINAL _EN_:  This paper makes use of the German standardization sample (1,650 children) for establishing regression models predicting full-scale IQ from all of 1,022 possible nontrivial subtest combinations.
 
Models are not evaluated against standard statistical criteria only but with reference to selected practitioner settings and scenarios (e. g. premature termination of regular test sequence versus planned break-off, maximum conservation of construct validity versus maximum predictive efficiency).

TRANSLATION _DE_: ``Es wird der Einsatz der deutschen Standardisierungsstichprobe ( 15650 Kinder ) zur Etablierung von Regressionsmodellen für die Erstellung von Regressionsmodellen aus allen 1022 möglichen nichttrivial Subtestkombinationen vorgeschlagen .``

``Modelle werden nicht auf Standardstatistiken ausgewertet , sondern unter Bezug auf ausgewählte Praxissettings und Szenarien ( z . die vorzeitige Beendigung der regulären Testsequenz versus geplante Abbrüche , die maximale Erhaltung der Konstruktvalidität versus die maximale prädiktive Effizienz ) .
``

ORIGINAL _DE_: Unter Verwendung des deutschen Normierungsdatensatzes (1650 Kinder) werden für alle 1022 möglichen non-trivialen Untertestkombinationen Schätzmodelle für den Gesamt-IQ ermittelt.

Anschließend wird in verschiedenen Anwendungsszenarien (zum Beispiel Abbruch der regulären Untertestfolge versus Verkürzung a priori) ein Ausgleich von statistischer, testtheoretischer und testpraktischer
 Perspektive gesucht, um den Anwendern eine sinnvolle Auswahl an Verkürzungsoptionen in Form praktikabler Schätzgleichungen zur Verfügung zu stellen.


TRANSLATION _EN_: ``Using the German standardization datensatz ( 1650 children ) for all 1022 possible nontrivial subtest combinations , estimation models for the total IQ were determined .``

``Finally , a balance between statistical , test theoretical , and test practical perspectives is sought in different application scenarios ( e.g. , dropping out of regular subtest order versus shortening a priori ) to provide a useful selection of shorter options in the form of practical inferences .``


#### Titles #### 