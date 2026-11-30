# TP4 · Architecture Transformer

Younes Radouani · EMSI Casablanca · 5IA G2

| Notebook | Expériences |
|---|---|
| **01_transformers.ipynb** | Notebook remis dans Classroom. Comparaison RNN, LSTM et Transformer sur dix valeurs de sinus, continuation par GPT-2, mot masqué par BERT. Les sorties originales sont incluses. |
| **02_exercices.ipynb** | Prévision de la puissance horaire du jeu UCI, mini-GPT par caractères et mini-BERT par mots, tous entraînés dans le notebook. |

Lancer `uv sync --python 3.11` puis `uv run jupyter lab` à la racine du dépôt. Exécuter chaque notebook du début à la fin avec son propre noyau. Le premier télécharge les poids des modèles préentraînés à sa première exécution. Le second lit le corpus français inclus et télécharge l’archive UCI si le fichier du cours est absent. Pour utiliser l’archive de Classroom, extraire `household_power_consumption.txt` dans `data/`.

Le test électrique conserve les dates dans leur ordre réel et utilise les statistiques du train. La comparaison comporte la dernière valeur connue et la valeur de la veille. Les tests des modèles de langage vérifient le masque causal de GPT et l’invariance des prédictions de BERT aux positions de padding.

Données électriques de Georges Hébrail et Alice Bérard. [UCI Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption).
