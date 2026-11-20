## 1. Contexte

**FreeBSD** est un système d'exploitation de type Unix, très présent sur les serveurs et les équipements réseau et de sécurité.

Les grandes distributions Linux proposent des outils de **mirroring**, qui permettent de copier localement leurs dépôts de paquets. Rien d'équivalent n'existe simplement pour FreeBSD et ses dérivés : leurs dépôts sont difficiles à cloner.

Le projet FreeBSD a annoncé il y a quelques années vouloir arrêter de proposer le mirroring, jugé trop coûteux pour l'hébergeur. Depuis, aucune solution sérieuse n'a vu le jour pour les **environnements isolés** (*air-gap*), c'est-à-dire les infrastructures volontairement coupées d'Internet pour des raisons de sécurité.

## 2. Problématique

Aujourd'hui, mettre à jour un système FreeBSD suppose un **accès Internet** vers les dépôts publics. Sur un réseau isolé, les mises à jour deviennent donc :

- **lentes et manuelles**, ce qui expose à des erreurs ;
- **tardives**, ce qui laisse les failles connues ouvertes plus longtemps sur des infrastructures souvent sensibles.

Le défi technique tient en deux exigences :

| Exigence | Ce que cela implique |
|---|---|
| **Récupérer uniquement l'utile** | Ne pas cloner l'intégralité des dépôts, seulement les paquets nécessaires au parc |
| **Ménager l'hébergeur** | Ne pas générer plus de charge qu'une mise à jour classique |

## 3. Objectif du projet

Concevoir un outil qui automatise trois étapes :

```mermaid
flowchart LR
    A["1. Identifier<br/>les paquets nécessaires"] --> B["2. Télécharger<br/>les paquets"]
    B --> C["3. Construire<br/>un dépôt hors ligne"]
    C --> D["Mise à jour<br/>du parc isolé"]
```

1. **Identifier** les paquets dont le parc FreeBSD a besoin.
2. **Télécharger** ces paquets en limitant la charge pour l'hébergeur.
3. **Construire un dépôt hors ligne** à partir duquel les machines du parc isolé se mettent à jour.

## 4. Livrables attendus

- Une **suite d'outils** couvrant les trois étapes ci-dessus.
- Un **prototype conteneurisé**, idéalement sous Docker ou Podman.

## 5. Enjeux

- 🔒 **Sécurité** : des mises à jour plus simples et plus rapides relèvent le niveau de sécurité des environnements isolés.
- 🌱 **Sobriété** : ne télécharger que le nécessaire réduit la bande passante, le stockage et la charge imposée à l'hébergeur.

## 6. Parties prenantes 🔶

| Acteur | Rôle |
|---|---|
| Référent projet (Efrei) | Commanditaire, valide le besoin et les livrables |
| Équipe projet (5 élèves ING3, majeure Réseaux & Sécurité) | Conception et réalisation |
| Administrateurs de parcs FreeBSD isolés | Utilisateurs finaux |
| Hébergeurs des dépôts FreeBSD | Partie impactée, dont la charge doit rester maîtrisée |

## 7. Contraintes

- **Charge réseau** : la sollicitation de l'hébergeur ne doit pas dépasser celle d'une mise à jour normale.
- **Architecture en deux zones** 🔶 : l'identification et le téléchargement se font côté connecté, le dépôt et les mises à jour côté isolé. Les paquets passent de l'un à l'autre par un support physique ou une passerelle contrôlée.
- **Compétences mobilisées** : scripting, bases de Docker/Podman, capacité d'analyse.