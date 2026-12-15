# Pahadi Boli

An app to help people learn and preserve the local bolis of the hills of Uttarakhand and Himachal Pradesh, India.

> **Status: early stage.** There is no app to download yet. This repository currently holds the project plan, the game plan, the first list of sentences to record and a template for village-made words.

## Why this project exists

A boli is the local spoken form that families and villages use every day. It is rarely written down or taught in schools.

Grouping everything under one name hides how people really speak, so Pahadi Boli keeps each place's boli separate.

## Boli changes with distance

Walk from one village to the next and the boli changes a little. The accent shifts first in some places, the words in others. The further you go, the more it changes.

We record that change instead of smoothing it out:

- Every entry carries its village, tehsil, district and state.
- The same sentence is collected in many villages, so versions can be put side by side.
- People who know a neighbouring village can add how it is said there, how far away it is, and whether the **word**, the **accent** or **both** changed.
- No village's version is treated as the correct one for another village.

## Words the village made up

Every village has words that its own young people invented: for joking, teasing, time-pass talk and fun. They are in no dictionary, and they are part of the boli too.

We collect them in `village-words.csv` with what they mean, when people say them and the mood they carry (joke, teasing, time-pass or praise). Anyone using the words later, including an AI model, needs to know that a word is teasing and not polite.

Ground rules:

- Rude words are welcome but must be marked `18+`, and are hidden from learners by default.
- No entry may name or point to a real person.
- Words that insult someone's caste, religion, gender or disability are not published.

## Who it is for

Mainly people who have lived in their village for a long time and know its boli well. Learners, and families who have moved away, benefit from what they share.

## A game, level by level

People contribute by playing. Each level is a short set of tasks, from everyday greetings to village jokes, the next village's boli and an elder's story. Finishing a level, and having other villagers confirm the answers, is planned to earn a payment. Amounts are not decided yet. The full plan is in [GAME.md](GAME.md).

## How it will work

1. A player opens a level and gets a sentence or word.
2. They answer from their own knowledge, or ask a parent or grandparent.
3. They record the answer, with the speaker's consent.
4. They write it in Devanagari and add the meaning in Hindi.
5. Other speakers from the same place check it.
6. Learners hear real voices from that village and practise.

## Principles

- **Village first.** Every entry is tagged with the place it comes from.
- **Local speakers decide what is correct.** AI does not.
- **Consent comes first.** No recording is added without the speaker's permission. Permission to use a voice for AI training, or to make an AI copy of it, is asked for separately.
- **Written in Devanagari**, following how people in that place actually speak.

## Where we are starting

The first village is Mundhola, in Tyuni tehsil, Dehradun district, Uttarakhand. More places in Uttarakhand and Himachal Pradesh will follow one at a time.

## What is in this repository

| File | What it holds |
| --- | --- |
| `README.md` | This page |
| `sentences.csv` | 50 everyday Hindi sentences to translate and record |
| `village-words.csv` | Empty template for words a village made up |
| `GAME.md` | Levels, checking and payment rules |

## Roadmap

- [x] Prepare the first 50 sentences
- [ ] Record and write them in the Mundhola boli
- [ ] Have other Mundhola speakers check them
- [ ] Collect the first village-made words
- [ ] Build and test the level game with a few families
- [ ] Decide payment amounts and the monthly budget
- [ ] Add recording and checking inside the app (Android, iOS and web)
- [ ] Add a second village and compare the two bolis
- [ ] Test speech recognition and speech generation on the checked recordings

## How you can help

You do not need to know how to code.

- **You speak a hill boli:** open an issue with your village, tehsil and district, and tell us how you say any of the sentences in `sentences.csv`.
- **You are a developer:** open an issue to say what you would like to work on.
- **You work on speech or language technology:** advice on dialects with very little data is welcome.

Please do not upload anyone's voice recording, full name or phone number to this repository.
