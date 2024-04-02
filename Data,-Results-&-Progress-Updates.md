<details><summary>Before September</summary>

Building background knowledge:
* Watched lectures of ECE1786 and looked at assignments.
* Read paper: _Concepts Versus Facts: The Best of Both Worlds._
</details>

<details><summary>Sep 13 - Sep 27</summary>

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

<details><summary>Sep 27 - Oct 11</summary>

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
    * Playing around with some examples and looking at the results, it seems that with little context, the model doesn't do well but it can also struggle with too much context. The next step would be to test this on a large number of examples to get a more confident analysis.
</details>

<details><summary>Oct 11 - Oct 25</summary>

* Looking for a suitable and usable dataset to use for testing the accuracy (long text of good quality and that doesn't require lots of knowledge in a specific domain - etc. scientific articles).
  * Settled on the dataset of Wikipedia articles (includes only articles classified as "good"): https://www.kaggle.com/datasets/jacksoncrow/wikipedia-multimodal-dataset-of-good-articles

* To measure accuracy at various context lengths, can use one long example to generate many inputs at different context lengths. I created a list of context lengths that I think are meaningful: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 20, 30, 50, 75, 100, 150, 200, 250, 300, 350, 400, 500, 700, 1000] since using every context length from 1 to 1000 takes a very long time. I think using some scale like this will still show the patterns.

* Wrote the code to measure the accuracy (1 if the correct token is generated, 0 if incorrect) at the context lengths mentioned above. For each context length, I randomly select a context within the whole snippet of text 50 times. This means that there are 50 examples (inputs) for each context length leading to 50 accuracy estimates for each context length. This method allows to specify the model to use and the selection method (etc. greedy or sampling with some temperature and top-p parameter). The results are saved in a file (including context length, start index of the input within the text snippet and accuracy) and they are plotted to visualize accuracy as a function of context length. Code is in measuring_accuracy_gpt2.ipynb.

* Started testing different experiments for 50 examples coming from the "Aloe Vera" Wikipedia page:
  * 50 examples with GPT-2 (small) and greedy selection
  * 50 examples with GPT-2 (small) and sampling selection (temperature = 0.5, top-p = 0.7)
  * 50 examples with GPT-2 (small) and sampling selection (temperature = 1, top-p=0.7)
  * 50 examples with GPT-2 (X-Large) and greedy selection (this was tested for a maximum context length of 300 due to the long running time).

So far, between the GPT-2 small models, the greedy algorithm seems to be doing well (better) while the method with increased temperature is getting lower accuracy. This is expected as temperature increases creativity which decreases the accuracy of prediction relative to the ground truth. The GPT-2 X-Large model seems to better than the other settings.

</details>

<details><summary>Oct 25 - Nov 8</summary>

* Adjusting code such that it uses batch inference and GPU in order to reduce the time it takes to run experiments.

* Gathering data and pre-processing it using the Wikipedia dataset.
  * Each example is a different Wikipedia article.
  * Each example is 1000 tokens.

* Running experiments, plotting and analyzing: the code and plots can be seen in the measuring_accuracy.ipynb notebook.
  * GPT-2 small vs extra large starting with 49 examples.
  * Adding more context length points (making predictions at more context lengths).
  * Adding more examples (going to 75 examples)

* Current observations:
  * GPT-2 extra large continuously performs better than GPT-2 small.
  * Adding more examples makes the plot slightly smoother.
  * The trend over all experiments tends to first increase quickly and then plateaus as context length increases (and sometimes slightly decreases at very high context lengths). This trend makes sense as it seems that at the beginning of an example, changes in the context length (etc. changes between 1 and 5) will significantly impact the ability of the model to predict correctly. With medium to large context lengths, it seems that differences will not significantly change the performance. It also seems that with a very large context, it might be harder for the model to predict correctly since there is a lot of information built up in the context.
</details>

<details><summary>Nov 8 - Nov 22</summary>

* Increase the number of dataset examples to a total of 100.
* Start cleaning/preprocessing the dataset.
  * Look closer at the data to understand it.
  * The original dataset contains information about images and their captions: I removed this using Regex. This made the curve slightly smoother.
* Ran the GPT-2 small and GPT-2 x-large on the new dataset.
  * The average accuracy trend is similar to the one above. It is interesting that there are still big peaks/drops in the average accuracy. I started checking the individual tokens at the peak/drop context lengths however it is hard to tell from this.
  * I think that plotting/getting a sense of the confidence of predictions at various context lengths would be insightful.
* Modified the code to be able to retrieve top x tokens based on probability and then measure accuracy (retrieve the top x tokens with the highest probability and see if they contain the right token).
  * Experimented with top 2, top 3, top 4.
  * Results are as expected: increasing x, increases the average accuracy. The interesting observation is that the peaks/drops in accuracy are consistent in the various top x settings but the magnitude of them does decrease with increasing x.
* Understanding of results - logically:
  * Steep increase, rate of increase slightly decreases, plateaus, maybe slightly decreases
  * At small context lengths (at the beginning of the trend): The number of tokens in the context length really matters (each additional token really helps the model). This makes sense since the model needs context in order to predict correctly (etc. "The" vs "The cat").
  * Then the rate of increase begins to slowly decrease. This makes sense since after the model has gotten the initial context and what the article is about, it is able to predict more accurately and each new token is not as important.
  * The average accuracy plateaus (etc. having a 100 tokens vs 400 tokens does not really matter). This also makes sense since the model understands the what the article is about and more or less of the language style. Therefore, adding more tokens to the context length does not really change the results.
  * Then it looks like the curve slightly decreases (maybe this is just noise): this might be because the model is receiving way to much information and it is very hard for it to predict - this is an understandable behavior in humans.
* Understanding of results - mathematically:
  * The first step can be to look at probabilities as mentioned above. Maybe the curve could be modelled as piecewise linear, log (under the assumption that the trend doesn't start decreasing), sigmoid.

</details>

<details><summary>Nov 22 - Jan 10</summary>

* Literature review on prior accuracy measurements, potential datasets.
* Exploration of current dataset and cleaning methods, exploration of other datasets to use and error checking for accuracy measurement code.
* Writing interim report.
</details>

<details><summary>Jan 10 - Jan 24</summary>

* Writing interim report.
* Working on accuracy measurement as a function of context length using GPT-3.5.
  * I have written the code for this however since the tokenizers for newer GPT models are not available, cannot directly compare the next token as was done for GPT-2.
  * Experimented with tiktoken library although it looks like the tokens do not fully agree. Another possible way to measure the accuracy would be to predict the new few tokens and then compare the next word by splitting at a whitespace.
</details>

<details><summary>Jan 24 - Feb 7</summary>

* Explore the tiktoken library for tokenization of data for GPT-3.5 and GPT-4.
  * Compared the results to the tokenizer tool available here: https://platform.openai.com/tokenizer
  * Results seem the same.
* I started to investigate the results from last time and several GPT responses to various texts and what I noticed is that tiktoken tokenizes characters along with whitespaces (one token includes characters and a whitespace), however the results from the GPT API call do not include single tokens with characters and whitespace.
  * For this, there is the simple solution of stripping the 'correct token' from the ground truth dataset of leading and trailing whitespaces when comparing the GPT output.
* Since these results seemed promising, I tried out the accuracy measurement for GPT-3.5 (stripping whitespaces for the ground truth tokens) for all 33 context lengths for three different Wikipedia articles.
  * The accuracies were non-zero but not very high. As a sanity check, I compared the results/outputs with the predictions that GPT-2 small makes on these examples. Surprisingly, GPT-2 small did better on 2 of the 3 articles.
  * I looked more closely at the predictions that GPT-3.5 was making and it seems that it is unable to predict the correct token when the context length is very small, however GPT-2 small does predict it.

</details>

<details><summary>Feb 7 - Feb 21</summary>

* Conducted a few sanity checks that were discussed last time.
* Discovered the ability to retrieve top 1, top 2, top 3, top 4 and top 5 predictions along with log probabilities for GPT-3.5 using the API - altered the code to be able to measure and report top-p predictions for GPT-3.5.
* Measured accuracy as a function of context length for all 100 examples using GPT-3.5 for top 1, top 2, top 3, top 4 and top 5 token predictions.
* Plotted the results and compared them to GPT-2 small and x-large models.
  * With regards to GPT-3.5, it follows a similar trend to the older versions and accuracy increases as expected for higher p values in top-p experiments.
  * In comparison to GPT-2, GPT-3.5 mostly performs better, however there are some instances, especially at large context lengths where GPT-2 outperforms it.
* Looked deeper at potential datasets that could be used for accuracy as a function of complexity.

</details>

<details><summary>Feb 21 - Mar 6</summary>

* Investigation of GPT-3.5 results.
* Cleaning and preprocessing of data.
* Adding code to compute average accuracy per example to get estimates of text difficulty and compare this across different models.
* Adding context lengths.
* Starting to rerun experiments.

</details>

<details><summary>Mar 6 - Mar 19</summary>

* Rerunning all experiments with new changes to data and more context lengths using GPT-2 small, GPT-2 x-large and GPT-3.5.
  * Same trend holds for both GPT-2 models and GPT-3.5 except that there is larger evidence for a slight decrease in accuracy at larger context lengths for GPT-3.5.
  * As expected GPT-3.5 has the highest accuracy followed by GPT-2 x-large and then GPT-2 small.
* Visualizing and analyzing results; comparison of all models for top-1 and top-5 predictions & comparison of top-1, top-2, top-3, top-4 and top-5 for each model.
  * GPT-3.5 has smoother curves than GPT-2 small and GPT-2 x-large.
* Measuring accuracy as a function of context length using GPT-4.
* Investigating accuracies of individual text examples to give indication of difficulty.
  * Sampling a few examples and looking at how the accuracies of different models compare for that specific example.
  * Looking at agreement of models on accuracies per example.

</details>

<details><summary>Mar 19 - Apr 3</summary>

* Finished running experiments using GPT-4 and GPT-4 turbo.
* Ran regression on accuracy data to analyze slopes and make comparisons.
* Finalized all plots and results.
* Prepared final presentation.

</details>