## Acteurs
- 𖨆 Visiteur
- 𖨆 Élève (pratiquant inscrit: Lian Wu)
- 𖨆 Admin

## Cas d'utilisations v1 - Visiteur

Objectifs : 
- Améliorer l'expérience des visiteurs du site : temps de visite, clics, mails, taux de conversion, nouveaux entrants
	- Responsive
	- Cohérence Design
	- Navigation
	- Clarté de l'information : cours, kung fu, inscription
	- Accès aux images et vidéos
	- Contenu des cours
- Améliorer le référencement et les performances : le score Lighthouse

```mermaid
graph LR

%% Acteurs
A1["𖨆 Visiteur"]

%% Systèmes
subgraph "Site Web"
  U1("Consulter Informations Générales")
  U2("Consulter Cours")
  U3("Consulter Tarifs et Promotions")
  U4("Consulter Planning Cours")
  U5("S'informer sur l'Équipement Nécessaire")
  U6("Consulter Professeurs et Instructeurs")
  U7("Consulter Témoignages d'élèves")
  U8("Consulter Histoire de l'école")
  U9("Consulter Photos et Vidéos") 
  U10("Consulter Actualités")
  U11("Rechercher Emplacement de l'École")
  U12("Contacter l'École")
  U13("Partager sur Réseaux Sociaux")
end

A1 --> U1 & U2 & U3 & U4 & U5 & U6 & U7 & U8 & U9 & U10 & U11 & U12 & U13
```

## Cas d'utilisations - v2 - CMS

Objectifs :
- Améliorer l'autonomie de l'administrateur sur le contenu des actualités
- Et sur le contenu du site
- Augmenter la présence en ligne de l'école

```mermaid
graph LR

%% Acteurs
A3["𖨆 Admin"]

%% Systèmes
subgraph "Web App"
	subgraph "Espace Admin"
	  U1("Gérer Actualites")
	  U2("Gerer Medias")
	  U3("Gerer Contenu Pages")
	  U4("Lier Actualites et Facebook")
	end
end

A3 --> U1 & U2 & U3 & U4
```

## Cas d'utilisations - v3 - Inscription

Objectifs : 
- Améliorer la gestion des inscriptions pour l'administrateur (gain de temps)
- Faciliter le paiement pour les élèves (augmenter les actes d'achats)
- Faciliter la communication avec les élèves : annonces, notifications

```mermaid
graph LR

%% Acteurs
A2["𖨆 Élève"]
A3["𖨆 Admin"]

%% Systèmes

subgraph "Web App"
	subgraph "Espace Élève"
	  U1("S'Inscrire aux Cours Réguliers")
	  U2("S'Inscrire aux Cours à la Carte")
	  U3("Gérer Compte Personnel")
	  U4("Payer en ligne")
	end

	subgraph "Espace Admin"
	  U5("Gérer Élèves Inscrits")
	  U6("Gérer Paiements")
	  U7("Consulter Statistiques Ecoles")
	  U8("Gérer Inscriptions Cours")
	  U9("Envoyer Emails")
	  U10("Envoyer Notifications")
	  U11("Envois Licences")
	end
end

A2 --> U1 & U2 & U3 & U4
A3 --> U5 & U6 & U7 & U8 & U9 & U10 & U11
```



## Cas d'utilisations - v4 - Boutique

Objectifs :
- Augmenter les revenus de l'association
- Diversifier les produits et montrer une vision élargie de la culture des arts martiaux chinois
- Fidéliser les élèves avec des produits exclusifs et des promotions (Augmenter le temps de présence des élèves)
- Permettre à des clients en ligne d'acheter des produits autre que les cours
- Faciliter le soutien des élèves à travers les dons


```mermaid
graph LR

%% Acteurs
A2["𖨆 Élève"]
A3["𖨆 Admin"]
A4["𖨆 Client"]

%% Systèmes
subgraph "Web App"
	subgraph "Boutique"
	  U1("Consulter Produits")
	  U2("Filtrer et Rechercher Produits")
	  U3("Inscription")
	  U4("Gérer Compte Personnel")
	  U5("Ajouter Articles")
	  U6("Payer Panier")
	end

	subgraph "Espace Admin"
	  U7("Consulter Statistiques Boutique")
	  U8("Gerer Produits")
	  U9("Gerer Achats")
	  U10("Notifier Clients")
	end
end

A4 --> U1 & U2 & U3 & U4 & U5 & U6
A3 --> U7 & U8 & U9 & U10
A2 --> A4
```


## Cas d'utilisations - v5 - Apprentissage

Objectifs :
- Fidéliser les élèves avec des contenus exclusifs (Augmenter le temps de présence des élèves)
- Améliorer l'expérience d'apprentissage : suivi, contenu
- Mettre en place un système pour recueillir et afficher les témoignages.

```mermaid
graph LR

%% Acteurs
A2["𖨆 Élève"]
A3["𖨆 Admin"]

%% Systèmes
subgraph "Web App"
	subgraph "Espace Élève"
	  U1("Gérer Compte Personnel")
	  U2("Consulter Niveaux Etudes")
	  U3("Gérer sa Progression")
	  U4("Consulter Ressources Pédagogiques Exclusives")
          U5("Gérer Temoignages")
	end

	subgraph "Espace Admin"
	  U6("Consulter Statistiques Apprentissage")
	  U7("Gérer Ressources Pédagogiques")
	  U8("Gérer Progression Enseignement")
          U9("Délivrer Diplômes")
	end
end

A2 --> U1 & U2 & U3 & U4 & U5
A3 --> U6 & U7 & U8 & U9

```



## Cas d'utilisations v6 - SaaS
