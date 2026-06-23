Question 1: The Vector Conflict

Yes, the similarity score showed that the sentences had some mathematical similarity even though the word "light" was used with different meanings. This happens because the Bag-of-Words model only counts how many times a word appears and does not understand its actual meaning. Since the word "light" exists in both sentences, the vectorizer treats them as related regardless of context. As a result, it creates a false relationship between sentences that are semantically different.


Question 2: The Context Blindspot

From a Data Science perspective, the Bag-of-Words approach becomes a major limitation because it ignores the context in which words are used. Search engines and chatbots need to understand the meaning of a sentence, not just the words it contains. When text is converted into static counts, important linguistic information such as context, word order, and semantic meaning is lost. This can lead to inaccurate search results and responses that do not match the user's intent.



Question 3: The GenAI Architectural Fix

Modern Large Language Models such as GPT and LLaMA solve this problem using Context-Aware Embeddings and Masked Self-Attention mechanisms. Self-attention allows the model to examine surrounding words and understand how a word is being used in a specific sentence. Because of this, the word "light" receives different vector representations when it refers to food, weight, or illumination. These dynamic embeddings help the model capture meaning accurately, making modern AI systems much better at understanding natural language than traditional Bag-of-Words methods.