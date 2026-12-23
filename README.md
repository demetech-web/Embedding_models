Word2Vec In-Class Task

Group / Pair Members: [udeme Enobong]
Train a Word2Vec model from scratch on a 52-sentence corpus covering three everyday topics, then evaluate what it learned.

Files in This Repository

• word2vec_task.py — Trains the Word2Vec model and prints vocabulary size, vector values, nearest neighbours, pair similarities, and the "wifi" lookup check.
• requirements.txt — Python dependency (gensim==4.4.0).
• README.md — Project setup, task answers, printed outputs, and reflection.

Setup and Run

Use Python 3.13 (since gensim==4.4.0 provides prebuilt Windows wheels up to Python 3.13):
powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe word2vec_task.py
Use code with caution.

Task 1: Explore the Corpus

The 52-sentence corpus covers three main topics, with a few sentences bridging two topics (such as students streaming a match using phone data):
• Football: striker, keeper, coach, match, goal
• Mobile phones & telecoms: phone, data, airtime, recharge, network
• School & academics: teacher, students, principal, classroom, exam

Task 2: Train the Model

Trained with gensim.models.Word2Vec using vector_size=50, window=3, min_count=1, sg=1, epochs=200, seed=42, and workers=1.
• Vocabulary size: 179
• First 10 values for 'striker':
text
[ 0.1376 -0.0179  0.1955 -0.0845  0.0098  0.2045 -0.0857  0.2756 -0.1191  0.0369]
Use code with caution.

Task 3: Test the Model


1. Top 5 Neighbours

text
Top 5 neighbours of 'striker':
  told         0.9171
  more         0.9046
  shoot        0.9013
  when         0.8990
  loudly       0.8760

Top 5 neighbours of 'data':
  your         0.9172
  expires      0.9054
  bundle       0.9029
  buy          0.8842
  call         0.8671

Top 5 neighbours of 'teacher':
  our          0.9366
  exam         0.9177
  wrote        0.9170
  timetable    0.9134
  marked       0.9051
Use code with caution.
Most content words belong to the right topic (shoot for striker; expires, bundle, buy, call for data; exam, wrote, timetable, marked for teacher). Because the corpus is small, filler and descriptive words sitting inside the 3-word window of a single sentence (told, more, when, loudly, your, our) also scored near the top.

2. Pair Similarity Predictions vs. Actual Scores


Pair	Prediction	Actual Score	Result
striker–keeper
	High	0.7614	Matched
teacher–principal
	High	0.8128	Matched
data–airtime
	High	0.7610	Matched
striker–exam
	Low	0.5430	Matched (lower than same-topic pairs, though raised by shared words like the)
teacher–airtime
	Low	0.3357	Matched

2. Pair Similarity Predictions vs. Actual ScoresExport to Sheets

3. Vector Lookup for "wifi"

Asking for model.wv["wifi"] raises KeyError: "Key 'wifi' not present". Word2Vec only learns vectors for whole words seen in the training corpus, and "wifi" never appears in any of the 52 sentences.

Task 4: Reflect

Even on 52 short sentences, the Skip-gram model separated the three topics in pair comparisons: same-topic pairs (teacher–principal at 0.8128, striker–keeper at 0.7614, and data–airtime at 0.7610) all scored well above cross-topic pairs (striker–exam at 0.5430 and teacher–airtime at 0.3357). It struggled to separate true topic words from one-off sentence neighbours, so words like told, when, your, and our topped the nearest-neighbour lists simply because they sat within the 3-word window. It also failed on unseen words (KeyError: "Key 'wifi' not present") because it stores one fixed vector per exact training word. To perform like a real-world model, it would need millions of varied sentences, filtering or subsampling of common filler words, and subword embeddings such as FastText to handle out-of-vocabulary words.
