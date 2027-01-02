# Rendu — Eya Belkacem

## Étapes 2 à 5

Étape 2 : pile CloudFormation

![Étape 2 : pile CloudFormation](captures/e2-stack.png)

Étape 2 : interface

![Étape 2 : interface](captures/e2-interface.png)

Étape 3 : historique Actions

![Étape 3 : historique Actions](captures/e3-actions.png)

Étape 4 : en-tête eps-assistant

![Étape 4 : en-tête eps-assistant](captures/e4-entete.png)

Étape 4 : rappels

![Étape 4 : rappels](captures/e4-rappels.png)

Étape 5 : réponse avec sources

![Étape 5 : réponse avec sources](captures/e5-sources.png)

Étape 5 : rappels llama3.2:3b

![Étape 5 : rappels llama3.2:3b](captures/e5-rappels-llama.png)

Étape 5 : rappels eps-assistant

![Étape 5 : rappels eps-assistant](captures/e5-rappels-eps.png)

Étape 5 : session TEF

![Étape 5 : session TEF](captures/e5-tef.png)

## Évaluation 1

Partie 1 : versionnage du bucket

![Partie 1 : versionnage du bucket](captures/p1-versioning.png)

Partie 2 : modèle v1 dans S3

![Partie 2 : modèle v1 dans S3](captures/p2-s3ls.png)

### Partie 4 — réponses

**1. Pourquoi rien n'est téléchargé si le modèle est déjà dans Ollama ?**
Le script cherche le nom et la version avec `ollama list`. S'il les trouve, il passe directement à la bascule. Cela évite de retélécharger 2 Go et rend le retour à une version déjà installée beaucoup plus rapide.

**2. Que se passe-t-il si MODEL_SHA256 ne correspond pas ?**
`sha256sum -c` échoue, le fichier est supprimé et le script s'arrête avec `exit 1`. Le pipeline échoue. Le `.env` n'est pas modifié, car la bascule vient après la vérification : l'ancien modèle reste configuré.

**3. Pourquoi nommer le modèle eps-assistant:v1 ?**
L'étiquette permet de garder plusieurs versions côte à côte, de savoir laquelle est en service et de revenir à une version précédente.

Partie 5 : déploiement de v1 par le pipeline

![Partie 5 : déploiement de v1 par le pipeline](captures/p5-deploiement-v1.png)

Partie 5 : en-tête v1

![Partie 5 : en-tête v1](captures/p3-entete-v1.png)

## Évaluation 2

Voie A : ma v2 est assistant-sousse, entraîné dans Colab (un premier essai avait utilisé le modèle fourni, voie B).

Partie 6 : les modèles dans S3 (premier essai)

![Partie 6 : les modèles dans S3 (premier essai)](captures/p6-s3ls.png)

Partie 6 : S3 avec assistant-sousse

![Partie 6 : S3 avec assistant-sousse](captures/p6-s3ls-sousse.png)

Partie 7 : premier déploiement de ma v2

![Partie 7 : premier déploiement de ma v2](captures/p7-deploiement-v2.png)

Partie 7 : retour à v1 sans téléchargement

![Partie 7 : retour à v1 sans téléchargement](captures/p7-retour-v1.png)

Partie 7 : interface avec ma v2

![Partie 7 : interface avec ma v2](captures/p7-interface-sousse.png)

## Évaluation 3

Partie 8 : interface avant

![Partie 8 : interface avant](captures/p8-avant.png)

Partie 8 : interface après

![Partie 8 : interface après](captures/p8-apres.png)

Partie 8 : test en échec

![Partie 8 : test en échec](captures/p8-test-echec.png)

### Partie 9 — réponses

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

Bonus A : réponse signée v1

![Bonus A : réponse signée v1](captures/a-reponse-v1.png)

Bonus A : réponse signée v2

![Bonus A : réponse signée v2](captures/a-reponse-v2.png)

Bonus A : après le commit

![Bonus A : après le commit](captures/a-apres-commit.png)

## Bonus B

MODEL_SHA256 : 98cc55ff06c1cfd99cb61e0adc3cb37128964e000851b16e5c3182fde7ff4abc

Dépôt dans S3

![Dépôt dans S3](captures/bonusB-s3-dates.png)

Pipeline : vérification OK

![Pipeline : vérification OK](captures/p7-deploiement-v2.png)

Interface sur mon sujet

![Interface sur mon sujet](captures/p7-interface-sousse.png)
