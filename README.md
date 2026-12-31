# ITIL Memory Trainer

[![Play Online](https://img.shields.io/badge/Play_Online-167344?style=for-the-badge&logo=github)](https://f1ackmonkey.github.io/ITILMemoryGame/)

Practice ITIL 4 terms and definitions with **74 cards across seven topics**. [Play in your browser](https://f1ackmonkey.github.io/ITILMemoryGame/) with the included deck loaded automatically, or download the game for offline study.

## Play offline

1. Download or clone the repository. If you downloaded a ZIP, extract it first.
2. Open [ITIL_Memory_Game.html](ITIL_Memory_Game.html) from the project folder in Chrome, Edge, or Firefox.
3. Click **Choose card file** and select [itil_cards.csv](itil_cards.csv) from the same folder.
4. Try the default **Management practices** flashcards. Read the definition, recall the term, then select **Reveal answer**. Mark yourself **Got it** or **Missed it** to advance.

When you open the HTML file directly, select the CSV each time you open or refresh the page. Over HTTP or HTTPS, the trainer tries to load `itil_cards.csv` from the same directory automatically. If the deck doesn't appear, use **Load card file**.

## Study controls

Choose one topic or **All topics** for a shuffled round. Use **Definition → term** to practice naming concepts or **Term → definition** to practice explaining them.

| Mode | How to play | Keyboard shortcuts |
| --- | --- | --- |
| Flashcards | Reveal the answer and any memory cue, then grade yourself. | `Space` reveals the answer. `1` marks a miss and `2` marks a correct answer. |
| Multiple choice | Pick from up to four answers, review the feedback, then select **Next card**. | Press the answer number (`1`–`4`), then `Enter` to advance. |

If shortcuts stop working after you change a setting, click the question text to move focus out of the dropdown.

At the end of a round, review your score and any missed cards. Choose **Retry missed cards** to practice just those cards or **New round** to reshuffle the full selection.

**Progress resets** when you change the topic, mode, or direction, load a deck, or refresh the page. Scores are not saved between sessions.

## Included topics

| Topic | Cards |
| --- | ---: |
| Continual improvement model | 7 |
| Core concepts | 17 |
| Four dimensions | 5 |
| Guiding principles | 7 |
| Management practices | 15 |
| Practice details | 14 |
| Service value system & chain | 9 |

The cards use paraphrased study material. They are not official exam questions or verbatim ITIL definitions.

## Add cards or create a deck

Edit `itil_cards.csv` in a spreadsheet or text editor, or create a separate file using this format.

```csv
category,term,definition,cue
Management practices,Incident management,"Restore normal service quickly, minimizing disruption.",Restore service
Management practices,Problem management,Identify and manage the causes of incidents,
```

- Include a header and at least one card. Every card needs a `category`, `term`, and `definition`. Each term must be unique within its category.
- The `cue` column is optional. If you include it, keep the trailing comma on rows with an empty cue, as in the second example.
- Use the same number of fields on every row. Put double quotes around fields containing commas.

Save as **UTF-8 comma-separated CSV**, then click **Load card file** and select the saved file. New categories appear automatically in **Topic**.

For multiple choice, include at least two distinct answers in the selected direction. The trainer looks for alternatives in the same topic first, then in other topics. If it finds none, it shows a flashcard.

## License

[MIT License](LICENSE)
