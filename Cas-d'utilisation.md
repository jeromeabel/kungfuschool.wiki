## Acteurs
- 𖨆 Visiteur
- 𖨆 Élève (pratiquant)
- 𖨆 Admin

## Cas d'utilisations

```mermaid
graph LR

%% Acteurs
A1["𖨆 Visiteur"]
A2["𖨆 Élève"]
A3["𖨆 Admin"]

%% Systèmes
subgraph "Site Web"
  U1("Consulter Informations Générales")
  U2("Consulter Cours")
  U3("Consulter Niveaux Etudes")
  U4("Consulter Tarifs et Promotions")
  U5("Consulter Planning Cours")
  U6("S'informer sur l'Équipement Nécessaire")
  U7("Consulter Professeurs et Instructeurs")
  U8("Consulter Témoignages d'élèves")
  U9("Consulter Histoire de l'école")
  U10("Consulter Photos et Vidéos") 
  U11("Consulter Actualités")
  U12("Rechercher Emplacement de l'École")
  U13("Contacter l'École")
  U14("Partager sur Réseaux Sociaux")
end

subgraph "Web / Espace Élève"
  U15("Gérer Compte Personnel")
  U16("Consulter Ressources Pédagogiques Supplémentaires")
  U17("Gérer Progression Enseignement")
  U18("S'Inscrire aux Cours")
  U19("S'Inscrire à l'offre Web")
  U20("S'Inscrire aux Stages")
  U21("S'Inscrire Méditation")
  U22("Réserver Cours Particuliers")
  U23("Acheter Article")
  U24("Payer Panier")
end

subgraph "Web / Espace Admin"
  U25("Consulter Statistiques Ecoles")
  U26("Gerer Eleve")
  U27("Envoyer Emails")
  U28("Rediger Actualites")
  U29("Gerer Medias")
  U30("Gerer Contenu Pages")
end


A1 --> U1 & U2 & U3 & U4 & U5 & U6 & U7 & U8 & U9 & U10 & U11 & U12 & U13 & U14
A2 --> U15 & U16 & U17 & U18 & U19 & U20 & U21 & U22 & U23 & U24
A3 --> U25 & U26 & U27 & U28 & U29 & U30

A3 --> A2 --> A1
```