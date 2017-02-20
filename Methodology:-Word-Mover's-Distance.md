###Idea
- Given a training set consisting of a corpus of words, a vector space containing the embeddings of these words may be generated.
  - Words similar in context will have vectors close in proximity to each other.
- Given a test instance, a vector space may be created with the embeddings of the words in this test instance.
- If we assume that the general contexts present in the training instances and in the test instances are similar (for instance, both instances contain words describing some vehicle and its properties), then the word embeddings from training instances must represent the same contexts as word embeddings from test instances.
  - Then, word embeddings in similar locations in the vector spaces of a training instance and a test instance should represent words with similar semantic meaning.
- We can measure the cumulative shortest distance between word embeddings of some test instance and the embeddings of a training instance.
  - This shortest distance, in theory, should represent how different two words in the same context are.
    - For example, we may measure the distance between the embedding for 'trunk' in a test instance and 'wheel' in a training instance. Both words probably appear in the same context: components of a car.
  - The cumulative shortest distance between the word embeddings of a test instance and a training instance can reveal how close the test instance is to the training instance.
  - In terms of classification, this may be used to decide whether the test instance belongs to the class that the training instance belongs to.

***
###Word Mover's Distance
- consider every assembly instruction file to be one document
- consider every document to be a matrix of n vectors
- consider every vector to be the word embedding of one word in the document, in this case, one assembly instruction
- consider every vector d representing word w is a point in the n-1 space of word distributions of all n words in the document
  - the entire word distribution for a document becomes a plane with many points, each representing a word
- consider incorporating semantic similarity of word pairs into the document's distance metric
  - consider the distance between two documents to be
  - the minimum cumulative cost to move all words from one document to the other
  - where the cost of moving one word from one document to another is the euclidian distance between the two words
- this cumulative distance is WMD: word mover's distance

***
###WMD For Malware Classification
- A document is a bag of words, each word having a frequency of occurrence.
- In our application, a document is an assembly instruction file.
  - A word is a single assembly instruction.
  - Each assembly instruction has a frequency of occurrence.
- In our training set, we have assembly instruction files representing 9 classes of malware.
- We can take the following approach:
  - For every class, use word2vec on all training instances to produce a vector space for that class of malware.
  - In this vector space, assembly instructions in close proximity to one another have semantic similarities.
    - In this application, such semantic similarities may be routines performed by the assembly instructions, or changes made by them, or data moved by them.
  - For every test instance, use word2vec to produce a vector space for all word embeddings in that instance.
  - Use word mover's distance to measure the distance between the words of this vector space and each of the 9 vector spaces representing our 9 classes of malware.
  - The vector space having the least distance from the vector space of our test instance would probably be the vector space representing the correct class of malware for this test instance.

***
- WE NEED OUR ASSEMBLY 'WORDS' TO CARRY SOME SEMANTIC MEANING
- OR TO BE PART OF SOME CONTEXTS
- IDEA: abstract out registers that are simply used to temporary storage of values; these will add complexity and unique words for no reason
  - KEEP important registers
    - like eax which stores the return values of funcs
    - like the stack pointer and the instruction pointer