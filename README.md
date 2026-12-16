# ✈️ VoyageIA : un assistant de voyage avec plusieurs agents IA

## 1. L'idée du projet
Préparer un voyage demande de chercher la météo, les lieux à visiter, le budget, la distance, la valise...
**VoyageIA** fait ce travail avec une équipe d'agents IA : on donne la destination, les dates et le budget, et l'application prépare un plan de voyage.

## 2. Ce que j'ai fait
- Créé **4 agents** : un superviseur et 3 spécialistes.
- Écrit **13 tools** (des fonctions Python que les agents peuvent utiliser).
- Réalisé le système de **deux façons** : avec **LangChain** et avec **LangGraph**.
- Construit une **interface web** avec Gradio.
- Dessiné les **schémas** des deux architectures.

## 3. Les notions de base
- **LLM** : le modèle de langage (ici un modèle gratuit hébergé par Groq).
- **Tool** : une fonction Python que le modèle peut appeler pour calculer ou chercher une information.
- **Agent** : un LLM qui choisit lui-même quel tool utiliser.
- **Superviseur** : un agent dont les tools sont les autres agents.

## 4. Les agents et leurs tools

### 🧠 Superviseur
Il reçoit la demande, la découpe, délègue aux spécialistes et rédige la réponse finale.

### 🌍 Agent Explorateur (la destination)
| Tool | Ce qu'il fait | Source |
|---|---|---|
| `meteo` | prévisions jusqu'à 16 jours | Open-Meteo |
| `infos_ville` | présentation de la ville | Wikipédia |
| `lieux_a_visiter` | lieux connus autour du centre | Wikipédia |
| `horaires_priere` | horaires de prière du jour | Aladhan |
| `actualites` | nouvelles récentes | DuckDuckGo |

### 💰 Agent Budget (l'argent)
| Tool | Ce qu'il fait |
|---|---|
| `taux_de_change` | convertit les monnaies au taux du jour |
| `budget_voyage` | hôtel + repas + transport + 10 % d'imprévus |
| `plan_epargne` | montant à épargner par mois |
| `partager_depenses` | qui doit combien dans un groupe |

### 🧳 Agent Logistique (le côté pratique)
| Tool | Ce qu'il fait |
|---|---|
| `distance` | distance entre deux villes et durée de vol estimée |
| `decalage_horaire` | différence d'heure entre deux villes |
| `jours_feries` | jours fériés du pays (pas tous les pays) |
| `liste_valise` | quoi emporter selon la météo |

## 5. Comment ça marche
Exemple : « Je veux visiter Istanbul 4 jours avec 1500 EUR, au départ d'Alger. »
1. Le **Superviseur** lit la demande.
2. Il interroge l'**Explorateur** (météo, lieux), le **Budget** (coût) et la **Logistique** (distance, valise).
3. Chaque spécialiste appelle ses tools et renvoie ses résultats.
4. Le Superviseur rassemble tout dans un plan clair.

## 6. LangChain et LangGraph

### Avec LangChain
`create_agent` crée un agent en une ligne. C'est court et simple.

![Schéma LangChain](images/graphe_langchain.png)

### Avec LangGraph
Je construis le graphe moi-même :
- **State** : la liste des messages ;
- **nœud agent** : le modèle réfléchit ;
- **nœud tools** : les fonctions s'exécutent ;
- **condition** : s'il faut un tool, on va vers `tools`, sinon on termine.

![Schéma LangGraph](images/graphe_langgraph.png)

Les deux versions utilisent les mêmes tools. `create_agent` s'appuie lui-même sur LangGraph : LangChain est plus rapide à écrire, LangGraph donne plus de contrôle.

## 7. L'interface
- Un **formulaire** pour générer un plan de voyage.
- Un **chat** avec l'agent de son choix.
- Un bouton pour choisir **LangChain ou LangGraph**.
- La liste des **tools utilisés** sous chaque réponse.

![Interface](images/interface.png)

## 8. Lancer le projet (Google Colab)
1. Ouvrir `voyage_agents.ipynb` dans [Google Colab](https://colab.research.google.com).
2. Créer une clé gratuite sur https://console.groq.com/keys.
3. Dans Colab : 🔑 *Secrets* → ajouter `GROQ_API_KEY` et activer l'accès.
4. *Exécution* → *Tout exécuter*, puis ouvrir le lien Gradio affiché.

## 9. Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `voyage_agents.ipynb` | tout le code |
| `requirements.txt` | les bibliothèques |
| `images/` | les schémas et la capture |

## 10. Limites et améliorations possibles
- Les prix d'hôtel et de repas sont des **estimations** du modèle, pas des prix réels.
- Les données en ligne dépendent de services externes.
- La durée de vol est approximative (vol direct).
- Idées pour la suite : vrais prix de vols et d'hôtels, mémoire des préférences, export du plan en PDF.
