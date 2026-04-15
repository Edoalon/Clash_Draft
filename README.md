Clash Royale Draft ML Optimizer 👑🤖
A Machine Learning pipeline and assistant for analyzing and optimizing Clash Royale Draft choices using historical game data and tree-based algorithms.

📌 Project Overview
The Clash Royale Draft ML Optimizer is a data-driven tool designed to recommend the optimal card choice during a Clash Royale draft match. Instead of relying on static win-rates, the model evaluates the sequential state of the draft—calculating synergies and counter-picks based on the user's current deck and the opponent's known cards.

This project is built with a 0$ Cloud Architecture, leveraging Serverless functions, Google BigQuery, and Google Colab.

✨ Key Features
Automated Data Ingestion: A recursive Python crawler that fetches high-tier draft matches using the official Supercell API.

Smart Feature Engineering: Converts raw Card IDs into mechanical metadata (e.g., Elixir Cost, Is_Win_Condition, Damage_Type) allowing the model to understand game logic rather than memorizing card names.

Stateful Predictions: Evaluates the current state of both players' decks before recommending a card.

Explainable AI: Utilizes XGBoost/Random Forest to provide "Feature Importance," explaining why a card is recommended (e.g., "Opponent lacks air defense").

🏗️ Architecture & Tech Stack
Data Source: Supercell Developer API

Data Ingestion: Python (requests, pandas), AWS Lambda / Google Cloud Functions

Data Warehouse: Google BigQuery (Free Tier)

Machine Learning: Google Colab, scikit-learn, xgboost

Production API (Inference): FastAPI / Flask deployed on Google Cloud Run

🔄 The ML Pipeline
Crawl: Fetch the top global players, extract their recent 25 Battle Logs, and filter for draft matches.

Expand: Recursively extract opponent tags from those matches to grow the dataset to 50k-100k rows.

Preprocess: Transform raw JSON data into tabular states (Choice A, Choice B, My_Deck, Opp_Deck, Target_Label).

Train: Train an XGBoost classification model to predict the Target_Label (Win/Loss).

Serve: Expose the .pkl model via a lightweight REST API for real-time inference.
