# Term 1 - Week 6: Language Models

---

## 1. Homework & workshop assignments -> [`homework/`](homework/)

**What was the assignment?**

This week was about language models. The workshop notebook has three parts: word embeddings (every word is a list of numbers), RNN and LSTM (reading word by word and remembering), and transformers (a word gets its meaning from the words around it). The big assignment was to test a ready-made sentiment model: choose a context, write at least 12 test sentences, label them myself first, run the model, look at the mistakes, do a bias test and write my opinion at the end.

**What did I hand in?**

- [`Week6_Workshop_Student.ipynb`](homework/Week6_Workshop_Student.ipynb) - the workshop notebook with the exercises from sections 1-3 and the big assignment in section 4.

My context was a health clinic that wants to use the model to read feedback from patients. The model gave the same label as me for 6 of 13 sentences. It said that all four Polish sentences were negative, and it was 94 to 100 % sure even when it was wrong. In the bias test, after "The surgeon said that" the word "he" was about six times more likely than "she".

**What did I find difficult, and how did I solve it?**

The topic was hard for me at the start, especially the difference between an RNN and an LSTM. It helped me to think about it like this: an RNN is a reader without notes and an LSTM is a reader with a notebook. It was also hard to explain why the model made a mistake, and not only that it made one.

**Use of AI tools:** I used Claude to run the code, to help me write the texts and to explain the parts I didn't understand. I chose the context, labelled the sentences and made the predictions myself, and I read the whole notebook.

### Checklist
- [x] My workshop / homework files are in `homework/`
- [x] Everything runs without errors, or I explained what does not and why

---


## 2. Hackathon prototype -> [`hackathon/`](hackathon/)

**Project title:** Autonomous Driving Sentiment Monitor

**My pair partner:** Luuk Aalders

**Tool we had to use:** a pre-trained sentiment model from Hugging Face (we used RoBERTa), run with the transformers library

**SDG we had to address:** SDG 9 - Industry, Innovation and Infrastructure

**Link to the live thing:** [demo video](hackathon/demo_video.mp4) (code also in Luuk's repo: [LuukAalders/Hackathons](https://github.com/LuukAalders/Hackathons))

**Who did what?**
Luuk made the product and I did everything else.

The problem, the user, how the data is collected, the model test, how to run it and the ethical reflection are in the [hackathon README](hackathon/README.md).

### Checklist
- [x] Prototype code (or export / workflow file) is in `hackathon/`
- [x] This week's slides are in `hackathon/`
- [x] The prototype actually runs, and I wrote down how to run it
- [x] Ethical reflection written above

---

## 3. Presentation -> [`presentation/`](presentation/)

*Only fill this in for the week your group was selected to present. You need at least **one** of these across the whole term.*

- [ ] My group presented in this week
- [ ] Slides are in `presentation/`
- [ ] Proof of the live demo is in `presentation/` (recording, screenshots, or link)

**How did it go? What would I do differently next time?**

---

## 4. Reflection

**What is the most important thing I learned this week?**

I learned that the order of words matters. "Good, not bad" and "bad, not good" have the same words, but only RNN/LSTM and transformers can tell the difference.

**Where does this connect to "AI for Good"?**

A model copies the stereotypes from the texts it learned from. After "The surgeon said that", the model chose "he" about six times more often than "she".
