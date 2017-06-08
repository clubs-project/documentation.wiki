# General comments

* Numbers group similar approaches. The best option per group according to an intrinsic and extrinsic evaluation will be manually evaluated with relevance assessments.


# 1. Query Translation

## 1a) CV mapping 
### Method
Automatic combination of thesauri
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
Wikipedia, parallel Pubpshyc abstracts and titles

### Evaluation
Accuracy on a subset of the thesauri

## Comments
* The Version with only MT-extracted chunks would introduce a lot of noise -> No scenario 1c
* Babelnet (Wordnet) entries could also be considered

# 2. Abstract Translation

### Method
1. SMT on PubPhysc parallel corpora
* * Possibly a SMT for titles and one for abstracts
2. NMT on PubPhysc parallel corpora

### Resources
* PubPhysc parallel corpora
* General domain parallel corpora
* In-domain comparable corpora
* Thesauri (multilingual mappings)

### Evaluation
Intrinsic evaluation: set of automatic metrics at lexical, syntactic (semantic?) levels

# 3. Knowledge Based Approach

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
Wikipedia, parallel Pubpshyc abstracts and titles

### Evaluation
Accuracy on a subset of the thesauri

## Comments
* Babelnet (Wordnet) entries could also be considered


# 4. English as pivot

## Comments
* Merge approach. The number of cases can be smaller depending on the individual performance:

## 4a) 1a+2
## 4b) 1a+3a
## 4c) 1a+3b
## 4d) 1b+2
## 4e) 1b+3a
## 4f) 1b+3b


### Method
### Resources
### Evaluation





### Method
### Resources
### Evaluation

