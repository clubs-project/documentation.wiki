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

