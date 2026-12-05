# Card-Sharks-Questions-Database

## "ACE IS HIGH, DUCE IS LOW, CALL IT RIGHT AND WIN THE DOUGH!"


[Click to list questions from db](https://doomlazer.github.io/Card-Sharks-Questions-Database)

This is a sqlite3 Database of poll questions I've personally transcribed from the TV game show Card Sharks. Each question is transcribed as closely as possible, but may contain minor discrepancies and/or typos. -DL

Most recently completed episode: 102

Air dates completed: 1978-4-24 through 1978-9-12

Missing episode numbers: 016,

Next episode to transcribe: https://archive.org/details/cardsharks1978-bmp/S1978E104_Card_Sharks_1978_09_14_104.mp4


### sqlite> PRAGMA table_info(questions);

0|episode|INTEGER|0||0

1|year|INTEGER|0||0

2|month|INTEGER|0||0

3|day|INTEGER|0||0

4|questionNumber|INTEGER|0||0

5|question|TEXT|0||0

6|answer|INTEGER|0||0

### Command format to add new question:

INSERT INTO questions VALUES (episode, air date year, month, day, episode question number, question text, answer);

### Example command:

INSERT INTO questions VALUES (003, 1978, 4, 26, 4, "We asked 100 married women in a California studio audience, do you have a secret bank account your husband doesn't know about?", 14);

### Why do this?:

I've always enjoyed Card Sharks's simple but engaging format. These days, the "questions designed to test your ability to judge human nature" provide an interesting time capsule of the prevailing norms from a by-gone era. 

I couldn't find a compreshesive resource of Card Shark questions, and what I did exist was cluttered with other episode information about the contestants and outcomes that I don't care to capture. 

Collecting as many questions as I can in a light-weight sqlite3 database will perhaps allow me to reuse them in other personal projects down the road.
