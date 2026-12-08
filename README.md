# [WIP] Orurimi - a Runyankole Translator

> EN -> RNK <!-- > EN <-> RNK ? -->

## Introduction

Made specifically for Gen Z Ugandans who may struggle with acquiring their mother tongue (myself
included), Orurimi aims to provide accurate translations for the [Nkore language][nkore-wiki].
Spoken in southwestern Uganda, Runyangole-Rukiga is of cultural and historical significance in
Uganda, specifically for the Banyankole/Bahororo and Bakiga people.

<!-- Check it out at [placeholder](https://example.com) -->

## Project Background

1. **Data Collection**: Scraping data from various sources in Runyankole-Rukiga.
2. **NLP**: Processing and training models for accurate translations.
3. **Web Application**: Deploying a user-friendly web app for global access.

## Project Structure

- `data/`: Collected and preprocessed data.
- `models/`: Trained models and training scripts.
- `webapp/`: Web application code.
- `notebooks/`: Jupyter notebooks for data and model exploration.
- `docs/`: Project documentation and resources.

## How to Use

```bash
git clone https://github.com/wyrdwon/orurimi.git
cd orurimi
uv init
uv run src/app.py
```

[nkore-wiki]: https://en.wikipedia.org/wiki/Nkore_language
