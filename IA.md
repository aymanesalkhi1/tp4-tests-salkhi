1. La clé Tavily n'était pas vue par le programme

Question posée : TestAvecWeb s'arrête avec
« java.lang.IllegalArgumentException: apiKey cannot be null or blank »
dans TavilyWebSearchEngine, ligne appelée par TestAvecWeb.main.
La clé avait pourtant été créée sur le site Tavily.

Réponse reçue : ne pas écrire la clé dans le fichier Java.
Le code lit System.getenv("TAVILY_KEY"). Cette variable n'était pas
dans la configuration d'exécution de TestAvecWeb, donc Java recevait
une chaîne vide. Il fallait l'ajouter dans Run, Edit Configurations,
TestAvecWeb, Environment variables.

Ce que j'ai appris : une clé d'API se place dans la configuration
d'exécution, pas dans le code. Si getenv renvoie vide, le programme
s'arrête avant d'appeler le service.