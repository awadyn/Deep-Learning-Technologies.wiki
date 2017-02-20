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
- WE NEED OUR ASSEMBLY 'WORDS' TO CARRY SOME SEMANTIC MEANING
- OR TO BE PART OF SOME CONTEXTS
- IDEA: abstract out registers that are simply used to temporary storage of values; these will add complexity and unique words for no reason
  - KEEP important registers
    - like eax which stores the return values of funcs
    - like the stack pointer and the instruction pointer