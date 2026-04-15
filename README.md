Project Overview: Clash Royale Draft ML Optimizer
1. The Vision (Project Goal)
To build a Machine Learning-powered assistant that analyzes Clash Royale Draft matches and recommends the optimal card choice to maximize win probability. The model leverages historical match data from top-tier global players and dynamically calculates recommendations based on the current state of the draft, including the user's selected cards and the opponent's known deck.

2. Data Ingestion Pipeline
The foundation of the model relies on fresh, high-quality, and unbiased game data.

Data Source: The official Supercell Developer API (developer.clashroyale.com).

Ingestion Method: A custom-built recursive Python crawler.

Crawling Logic: The bot fetches the top global players from the API, accesses their recent 25 Battle Logs, filters specifically for draft game modes, and then recursively extracts their opponents' Player Tags to expand the dataset exponentially.

Target Volume: 50,000 to 100,000 parsed draft matches to ensure statistical significance and robust model training.

3. Cloud Infrastructure (Zero-Cost Architecture)
The project utilizes a modern cloud stack designed to operate entirely within free-tier limits:

Data Warehouse: Google BigQuery. Used to store millions of parsed match rows (easily fitting within the 10GB storage and 1TB querying free monthly tier).

Training Environment: Google Colab. Utilizing free cloud GPUs to train the model efficiently without local hardware constraints.

Production Deployment: The trained model (.pkl or .onnx format) will be wrapped in a lightweight Python API (FastAPI/Flask) and deployed via a Serverless platform (e.g., Google Cloud Run or Render) for low-latency inference.

4. Machine Learning Strategy
Rather than using resource-heavy Deep Learning, the system employs highly efficient, logic-based tabular algorithms.

Algorithm: XGBoost or Random Forest. These tree-based models are ideal for tabular data, train quickly, handle non-linear relationships well, and—most importantly—offer "Feature Importance," allowing the system to explain why a specific card was recommended.

Feature Engineering (The Core Logic): Instead of feeding the model raw Card IDs, the pipeline enriches the data with metadata categories. Cards are translated into attributes such as Elixir_Cost, Is_Win_Condition, Damage_Type (Splash/Single), and Target (Air/Ground). This allows the model to learn the rules and mechanics of the game rather than memorizing specific cards.

Sequential State Management: To handle the sequential nature of a draft, the dataset is structured to evaluate the "Current State." Each row evaluates two card options against My_Deck_So_Far and Opponent_Deck_So_Far, allowing the model to identify synergies and missing deck archetypes (e.g., recognizing a lack of air defense).

5. Ethical Guidelines & Fair Play
This project is strictly designed as an Educational Tool and Post-Match Analyzer. It operates entirely externally and does not inject code into the game client, automate gameplay, or provide unfair real-time overlays in competitive tournaments, ensuring full compliance with standard gaming Terms of Service.
