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
  * max_tokens definitely needs to be greater than 1 (between 3-5 and strip off everything after white space) due to tokenization. Another approach could be to ask GPT to only generate one word in the prompt.
  * Results (accuracies) are saved in JSON.
</details>