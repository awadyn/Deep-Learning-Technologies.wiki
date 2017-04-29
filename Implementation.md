# Motivation
## Goal
- Classify test malware assembly files into the malware class to which they belong.
## Intuition
- Measure the distances between test malware assembly files and train malware assembly files.
- A test malware assembly file should belong to the malware class from which its distance is minimal.
## Methodology
- Generate a word2vec model that 'recognizes' the language of malware.
- Use the word2vec model to build word embedding representations for different malware assembly files.
- Define a distance measure, based on the word embedding representations of malware assembly files.
- Measure the distances between different malware assembly files.
## Experimentation
To test this approach, experiments will be done using leave-one-out cross validation.

In all experiments, the test malware assembly file/files is used to feed the word2vec model. This approach may be changed later.
### Experiment 1
- Data Set: 9 malware assembly files (1 from each malware class)
- leave-one-out cross validation
  - for each test malware assembly file
    - for each malware class
      - find average distance between test malware assembly file and malware assembly files of this class
### Experiment 2
- Data Set: 18 malware assembly files (1 from each malware class)
- leave-one-out cross validation
  - for each test malware assembly file
    - for each malware class
      - find average distance between test malware assembly file and malware assembly files of this class