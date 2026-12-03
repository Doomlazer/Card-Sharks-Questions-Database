# Card-Sharks-Questions-Database

## "ACE IS HIGH, DUCE IS LOW, CALL IT RIGHT AND WIN THE DOUGH!"

This sqlite3 Database of poll questions I've personally transcribed from the TV game show Card Sharks. Questions are transcribed as closely as possible, but may contain minor discrepancies and/or typos. -DL

Epsiode numbers completed so far: 1-4

Air dates completed: 1978-4-24 through 1978-4-27

Next episode to transcribe: https://archive.org/details/cardsharks1978-bmp/S1978E005_Card_Sharks_1978_04_28_005.mp4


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
