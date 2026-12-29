# AI Help Desk Assistant

I fix computers on the side, so I made this to learn how to get a few AI steps working together on something I actually know.

You type in a tech problem. It figures out what kind of issue it is and how urgent, looks for a matching guide, writes a reply, then double checks that reply against the guide. Nothing counts as approved until you say so, and it all gets saved to a SQLite database.

It runs locally with Ollama, so it's free and tickets don't leave your computer. I run it on a GTX 1650 Super. The first ticket is slow while the model loads.

## Running it

Install Python 3.10+ and [Ollama](https://ollama.com/download), then:

```
ollama pull llama3.2
python main.py
```

`python evaluate.py` runs the 20 sample tickets and prints the score.

## How it's doing

It got the type right on all 20 sample tickets. Urgency started at 18 out of 20.

I typed in a ticket about clicking a link in a weird email and entering a password, and it called that medium urgency. That should be high, so I added a rule that makes every security ticket high no matter what the model says. Now it's 19 out of 20.

The sample tickets are pretty clean, so messy real ones would probably score lower.

## Next

* Add tickets from repairs I've done
* Write more guides
* Find the last urgency miss
