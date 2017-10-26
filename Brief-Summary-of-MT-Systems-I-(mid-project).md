###  MT Architectures for titles & abstracts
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

#### Abstract content  En2De (worse quality by far)

 _This paper makes use of the German standardization sample (1,650 children) for establishing regression models predicting full-scale IQ from all of 1,022 possible nontrivial subtest combinations._<br />
``Es wird der Einsatz der deutschen Standardisierungsstichprobe (15650 Kinder) zur Etablierung von Regressionsmodellen für die Erstellung von Regressionsmodellen aus allen 1022 möglichen nichttrivial Subtestkombinationen vorgeschlagen .``
 
_Models are not evaluated against standard statistical criteria only but with reference to selected practitioner settings and scenarios (e. g. premature termination of regular test sequence versus planned break-off, maximum conservation of construct validity versus maximum predictive efficiency)._<br />
``Modelle werden nicht auf Standardstatistiken ausgewertet , sondern unter Bezug auf ausgewählte Praxissettings und Szenarien ( z . die vorzeitige Beendigung der regulären Testsequenz versus geplante Abbrüche , die maximale Erhaltung der Konstruktvalidität versus die maximale prädiktive Effizienz ) .
``

#### Abstract content  De2En

_Unter Verwendung des deutschen Normierungsdatensatzes (1650 Kinder) werden für alle 1022 möglichen non-trivialen Untertestkombinationen Schätzmodelle für den Gesamt-IQ ermittelt._<br />
``Using the German standardization datensatz ( 1650 children ) for all 1022 possible nontrivial subtest combinations , estimation models for the total IQ were determined .``

_Anschließend wird in verschiedenen Anwendungsszenarien (zum Beispiel Abbruch der regulären Untertestfolge versus Verkürzung a priori) ein Ausgleich von statistischer, testtheoretischer und testpraktischer
 Perspektive gesucht, um den Anwendern eine sinnvolle Auswahl an Verkürzungsoptionen in Form praktikabler Schätzgleichungen zur Verfügung zu stellen._<br />
``Finally , a balance between statistical , test theoretical , and test practical perspectives is sought in different application scenarios ( e.g. , dropping out of regular subtest order versus shortening a priori ) to provide a useful selection of shorter options in the form of practical inferences .``


#### Titles En2De

_Historical aspects and possibilities for integration in psychotherapy_<br />
``Historische Aspekte und Möglichkeiten der Integration in der Psychotherapie``


_Effects of pictures on consumer behavior_<br />
``Auswirkungen von Bildern auf das Konsumentenverhalten``

_Teacher stress. An interim report on the development of a stress reduction program_<br />
``Lehrerbelastung Eine Zwischenbilanz zur Entwicklung eines Streßreduktionsprogramms``

_Nostalgia: Longing for what is gone forever. A well-described but hardly explainable trend_<br />
``Nostalgie: Sehnsucht nach was ist immer wieder. Ein gut beschreibenes, aber kaum erklärbares Trend``

#### Titles De2En

_Historische Aspekte und Möglichkeiten der Integration in der Psychotherapie_<br />
``Historical aspects and possibilities of integration in psychotherapy``

_Wirkung von Bildern auf das Konsumentenverhalten_<br />
``Effects of pictures on consumer behavior``

_Lehrerstress Ein Zwischenbericht zur Entwicklung eines Stressbewältigungsprogramms_<br />
``Teacher stress. An interim report on the development of a stress management program``

_Nostalgie: Die Sehnsucht nach dem Unwiederbringlichen Eine Zeitströmung, die sich gut beschreiben, aber kaum erklären läßt_<br />
``Nostalgia: the desire for the unraveling. A time flow which can be described well, but hardly explained``


###  MT Architectures for queries (& keywords?)
1. Statistical MT translation tables<br />
2. Statistical MT translation tables + Controlled vocabulary

#### Methodology for the extraction of the (multilingual) translation tables

  1. Mimic PubPshyc preprocessing on in-domain corpus<br />
     (Software available at `https://github.com/clubs-project/PubPsych`)
  2. Training and tuning of SMT systems _en-de, en-es, en-fr_
  3. Filtering the lexical and phrase tables, minimise the noise by 
     * keeping only the top1 choice,
     * removing low-probability phrase-pairs
     * removing phrases containing numbers
  4. "Pivot techniques" to build the multilingual phrase-table
     * features based (probabilities)
     * counts based 


###  Translation examples

#### Direct Translation

en-de

        head answer questionnair ||| fragebog erfasst
        head attach formul which ||| head attachment formuliert 
        head attach formul ||| head attachment formuliert
        head attach ||| head attachment 
        head bang ||| verdeutlicht 

        hypocathexi ||| mehr 
        hypochondr ||| hypochondrisch 
        hypochondria ||| hypochondri
        hypocortisol ||| erst hypocortisolismus 
        hypofunct ||| hypo 
        hypoglutamatergia ||| neurotoxizitat 

en-es

        hypochondria ||| mds 
        hypochondriac ||| hipocondriac
        hypocortisol ||| hipocortisolism disregulacion
        hypocretin ||| hipocretin
        hypofunct ||| hipofuncion 
        hypoglycaemia ||| hipoglucemi

#### Pivot Translation

es-(en)-de

        poc vez ||| bislang kaum hypochondrisch 
        trastorn novedos ||| iv diagnos hypochondri
        hipocamp dorsal ventral ||| dorsal ventral
        talam hipocamp ||| thalamus hippocampus


### Comments

* Tables are very noisy to be used without context
* Lemmatisation of the translation tables instead of the corpus could help, but then the combination of the pairs after lemmatisation is not trivial
* Current state of pivot translation does not allow to build a _quad-lexicon_
* Hopefully, the inclusion of the _quad-thesaurus_ will help to anchor translations
* Useful for keywords?

### Proposal for full query translation engine

* Mapping table, _quad-lexicon_ (Thesauri and/or SMT extracted table)

   1. Split queries into decreasing small parts and try to match each part against the Thesaurus, then the word chunks
   2. For each chunk length _n_ first try to match it against the Thesaurus, then against SMT chunks of size _n_. If we match either the Thesaurus or a SMT phrase, we stop.
   3. If a query chunking length _n_ leads to _>1_ chunks, which all match, then test again with _n-1_ chunks and see if the remainder words can be matched successfully


* Advantages: 
    1. No need for language identification
    2. Very fast, just a look-up in a table, so it can be used online