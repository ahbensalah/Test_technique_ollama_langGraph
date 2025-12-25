# Test Technique - Agent SQL avec LangGraph et Ollama

Dans ce test, on va te demander de créer un agent intelligent qui peut répondre à des questions en français (ou en anglais) en interrogeant une base de données SQLite. L'idée, c'est d'utiliser un modèle de langage (LLM) via Ollama pour transformer des questions naturelles en requêtes SQL.

**Niveau : Junior**  
**Temps estimé : 2-3 heures** 

## Ce qu'on va évaluer

On veut voir comment tu te débrouilles avec :
- LangChain et LangGraph (pas besoin d'être un expert, juste comprendre les bases)
- La création d'outils (tools) pour interagir avec une base de données
- La construction d'un workflow avec StateGraph
- L'utilisation d'un LLM local avec Ollama
- La gestion d'erreurs et la validation de requêtes SQL

## Ce dont tu as besoin

Avant de commencer, assure-toi d'avoir :
- Python 3.8 ou plus récent installé
- Ollama installé et un modèle téléchargé (par exemple `gpt-oss`, `llama3`, `qwen3`, ou `mistral`)
- Des bases en SQL (savoir faire des SELECT, JOIN, etc.)
- Des bases en Python (fonctions, classes, imports, etc.)

Si tu n'as pas Ollama, va sur https://ollama.ai pour l'installer. C'est super simple !

## Comment démarrer

1. **Installe les dépendances** : Lance `pip install -r requirements.txt` dans ton terminal
2. **Démarre Ollama** : Ouvre un terminal et tape `ollama serve` (laisse-le tourner)
3. **Télécharge un modèle** : Dans un autre terminal, fais `ollama pull gpt-oss` (ou un autre modèle que tu préfères)
4. **Ouvre ce notebook** et suis les étapes dans l'ordre
5. **Complète les sections marquées `TODO`** - c'est là que tu vas coder !

## Quelques conseils pour t'aider

- **Utilise un environement virtuel**: Utilise un environement virtuel pour installer tes dépendances `python3 -m venv .ml`
- **Lis bien les commentaires** : On a mis plein d'indices dedans pour te guider
- **Teste au fur et à mesure** : Ne code pas tout d'un coup, teste chaque fonction avant de passer à la suivante
- **Utilise `print()`** : C'est ton meilleur ami pour déboguer et voir ce qui se passe
- **Pas de stress** : Si tu bloques, regarde la doc LangGraph : https://langchain-ai.github.io/langgraph/
- **Demande-toi "pourquoi ?"** : Comprendre pourquoi on fait quelque chose, c'est aussi important que de le faire

## Checklist avant de soumettre

Avant d'envoyer ta solution, vérifie que :

- [ ] Tous les imports sont corrects et fonctionnent
- [ ] La connexion à Ollama fonctionne (tu peux poser une question simple)
- [ ] La connexion à la base de données fonctionne (tu peux voir les tables)
- [ ] Les 4 outils sont implémentés et testés individuellement
- [ ] L'agent peut répondre à des questions simples (comme compter les employés)
- [ ] L'agent peut gérer des questions complexes avec jointures
- [ ] La validation SQL fonctionne (elle bloque bien les requêtes dangereuses comme DELETE)
- [ ] Le code est commenté et lisible (même si c'est juste pour toi)

## Comment soumettre

Envoie ton notebook complété avec :
- Le code complet dans toutes les cellules (pas de TODO restants)
- Les résultats d'exécution (les sorties des cellules)
- Un petit README expliquant tes choix d'implémentation (optionnel mais très apprécié !)

Si tu as des questions ou si tu bloques quelque part, n'hésite pas à demander de l'aide. L'important, c'est de comprendre ce que tu fais, pas de tout réussir du premier coup !

**Bonne chance !**
