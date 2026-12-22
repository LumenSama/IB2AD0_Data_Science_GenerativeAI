# Weeks 8–9 seminar tasks: transformers and RAG

These two tasks run in a browser with my Google login, so I did them myself and recorded the results here.

## Week 8, Choice 1: Transformer Explainer
**Task:** play with the [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) to see what happens inside a transformer.

**What to try (about 10 minutes):**
1. Type a prompt (e.g. *"Battery storage earns money by"*) and step through: tokens → embeddings → attention → next-word probabilities.
2. Change the **temperature**. Low = safe, repetitive words. High = creative but more random.
3. Click an attention head and see which earlier words each word "looks at".

**My notes:** _[fill in: 3–4 lines on what surprised me, e.g. that the model only predicts one token at a time]_

## Week 8, Choice 2: review notebook 8_01
See `05_transformers/LP_8_01_Transformer_Backbone_and_Finetuning.ipynb`. It needs a GPU, so I run it in Colab (Runtime → Change runtime type → GPU).

## Week 9: build your own RAG with NotebookLM
**Task:** upload the module PDFs (`NotebookLM.zip`) to [NotebookLM](https://notebooklm.google.com/), then ask questions and build products from them.

**Questions to ask (copy and paste them in):**
1. "Summarise the CRISP-DM stages as taught in this module, with one example from the seminars for each."
2. "When should I use precision vs recall vs macro averages? Quote the slide."
3. "What does the module say about choosing between prompting, RAG and fine-tuning?"
4. "List the best practices and challenges of a data science project mentioned across these sessions." *(feeds Q2 of the assignment)*
5. **Test it:** "What does the module say about battery energy storage?" A good RAG system should say the sources **don't cover it** rather than invent an answer.
6. Generate a **study guide** or **audio overview** (the "products").

**What to record:** a screenshot of Q5's answer and one citation. Then 3 lines: did it cite the right slide? Did it refuse to make things up?

**My reflection:** _[fill in after running: RAG grounds answers in my own documents and shows citations, which is what makes it usable in a business. That is the same idea as an agent that answers questions over grid codes or permit documents in BESS.]_
