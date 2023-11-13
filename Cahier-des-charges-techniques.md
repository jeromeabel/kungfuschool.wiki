
```mermaid
graph LR

%% Frontend
subgraph Frontend
  A1["Page d'accueil"]
  A2["Page des Cours"]
  A3["Page des Élèves"]
  A4["Page d'Administration"]
  A5["Page de Contact"]
  A6["Page d'Actualités"]
end

%% Backend
subgraph Backend
  B1["Serveur Web"]
  B2["Application Serveur"]
  B3["Base de Données"]
  B4["Système d'Authentification"]
  B5["Gestion des Contenus"]
end

%% Interactions
A1 -->|Affiche| B1
A2 -->|Affiche| B1
A3 -->|Affiche| B1
A4 -->|Affiche| B1
A5 -->|Affiche| B1
A6 -->|Affiche| B1

B1 -->|Requêtes| B2
B2 -->|Accès Modifications| B3
B2 -->|Utilise| B4
B2 -->|Gère| B5
B4 -->|Vérifie l identité| B3
```