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
* The big idea of the project is to measure training accuracy of large language models as a function of N (the context length) and the depth of concepts that are embedded in the context.
* First, leave concepts out of the picture – will come back to it later.
* Always, ask what has been learned when data / results are produced.
* Resources to look at:
  * _LLAMA 2: Open Foundation and Fine-Tuned Chat Models, talks about training data used_
  * _A Theory of Concepts in Large Language Models_
  * GPT4ALL

Next steps:
- [ ] Read literature on the topic of how to create / find a dataset.
- [ ] Find a dataset of text written by humans. The dataset should be similar to what is used for OpenAI.
- [ ] Measure GPTs accuracy of predicting the next word for different context lengths.

  a. Feed in one word and see if the next word GPT predicts is the same as the one in the dataset. In this simple experiment, if they are the same then it counts as accurate.

  b. Then feed it the first two words and check for accuracy again.

  c. Continue doing this for various context lengths to determine the accuracy as a function of the context length. 
    * Things to think about: asking GPT to predict only one next token may not work (maybe need to ask for ~two-three and throw away anything after a space), which value to use for the temperature parameter
</details>