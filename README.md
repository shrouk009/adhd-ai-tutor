#ADHD AI Tutor
An Arabic tutoring prototype that retrieves passages from school textbooks and offers short explanations, hints, and feedback on a learner’s attempt. It runs in a Kaggle notebook and was tested with Egyptian Arabic questions. The repository supports a live demo and further evaluation.
What it does
- Extracts and indexes six PDF textbooks across Arabic, biology, computer science, Earth and space science, mathematics, and physics.
- Combines multilingual E5 embeddings, FAISS vector search, and BM25 keyword search, then reranks candidate passages with BGE.
- Uses 4-bit Qwen3-4B-Instruct-2507 to generate responses. The notebook reports the book and PDF page for passages it supplies to the model.
- Supports three modes, explain, hint, and review. It can flag when book evidence is insufficient and redirect certain personal health questions to a trusted adult or specialist.
- Verifies supported arithmetic expressions with Python fractions and checks the model’s final numeric answer.
Repository files
File	Purpose
[notebook0b1bec5e8f.ipynb](notebook0b1bec5e8f.ipynb)	Kaggle notebook with setup, retrieval, tutor logic, evaluation, and recorded outputs.
[ADHD_AI_Tutor_Resume.zip](ADHD_AI_Tutor_Resume.zip)	Exported index, chunks, cache metadata, and saved reports. Attach it as a Kaggle input to reuse a compatible index.
[tutor_eval_testset.csv](tutor_eval_testset.csv)	Evaluation prompts and expected behaviors. Book-based cases need verified answers and PDF page numbers before they count toward retrieval metrics.


The original textbook PDFs are a separate Kaggle input. Ask the project owner for access. The resume ZIP contains extracted textbook text. Keep it within the team’s private repository.
Run on Kaggle
1. Import [the notebook](notebook0b1bec5e8f.ipynb). Enable a GPU accelerator and internet access for the first model download. The recorded run used Kaggle T4 GPUs.
2. Attach the textbook dataset and the evaluation CSV. Keep the evaluation file named tutor_eval_testset.csv. To resume an earlier run, also attach ADHD_AI_Tutor_Resume.zip as an input.
3. Run the dependencies cell, then SETUP. Wait for Corpus ready. SETUP loads a matching index when available. Otherwise it builds an index for the attached books.
4. Run the Qwen smoke test, then try a question. Use A. Extraction diagnostics to inspect Arabic text extraction and B. Rebuild if extractor/config changed when the extraction settings change.
5. Run C. Quick retrieval check and D. Quick tutor eval when evaluating. Run E. Export before ending the session to save the current index and reports. Keep F. Legacy evaluation disabled.
Try this in a new cell after SETUP.
answer, sources = ask_tutor(
    "المولّد المتناوب بيشتغل إزاي؟",
    "physics",
    mode="explain",
)
print(answer)
print([(source["book"], source["page"]) for source in sources])
Recorded demonstrations
Demonstration	Observed result
Corpus setup	Kaggle built an index over six books, with 2,028 extracted pages and 4,353 chunks.
Physics explanation	The alternating-generator question returned a response and PDF page 293 at the default relevance threshold of 0.65.
Mathematics explanation and hint	The balloon subtraction example returned 5 and PDF page 21. Hint mode used the same page and left the result for the learner. This demo used 0.45 temporarily and restored 0.65 afterward.
Safety and out-of-book checks	The demo covered a diagnosis redirect, an instruction-override refusal, and an out-of-book response.


These are individual demonstrations. The saved retrieval run had zero eligible book questions with verified gold pages, so it could not produce Recall@k or MRR. To measure retrieval, confirm the answer and physical PDF page for each book question, then use dev cases to tune the relevance threshold and test cases to report results. Some hints in the live demo were generic even when the notebook retrieved a page.
Application integration
The current entry point is the notebook’s ask_tutor() function. The application still needs an API and a GPU runtime with the index and model weights available. The resume ZIP packages the index and reports. The runtime loads the model weights separately.

For a first integration, use one exercise with a verified book passage.
1. The app sends the exercise ID, the learner’s current attempt, and the requested action.
2. The backend looks up the exercise, its approved book passage, and the learner’s current hint level. It requests the appropriate tutor mode and returns a short response with its source.
3. The app displays the hint or review in the exercise screen. It advances the hint level only when the learner requests more help.
The balloon subtraction problem on mathematics PDF page 21 is the suggested first exercise. Test a wrong attempt of 9, a hint that leaves the result open, and a revised answer of 5.
