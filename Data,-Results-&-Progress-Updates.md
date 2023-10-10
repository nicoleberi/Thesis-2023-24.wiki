<details><summary>Before September</summary>

Building background knowledge:
* Watched lectures of ECE1786 and looked at assignments.
* Read paper: _Concepts Versus Facts: The Best of Both Worlds._
</details>

<details><summary>Sep 13 - Sep 26</summary>

* Started with reading literature.
  * _Theory of Concepts_
  * Various sections of _LLAMA 2: Open Foundation and Fine-Tuned Chat Models, LLAMA: Open and Efficient Foundation Language Models, The RefinedWeb Dataset for Falcon LLM: Outperforming Curated Corpora with Web Data, and Web Data Only_
  * Key takeaways include avoiding data contamination for testing (avoid using data that the model has been trained on for testing), good to have various types/styles of human generated text, need to be careful with raw datasets that might contain data that doesn't make sense/grammatically incorrect/unethical.
* Researched/found options for datasets to use for measuring accuracy.
  * During this search, thought of two possible approaches (using recent data that has been created after GPTs training data date cutoff to avoid contamination versus using data present in training) => to discuss in next meeting.
  * Options include Wikipedia (Kaggle dataset, PyTorch datasets, TensorFlow datasets), arXiv (Kaggle dataset), blogs (Kaggle dataset).
* Explored the GPT playground to understand the parameters and wrote the base/first iteration of the code for measuring accuracy as a function of the input context length.
  * temperature set to zero for now (more consistency)
  * to get a full word as output, max_tokens definitely needs to be greater than 1 (possibly between 3-5 and strip off everything after white space) due to tokenization
  * Results (accuracies) are saved in JSON.
</details>

<details><summary>Sep 27 - Oct 10</summary>

* Worked on the proposal document.
  * Looking for / reading literature as described in the proposal for the background.
  * Framing the research gap + question + significance.
  * Understanding the goals + subobjectives + methods to follow in order to solve the question and address the research gap.

* Continued with the technical work discussed in the last meeting.
  * Read about tokenization (byte-pair encoding and byte-level BPE).
  * Figuring out how to use GPT-2 (documentation / playing around with it).
  * Worked on the code to measure the average probability of the correct next token that the model predicts for various context lengths (measuring_accuracy_gpt2.ipynb).
    * For a given example (text): use GPT-2 from Hugging Face to tokenize the text and then for every possible context length (etc. 1 to length of tokenized text - 1), feed the context to GPT-2 to generate the next word. Then, access the logits, take the softmax and find the probability of what would have been the 'correct token' (from the actual example).
    * First, I tried this on a few single examples. Then I created a small dataset of 30 sentences from random Wikipedia articles to get the average probability of the correct next token at various context lengths.
    * The above results can be seen in the measuring_accuracy_gpt2.ipynb file. For single examples, the breakdown of the context and the probability of the next correct token along with a plot of the probabilities as a function of the context length can be seen. For multiple examples, a plot is constructed showing the average probability as a function of the context length with a colour bar indicating how many examples had that context length.
    * Playing around with some examples and looking at the results, it seems that with very little context, the model doesn't do well but also can struggle with too much context. The next step would be to test this on a large number of examples to get a more confident analysis.
</details>