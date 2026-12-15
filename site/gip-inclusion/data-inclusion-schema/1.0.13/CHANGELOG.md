<MenuSchema />

# Journal des changements

## 1.0.13 - 2026-12-14

### Changements

* les avertissements deviennent des suggestions : chaque règle de qualité porte un identifiant (ex. `001`), un titre et un message indiquant quoi améliorer
* les critères du score de qualité font aussi l'objet de suggestions ; le score lui-même ne change pas
* les `description`s des structures et des services contenant un potentiel numéro de téléphone ou une potentielle adresse e-mail font l'objet d'une suggestion
* score de qualité : le critère `au_moins_une_thematique` est remplacé par `thematiques_bien_definies`, qui pénalise également les services dont les thématiques couvrent 5 catégories ou plus

### Internes

* le module `v1.score_qualite` est remplacé par `v1.qualite` ; le détail du score est indexé par identifiant de règle

## 1.0.12 - 2026-11-26

### Internes

* mise à jour des dépendances et des hooks pre-commit

## 1.0.11 - 2026-11-10

### Internes

* passage à python 3.13 et mise à jour des dépendances
* ruff exécuté en hook pre-commit local, versionné via `uv.lock`

## 1.0.10 - 2026-09-22

### Changements

* correction du libellé du type de service `aide-materielle` : « Aide matérielle »

## 1.0.9 - 2026-06-29

* les valeurs des [enums](https://docs.python.org/3/library/enum.html) sont désormais accessibles via `MonEnum.NOM`

## 1.0.8 - 2026-04-27

* ajout de la valeur `mdph` aux réseaux porteurs

## 1.0.7 - 2026-04-21

### Suppressions

* abandon v0

## 1.0.6 - 2026-03-04

### Internes

* refonte de la gestion des avertissements

## 1.0.5 - 2026-01-08

### Changements

* enrichissement de la page d'accueil

## 1.0.4 - 2025-12-16

### Changements

* corrige le calcul du score de qualité pour les descriptions de longueur égale à 10k

## 1.0.3 - 2025-11-19

### Ajouts

* ajout des réseaux porteurs `ai` et `esat`

## 1.0.2 - 2025-11-03

### Ajouts

* ajout de nouvelles valeurs de `reseaux_porteurs`

### Changements

* assouplissements des règles de validation des `nom`s et `description`s :
    * les `nom`s terminant par un point font l'objet d'un avertissement
    * les `description`s de moins de 10000 caractères sont valides, mais le score
    de qualité est impacté si elles sont trop courtes ou trop longues.

## 1.0.1 - 2025-10-14

### Ajouts

* ajout des champs `volume_horaire_hebdomadaire` et `nombre_semaines`
* ajout du champ `mobilisable_par` et du référentiel associé
* ajout des champs `typologie` & `reseaux_porteurs`

### Changements

* validation des champs `nom` et `date_maj`
* refonte du référentiel des `thematiques`
* améliorations de la documentation de chaque champ existant en v0 et v1
* fusion des champs service `pre_requis` et `justificatifs` dans un nouveau champ `conditions_acces`
* fusion des champs structure `typologie` et `labels_nationaux` dans un nouveau champ `reseaux_porteurs`
* refonte du référentiel des `frais`
* remplacement des champs `modes_orientation_***_autres` en faveur d'un champ unique `mobilisation_precisions`
* remplacement des champs `modes_orientation_***` en faveur d'un champ unique `modes_mobilisation`
* remplacement des champs `presentation_***` en faveur d'un champ unique `description` et mise à jour du critère de qualité `description_bien_definie`
* remplacement des champs `prise_rdv`, `formulaire_en_ligne` et `page_web` en faveur d'un champ unique `lien_mobilisation`
* remplacement des champs `zone_diffusion_***` en faveur d'un champ unique `zone_eligibilite`
* remplacement des champs `zone_diffusion_***` par le champ `zone_eligibilite`
* remplacement du champ `types` en faveur du champ `type`
* remplacement du critère score de qualité `au_moins_un_mode_orientation` par `modes_mobilisation_bien_definis`
* renommage du champ `accessibilite` par le champ `accessibilite_lieu`
* renommage du champ service `frais_autres` en `frais_precisions`
* renommage du champ service `recurrence` en `horaires_accueil`
* renommage du champ structure `horaires_ouverture` en `horaires_accueil`
* transformation du champ "id" pour en faire la clé primaire unique de chaque service & structure
* renommage `profils` en `publics` et refonte du référentiel associé
* validation du bon usage de la valeur `tous-publics`
* validation des dates de mise à jour `date_maj`
* validation des `nom`s de structures et de services

### Suppressions

**Schéma structure**

* suppression du champ `antenne`
* suppression du champ `rna`
* suppression du champ `thematiques`
* suppression du champ `labels_autres`

**Schéma service**

* suppression du champ `contact_public`
* suppression du champ `cumulable`
* suppression du champ `date_creation`
* suppression du champ `date_suspension`
