Livrable TP3 - Conteneurisation Docker

Contenu :
- Dockerfile : version commentee de l'image portail
- .dockerignore : exclusions de build, notamment les secrets
- compose.yaml : pile portail + PostgreSQL + Redis
- cache.txt : mesures relevees sur les captures
- persistance.txt : synthese des tests sans et avec volume
- compose-ps.txt : etat des services et test d'attente
- history.txt : sortie complete de docker history fournie

Securite :
Le vrai fichier mdp_base.txt a ete volontairement exclu de l'archive car il contient un mot de passe. Avant de lancer Compose, copier mdp_base.txt.example vers mdp_base.txt et remplacer le contenu par un secret local. Ne jamais deposer le vrai secret dans le livrable ou dans Git.

Preuves :
Le dossier captures/ contient les images extraites du document Word fourni. Les captures sont conservees comme preuves originales ; leur nom indique leur ordre d'apparition dans le document.

Remarque :
Les resultats historiques sont retranscrits depuis les captures et les confirmations de l'etudiant. Le SELECT actuel sur public.rendez_vous renvoie 0 ligne ; il ne doit pas etre confondu avec le test historique de persistance.
