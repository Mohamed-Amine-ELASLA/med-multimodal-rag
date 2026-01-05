# La Couche Données (Data Layer) :
- Images : Radiographies thoraciques (Dataset : ChestX-ray14 sur Kaggle ou MIMIC-CXR si tu obtiens l'accès).
- Connaissance : Base de connaissances textuelle (Articles Open Source de PubMed Central sur les pathologies pulmonaires).
- Stockage Vectoriel : Weaviate ou Pinecone (avec métadonnées : année, auteur, type d'étude).
# La Couche Modèles (Model Layer - The Brain) :
- Vision Encoder (L'œil) : BioMedCLIP (Microsoft). Il est entraîné spécifiquement sur des images médicales, contrairement au CLIP standard d'OpenAI. C'est crucial pour l'expertise.
- LLM (Le cerveau) : LLaVA-Med (si possible) ou LLaVA v1.6 (quantized 4-bit) pour générer le diagnostic.
# La Couche MLOps (Control & Observability) :
- Tracking : Weights & Biases (W&B) pour suivre tes expériences.
- Orchestration & Tracing : LangChain couplé à LangSmith.
- Evaluation : Ragas pour noter automatiquement la qualité des réponses.
# La Couche Application (User Interface) :
Streamlit avancé (layout large, affichage side-by-side Image/Chat).
