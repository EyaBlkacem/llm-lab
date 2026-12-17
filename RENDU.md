## Évaluation 1 — Partie 4

**1. Pourquoi rien n'est téléchargé si le modèle est déjà dans Ollama ?**
Le script cherche le nom et la version avec `ollama list`. S'il les trouve, il passe directement à la bascule. Cela évite de retélécharger 2 Go et rend le retour à une version déjà installée beaucoup plus rapide.

**2. Que se passe-t-il si MODEL_SHA256 ne correspond pas ?**
`sha256sum -c` échoue, le fichier est supprimé et le script s'arrête avec `exit 1`. Le pipeline échoue. Le `.env` n'est pas modifié, car la bascule vient après la vérification : l'ancien modèle reste configuré.

**3. Pourquoi nommer le modèle eps-assistant:v1 ?**
L'étiquette permet de garder plusieurs versions côte à côte, de savoir laquelle est en service et de revenir à une version précédente.
