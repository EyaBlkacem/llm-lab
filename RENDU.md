## Évaluation 1 — Partie 4

**1. Pourquoi rien n'est téléchargé si le modèle est déjà dans Ollama ?**
Le script cherche le nom et la version avec `ollama list`. S'il les trouve, il passe directement à la bascule. Cela évite de retélécharger 2 Go et rend le retour à une version déjà installée beaucoup plus rapide.

**2. Que se passe-t-il si MODEL_SHA256 ne correspond pas ?**
`sha256sum -c` échoue, le fichier est supprimé et le script s'arrête avec `exit 1`. Le pipeline échoue. Le `.env` n'est pas modifié, car la bascule vient après la vérification : l'ancien modèle reste configuré.

**3. Pourquoi nommer le modèle eps-assistant:v1 ?**
L'étiquette permet de garder plusieurs versions côte à côte, de savoir laquelle est en service et de revenir à une version précédente.


## Évaluation 3 — Partie 9

**1.** Le fichier du modèle pèse environ 2 Go, ce qui ne convient pas à Git. Le dépôt contient sa description (`deploy/modele.env`) : nom, version, emplacement S3, empreinte et prompt système. Le fichier est dans S3.

**2.** L'empreinte vérifie que le fichier téléchargé est exactement celui attendu. S'il est remplacé dans S3, la vérification échoue au prochain téléchargement et le déploiement est annulé. Mais si le modèle est déjà dans Ollama sous le même nom, rien n'est téléchargé ni vérifié.

**3.** L'URL d'envoi est temporaire et limitée à un seul fichier. Des identifiants AWS donneraient un accès bien plus large et pourraient fuiter avec le notebook.

**4.** Le versionnage du bucket conserve l'ancien fichier si l'on écrase ou supprime par erreur un objet au même chemin.

**5.** v1 était déjà dans Ollama : il a suffi de changer la configuration et de redémarrer l'application. Avec 20 versions de 2 Go, le disque de 30 Go serait saturé. Il faudrait garder seulement les dernières sur l'instance (`ollama rm`) et laisser les autres dans S3.

## Bonus A — Partie 10

**Quel modèle était en service après le dernier commit, et pourquoi ?**
Le modèle décrit dans `deploy/modele.env` (mon-assistant:v2). Le pipeline relit ce fichier à chaque déploiement et remet ce modèle en service, ce qui annule la bascule directe faite depuis l'instance.

**Pourquoi préfère-t-on la bascule par commit en production ?**
Le commit laisse une trace (qui, quand, quelle version) et passe par les tests du pipeline. L'état voulu est écrit dans le dépôt, donc il peut être relu et rejoué. La bascule directe n'est pas tracée, et le prochain déploiement peut l'écraser sans prévenir.
