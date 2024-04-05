<details><summary>Jun 9</summary>

* First meeting: Discussed project idea -> understand the accuracy of large language models as a function of N (the context length) and the depth of concepts that are embedded in the context.
* Ideas: 
  * run experiments to see how accuracy changes based on input length (context length) and concept depth.
  * given a concept, is there anything in the network that 'makes it happen'? Can pick a few concepts and see how 'good' they are.
  * the meaning of concepts (reasoning) vs facts and understanding if a model produces a concept or a fact.


Next steps:
- [x] Look at ECE1786 (Creative Applications of Natural Language Processing).
- [x] Read paper: _Concepts Versus Facts: The Best of Both Worlds_.
</details>

<details><summary>Sep 13</summary>

* First meeting of the year: Discussed project direction and initial steps.
* The big idea of the project is to measure accuracy of large language models as a function of N (the context length) and the depth of concepts that are embedded in the context.
* First, leave concepts out of the picture – will come back to it later.
* Always, ask what has been learned when data / results are produced.
* Resources to look at:
  * _LLAMA 2: Open Foundation and Fine-Tuned Chat Models, talks about training data used_
  * _A Theory of Concepts in Large Language Models_
  * GPT4ALL

Next steps:
* Read literature on the topic of how to create / find a dataset.
* Find a dataset of text written by humans. The dataset should be similar to what is used for OpenAI.
* Measure GPTs accuracy of predicting the next word for different context lengths.

  a. Feed in one word and see if the next word GPT predicts is the same as the one in the dataset. In this simple experiment, if they are the same then it counts as accurate.

  b. Then feed it the first two words and check for accuracy again.

  c. Continue doing this for various context lengths to determine the accuracy as a function of the context length. 
    * Things to think about: asking GPT to predict only one next token may not work (maybe need to ask for ~two-three and throw away anything after a space), which value to use for the temperature parameter
</details>

<details><summary>Sep 27</summary>
Measuring accuracy:

* Regarding data to use for measuring accuracy: shouldn’t be a problem to use data that could have been present during training since the models only went through one epoch (shouldn’t be a lot of memorization)
* Keep an eye out for unethical statements in the dataset: exclude these
* Start with GPT-2 because it gives output probabilities: can see how close / high the probability is for the right answer (and determine the average probability for the right answers) rather than counting the number of times the right word is predicted. GPT-2 is also a good starting point to get more exposure to working with the model itself (use Google Colab).
* Tokenization: rather than comparing the ‘next word’ output, compare the ‘next token’ output. This way, set the max_token to 1.
  * To do this, read about byte-pair encoding.
  * Tokenize the dataset, to compare the predicted next token to the correct next token (in dataset).
  * Treat a sentence as one example, tokenize it, let GPT predict next token and look at probability.

Proposal document:
* Research question: Does measurements of accuracy as a function of context length and perhaps other things give us any insights as to how and why a machine that appears to understand concepts came about? Does it give us any insights about how the big ones got so smart?
* Background: what happened with transformers (and how they are trained), GPT, concepts (look/hunt through literature/papers)
  * For literature reviews: look at title and abstract. Decide if you want to read it, if yes then scan it first.
  * For each paper, write a tiny summary and create latex bibliography.
* Goals: measure accuracy and figure out what the output means.
* Approaches and methods: instrument a model to measure accuracy – deal with issues of tokenization, looks for insights and ask why?

Next steps:
* Work on proposal document (read literature for background/research question, goals & objectives, approaches & methods)
* Depending on the amount of time left after finishing the proposal -> the next technical step is to continue with accuracy measurement using GPT-2 as explained above (start with getting familiar with GPT-2 and tokenization)
</details>

<details><summary>Oct 11</summary>

* Use accuracy (1 for correct next token and 0 for incorrect next token) since can't convert probability to accuracy and newer versions don't output probabilities.
* For this, can use different methods to select the next word from the probabilities:
  * Greedy method.
  * Sampling -> here there are two parameters to play with (temperature and top p).
* It is better to use longer examples because of the noise in the data.
  * For example, some words are very likely to come together (etc. pairs of words that are very likely to be beside each other) so the accuracy for them will be higher (noise).
* An idea for concepts: given an input that has a sequence of concepts, can the model identify or detect (or come up with) the next concept (measuring if concept comes out given a sequence of concepts as input) -> “Can the model predict concepts later on given input with concepts?”
  * Can even use GPT-4 to list the concepts in the input sequence or use NLP techniques such as BERT score.

Next steps:
* Measure the token accuracy with different selection methods: greedy and sampling with a few different temperature and top p settings.
* Measure the token accuracy as a function of GPT-2 sizes (definitely try the smallest and largest versions - does the accuracy get much worse with the smallest version?).
  * Later on, can try with GPT-3.5 or GPT-4 to see the trend.
* Create a dataset of about 100 examples where each example has length of about a 1000 for the experiments.
  * Also important to look at single examples when doing analysis.
</details>

<details><summary>Oct 25</summary>

* Want to use the greedy selection method since we are just predicting one token and testing accuracy so don’t need to run anymore sampling experiments.
* Fit a line to the datapoints to look at the trend. Maybe the data will be smoothed out with more examples.
* Look at all possible tokens that could be predicted by the model.
* To speed up: batching and use GPU.
* Start at the beginning of a section or sentence that has growing complexity for each example.
* Potentially can use two different types of dataset:
  * Dataset of simple English that isn’t technically complex (similar to now)
  * Dataset that is technically complex. For example, dataset on dental surgery.
* When concepts come into play in this work, we want to measure accuracy as a function of different input contexts (higher level concepts). Does the accuracy change? How do we know level of a concept? (Only know level of a concept qualitatively)
* Can use GPT to create a dataset. Ask it a concept and the generated text can be used as a dataset.

Next steps:
* Figure out how to speed it up by batching and using GPU.
* Use dataset of different articles.
  * Try on more examples. Does it smooth out?
  * Fit a line to see the trend.
* Try different models.

</details>

<details><summary>Nov 8</summary>

* Thinking about if the results make sense?
  * Explain it logically.
  * Maybe explain it mathematically (can a proof be written that explains the shapes of the curves)?
    * Equation for the likelihood of getting the next word right.
    * Can have a few intuitive parameters such as the position (context length) and the vocabulary: after 1st word is predicted, the number of possible next words decreases and after the 2nd word is predicted, the possible next words decreases even more. A parameter could also be the rate of decline of the number of possible words given the context words. -> Equation for the probability as a function of the parameters. 
* There can always be perfectly reasonable alternatives (etc. other tokens) that the model chooses to predict.
* Can make a model that could come up with a smooth version of the trend (playing with statistics).
* Can also measure accuracy for top 2, top 3 and top 4 for GPT-2. Right now checking top 1 but can see if the correct token is in the top 3 most probable words.
* Interesting to see curve of GPT-3.5 and GPT-4.
* Good to clean up the dataset by hand (make sure there are no unnecessary tokens).
* Concepts: creation of concepts - given input concept, output the concept.
  * Measure by hand or build GPT-4 classifier that says if the concepts match (etc. given input and output concepts – “are these things the same?”).
  * Start with measuring by hand.

Next steps:
* Thinking about the data and what it means in terms of predictions.
  * Explain curves logically and maybe mathematically.
* Add examples to the dataset (have 100 examples in total) and clean the dataset.
* Try top 2, top 3 and top 4 accuracy measurements.
* Try GPT-3.5 and GPT-4.

</details>

<details><summary>Nov 22</summary>

* Data cleaning/preprocessing:
  * Continue doing a bit more preprocessing (scanning the data + RegEx)
* Interesting observation that the lines are tracking each other.
* Add in error checking using assert statements and checks such as ensuring the probabilities sum to one.
* Get more data points (more context lengths).
  * Can zoom into a certain area and get more points there.
  * Does it become more jaggy?

Next steps:
1. Continue to clean the data.
2. Try more context lengths.
3. Add in error checking.
4. Mathematical explanation: thinking about a model that has few parameters that exhibit the behavior of the curve.
5. Try GPT-3.5

</details>

<details><summary>Dec 6</summary>

* Discussion of interim report and literature review
  * Past work on accuracy measurements
  * Level of concepts (hierarchical knowledge representation)
  * Datasets of question answering - do any of them characterize the questions based on complexity? How the model is able to answer the questions when the complexity is ramped up?
  * Look for papers that help craft such a dataset (hierarchy).
  * Measure the accuracy as a function of the level of the concept expressed in the context.

Next steps:
1. Literature review and interim report.

</details>

<details><summary>Jan 10</summary>

* Continue with the same dataset for accuracy measurements as a function of context lengths (use GPT-3.5 and GPT-4)
* Can start with a simple question-answering dataset with two complexity levels for accuracy measurements as a function of concepts.

Next steps:
1. Interim report.
2. Continue accuracy measurements as a function of context length (GPT-3.5 and GPT-4).
3. Start concept exploration.
</details>

<details><summary>Jan 24</summary>

* Investigate tokenization of GPT-3.5 and GPT-4 using tiktoken or other possible engineering solutions to match the tokenization as much as possible. 
* If tokenization is not possible, switch to next word instead of next token comparisons explained below.

Next steps:
1. Investigate results of tokenizer or other possible solutions to tokenization for GPT-3.5 and GPT-4. 
2. If the tokenization approach is not possible, move to next 'word' comparisons. To do this, predict the next 10 tokens using GPT and split the result at whitespace. Take the first chunk of text before the whitespace as the predicted word and check if it is correct.

</details>

<details><summary>Feb 7</summary>

* Do a few sanity checks such as checking what the output is if you predict a few tokens rather than just one or varying the temperature.
* In terms of concept work, define the objective to be measuring accuracy as a function of complexity.

Next steps:
1. Do a few sanity checks and then measure the accuracy as a function of context length for all examples using GPT-3.5.
2. Possibly repeat measurements with GPT-4.
3. Measure accuracy as a function of complexity by either creating a small dataset or using an existing QA dataset.

</details>

<details><summary>Feb 21</summary>

* Investigate certain context lengths by doing manual checks of predictions.
* Clean up the data to validate plots.
* Measure accuracy at a few more context lengths where there are interesting results.
* It could be interesting to compute average accuracy per example to compare the difficulty level of text.
* Focus on accuracy as a function of context length. A possible way to start work on accuracy as a function of concepts/complexity could be to do a few average accuracy measurements on an easy text versus a hard text but this is a stretch goal.

Next steps:
1. Do a few manual checks / manual analysis (etc. look at what happens at context lengths that have low accuracy and at the predictions that are wrong).
2. Clean up the data, especially when there is links at the end of the texts (go through the data and remove anything past a certain point, replacing shorter articles).
3. Add more context lengths (at interesting parts).
4. Rerun experiments and then run GPT-4.
5. Spend a bit of time thinking about what the curves mean.
6. Look at average accuracy for each example to compare difficulties of text.
7. As a stretch goal, for accuracy as a function of complexity - can take a few examples from easy vs hard texts (children's books vs advanced philosophy) and compute average accuracy.

</details>

<details><summary>Mar 6</summary>

* Continuing with next steps from above.

</details>

<details><summary>Mar 20</summary>

* Discussion of final experiments to run, plots to produce and analysis to conduct.
* Discussion of final presentation.
* Discussion of final thesis document.

Next steps:
1. Run both GPT-4 turbo and GPT-4.
2. Investigate the knee in the curves (the point after the sharp increasing slope where the curve starts to plateau).
3. Run regression on the curves after the knee to compare the slopes (especially the downward slope in GPT-3.5).
4. Final presentation.
5. Final document.

</details>

<details><summary>Apr 3</summary>

* Discussion of final document.

Next steps:
1. Writing final document.
</details>