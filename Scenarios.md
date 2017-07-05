# General comments

* Numbers group similar approaches. The best option per group according to an intrinsic and extrinsic evaluation will be manually evaluated with relevance assessments.


## 1. Query Translation

## 1a) CV mapping 
### Method
Automatic combination of thesauri to form a "super thesaurus"
1. Merge by IDs among languages
2. Merge by strings 
 
### Resources
APA, MESH, etc

### Evaluation
Manual evaluation?

## 1b) CV mapping + MT aligned chunks

### Method
1. Extract in-domain parallel titles from Wikipedia
2. SMT phrase alignments

### Resources
Wikipedia, parallel PubPsych abstracts and titles

### Evaluation
Accuracy on a subset of the thesauri

## Comments
* The Version with only MT-extracted chunks would introduce a lot of noise -> No scenario 1c
* Babelnet (Wordnet) entries could also be considered

## 2. Abstract Translation

### Method
1. SMT on PubPsych parallel corpora
* * Possibly a SMT for titles and one for abstracts
2. NMT on PubPsych parallel corpora

### Resources
* PubPsych parallel corpora
* General domain parallel corpora
* In-domain comparable corpora
* Thesauri (multilingual mappings)

### Evaluation
Intrinsic evaluation: set of automatic metrics at lexical, syntactic (semantic?) levels

## 3. Knowledge Based Approach

## 3a) CV mapping 
### Method
Automatic combination of thesauri
1. Merge by IDs among languages
2. Merge by strings 
 
### Resources
APA, MESH, etc

### Evaluation
Manual evaluation?

## 3b) CV mapping + MT aligned chunks

### Method
1. Extract in-domain parallel titles from Wikipedia
2. SMT phrase alignments

### Resources
Wikipedia, parallel PubPsych abstracts and titles

### Evaluation
Accuracy on a subset of the thesauri

## Comments
* Babelnet (Wordnet) entries could also be considered
* We don't have a baseline where to evaluate

## 4. English as pivot

## Comments
* Merged approach. The number of cases can be smaller depending on the performance of each individual approach. If the individual approach does not seem work properly, we can probably drop it from our combination:

### 4a) 1a+2
### 4b) 1a+3a
### 4c) 1a+3b
### 4d) 1b+2
### 4e) 1b+3a
### 4f) 1b+3b

# Merged approaches

## 5. Full record translation

### 5a) 2 + 3a
### 5b) 2 + 3b

