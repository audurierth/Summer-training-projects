- Clean data before adding to the RAG. (Iterate through pages, get the section title and the source).
- "\n".join(lines[1:-1]) allows to get from the 2nd item to the N-1 item in the lines list.
- As possible, convert the docs to markdown.
- Process:
  + Embedding with SentenceTransformer from transformers library
  + Encode RAG documents with the embedding model
  + Compare embedded prompt with the tokens in the embedded dimension
    + Condition: must be (m\*n) and (n\*k) . If not, use .T to transpose
  + Keep TOP-K the closest tokens (use np.argsort()) to sort the array by desc.
- To check similarities between words: vector[i] @ vector[j]:.3f (dot product)
- Use t-SNE from sklearn to visualize embedding representation in 2 dimensions. 
  - The axes do not mean anything. Only proximity matters (with approximation)