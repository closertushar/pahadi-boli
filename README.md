# Pahadi Boli

An app to help people learn and preserve the local bolis of the hills of Uttarakhand and Himachal Pradesh, India.

> **Status: early stage.** There is no app to download yet. This repository currently holds the project plan and the first list of sentences to record.

## Why this project exists

A boli is the local spoken form that families and villages use every day. It is rarely written down or taught in schools.

In these hills, the boli changes every few kilometres. Grouping everything under one name hides those differences, so Pahadi Boli keeps each place's boli separate.

## How it will work

1. A young person picks a sentence or word in the app.
2. They ask a parent or grandparent how it is said in their village.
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

## Roadmap

- [x] Prepare the first 50 sentences
- [ ] Record and write them in the Mundhola boli
- [ ] Have other Mundhola speakers check them
- [ ] Build a first version with real recordings and simple lessons
- [ ] Add recording and checking inside the app (Android, iOS and web)
- [ ] Add a second village
- [ ] Test speech recognition and speech generation on the checked recordings

## How you can help

You do not need to know how to code.

- **You speak a hill boli:** open an issue with your village, tehsil and district, and tell us how you say any of the sentences in `sentences.csv`.
- **You are a developer:** open an issue to say what you would like to work on.
- **You work on speech or language technology:** advice on dialects with very little data is welcome.

Please do not upload anyone's voice recording, full name or phone number to this repository.
