# Emre Can Aycil

I study Information Systems at Binghamton University and Information Systems Engineering at Istanbul Technical University through their dual-diploma program. I build backend services and tools that turn text and data into structured results.

## B-Scheduler

**ACM team project · Node.js, Express, Gemini, Expo**

I connected Gemini to the Express backend and tested the integration through the Expo app. I built a task extractor that returns a title, type, date and time for each task. It resolves relative dates using the supplied time zone and leaves missing times empty.

For example, “Submit the report tomorrow” produces a dated task with `time: null`. I added checks for empty titles and malformed dates and times.

## AgentGuard

**Team AIM · HackBU 2026 · Python, Streamlit, Gemini**

I worked with Anil Ozcelik and Irmak Kidik on a research assistant that cites public sources. My work focused on prompt-injection checks, JSON validation and testing the integrated prototype. I also contributed a merged documentation update.

[Project and team credits](https://github.com/emrecan-aycil/aim-hackbu-2026) · [My documentation pull request](https://github.com/Ozcelik-Anil/aim-hackbu-2026/pull/8)

## E-commerce customer segmentation

**Independent project · Python, pandas, scikit-learn**

I turned 397,884 purchase lines into profiles for 4,338 customers. I compared K-means models using silhouette and Davies–Bouldin scores and found that two groups representing 5% of customers generated 47.7% of positive-purchase revenue.

[Explore the analysis and results](https://github.com/emrecan-aycil/ecommerce-customer-segmentation)

## RepoMap

**StackHacks team project · Django REST Framework, React, GitHub API**

I built the Django endpoint and React interface for inspecting a GitHub repository. The endpoint validates the URL, retrieves repository metadata and ranks the ten largest files by size. I added error handling for timeouts and incomplete file trees so users can tell when a ranking would be unreliable.
