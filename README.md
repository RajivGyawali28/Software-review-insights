# Software Review Insights

A review analysis dashboard built with NLP and Gemini to help explore customer feedback, identify recurring patterns, and better understand software user experiences.

## Overview

Customer reviews contain useful information about what people appreciate, what frustrates them, and where a product may need attention. However, going through large volumes of feedback individually can make it difficult to recognize recurring patterns.

I built **Software Review Insights** as a capstone project for HPE DSI 313: Introduction to Natural Language Processing and LLMs. The idea was to explore how NLP techniques and an LLM could bring different aspects of customer feedback together in one place, making the results easier to examine.

The project uses a sample of the Software category from the Amazon Reviews 2023 dataset. It processes review text, groups reviews into topics, examines rating-based sentiment, extracts named entities, and uses Gemini to generate a structured interpretation of selected findings. These results are presented through an interactive Gradio dashboard.

The intended audience includes software and app developers interested in understanding customer feedback. The current implementation is an exploratory prototype rather than a production analytics platform.

## Dashboard Preview

The following screenshots show different parts of the application.

![Software Review Insights demo screenshot 1](assets/Demo%201.png)

![Software Review Insights demo screenshot 2](assets/Demo%202.png)

![Software Review Insights demo screenshot 3](assets/Demo%203.png)

![Software Review Insights demo screenshot 4](assets/Demo%204.png)

![Software Review Insights demo screenshot 5](assets/Demo%205.png)

## Features

- **Overall performance overview:** Displays the number of reviews analyzed, average star rating, and percentages of positive and negative reviews.
- **Sentiment breakdown:** Presents positive, neutral, and negative review distributions through numerical summaries and a chart. Sentiment labels are derived from star ratings.
- **Topic clustering:** Uses sentence embeddings and K-Means to group reviews into six clusters. The dashboard displays the number of reviews and negative-review percentage within each cluster.
- **Named entity recognition:** Uses spaCy to identify named entities in review text and summarize frequently detected entities and their mention counts.
- **Gemini-generated insights:** Uses topic-level statistics and representative review excerpts to generate structured findings covering customer strengths, recurring complaints, improvement opportunities, topic findings, and analysis limitations.
- **Review explorer:** Allows users to filter customer reviews by topic and sentiment, with up to 100 matching reviews displayed at a time.

## How It Works

The notebook follows a sequence of data preparation and NLP steps:

1. **Review collection:** Streams up to 1,000 entries from the Software category of Amazon Reviews 2023.
2. **Data cleaning:** Handles missing values, removes empty review text and duplicate text-rating pairs, and combines review titles with their text.
3. **Sentiment grouping:** Assigns sentiment labels based on star ratings: 1–2 stars as negative, 3 stars as neutral, and 4–5 stars as positive.
4. **Sentence embeddings:** Encodes the prepared reviews using `sentence-transformers/all-MiniLM-L6-v2`.
5. **Topic clustering:** Applies K-Means with six clusters to organize reviews based on their sentence embeddings.
6. **Entity extraction:** Uses spaCy's `en_core_web_sm` model for named entity recognition.
7. **LLM interpretation:** Sends topic statistics and selected representative reviews to Gemini, requesting a structured JSON response.
8. **Dashboard presentation:** Brings the resulting metrics, charts, entity information, Gemini findings, and review filters together in Gradio.

## Dataset and Results

The project uses the Software review file from the [Amazon Reviews 2023 dataset](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023), hosted on Hugging Face.

Rather than downloading the full dataset, the notebook streams the first 1,000 entries. In the recorded run, **882 reviews remained after cleaning and duplicate removal**.

The dashboard presents several perspectives on the collected feedback, including overall ratings, rating-derived sentiment distributions, topic-level review counts, negative-review percentages, and frequently detected named entities.

For the Gemini component, the notebook supplies topic statistics and up to three representative review excerpts per topic. Gemini returns a structured interpretation of the supplied information.

The project also includes a manual inspection of 20 reviews to examine sentiment labeling. This preliminary check highlighted cases where negative and neutral feedback could be confused. It is not a comprehensive evaluation, and no formal sentiment accuracy score is reported.

## Technologies Used

| Area | Technologies |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy |
| NLP and embeddings | Sentence Transformers, spaCy |
| Topic clustering | Scikit-learn, K-Means |
| LLM integration | Google Gemini API |
| Dashboard | Gradio |
| Visualization | Matplotlib |
| Dataset loading | Hugging Face Datasets |
| Development environment | Google Colab |

## Running the Notebook

The project was developed in Google Colab.

1. Open `notebooks/Software_Review_Insights.ipynb` in GitHub.
2. Open the notebook in Google Colab, or upload it to Colab.
3. Run the notebook cells in order to install dependencies, collect and process the reviews, perform the analysis, and launch the dashboard.
4. Add your Gemini API key to Colab Secrets using the name `GEMINI_API_KEY`.
5. Allow the notebook to access the secret when prompted.

The notebook retrieves the API key through Colab's `userdata` interface. **Do not hardcode API keys into the notebook or upload credentials to GitHub.** Anyone running the Gemini component must provide their own API key.

### Dependencies

The Python packages are listed in [`requirements.txt`](requirements.txt). In a compatible Python environment, they can be installed with:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

The notebook also uses Google Colab-specific functionality for secret management. Running it outside Colab requires adapting that part of the setup.

## Limitations

This project is an early prototype, and its findings should be interpreted with the following limitations in mind:

- **Rating-based sentiment:** Sentiment is inferred from star ratings rather than independently classified from review wording. Ratings do not always capture the full context or tone of a written review.
- **Exploratory topic clusters:** K-Means produces six clusters, but the cluster numbers do not have predefined meanings. Their contents require further examination before assigning reliable business interpretations.
- **Named entity recognition:** spaCy may extract irrelevant entities or miss product-specific terms, so the results are not guaranteed to represent every meaningful reference.
- **Dataset coverage:** The analysis uses a limited sample from one software-review category. It does not represent every software product, company, platform, or customer group. The dataset is not exclusively made up of mobile-app reviews.
- **Preliminary evaluation:** The manual inspection of 20 reviews is a small qualitative check, not a statistically representative test or a formal accuracy measurement.
- **LLM-generated findings:** Gemini can produce incomplete or inaccurate interpretations. Its output is based on the statistics and selected excerpts provided to it, rather than a complete understanding of every product or business.
- **API limitations:** Gemini usage depends on API availability, credentials, usage limits, and applicable service terms.

The dashboard organizes feedback and highlights patterns that may deserve attention. It does not independently verify business context or prescribe specific operational actions. Developers and business owners would need to examine the underlying reviews and use their own judgment when deciding what to do.

## Future Possibilities

There is room to take this idea further. Some areas worth exploring include improving sentiment classification, evaluating topic clusters more systematically, testing larger and more diverse datasets, and refining the dashboard's usability.

Another direction would be to explore additional review sources and domains, provided their data access and usage terms are respected. These are potential extensions, not features currently implemented in this project.

## Repository Structure

```text
software-review-insights/
├── assets/
│   ├── Demo 1.png
│   ├── Demo 2.png
│   ├── Demo 3.png
│   ├── Demo 4.png
│   └── Demo 5.png
├── notebooks/
│   └── Software_Review_Insights.ipynb
├── .gitignore
├── AI_Use_Log.pdf
├── README.md
└── requirements.txt
```

## Acknowledgments

- [Amazon Reviews 2023](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023)
- [Sentence Transformers](https://www.sbert.net/)
- [spaCy](https://spacy.io/)
- [Hugging Face Datasets](https://huggingface.co/docs/datasets/)
- [Gradio](https://www.gradio.app/)
- [Google Gemini API](https://ai.google.dev/gemini-api/docs)

---

Developed as a Fall 2026 HPE DSI 313 capstone project.
