<MenuSchema />

## Changelog

Ce fichier répertorie les changements entre différentes versions d'un schéma.

### Version 0.0.24 - 10-12-2026
* **Breaking change**: accueil_ascenseur_etage in grands_etablissements and etablissements_scolaires schemas is no longer a boolean but a string with allowed values "oui", "non" and "pas_etage_ouvert_public" (empty if unknown or not applicable). Former values True / False must be replaced by "oui" / "non"
* Updated excel files of grands_etablissements and etablissements_scolaires schemas accordingly
* Updated version and paths of all schemas to 0.0.24

### Version 0.0.23 - 02-12-2026
* Updated accueil_personnels description in base, sante, grands_etablissements, etablissements_scolaires and hebergement schemas: "non-formés" label is now "Personnels non-formés (ou formation inconnue)" (allowed values unchanged)
* Updated lastModified of all schemas to their latest change date
* Updated version and paths of all schemas to 0.0.23

### Version 0.0.22 - 28-10-2026
* Added accueil_tribunes_presence field to etablissements_sportifs schema (parent question of accueil_tribunes and accueil_tribunes_places)

### Version 0.0.21 - 03-09-2026
* Added new schema etablissements_sportifs

### Version 0.0.20 - 15-04-2026
* Use of datapackage to support multiple schema files broken into :
  * schema_base
  * schema_floor
  * schema_hosting
  * schema_polling_station
  * schema_school
* Updated base schema to contain all the fields related to all the other macro activities (in floo,r hosting, polling_station, school)
* Updated csv sample for base schema
* Updated json files with correct versions

### Version 0.0.19 - 23-12-2025
* Add new fields for polling station accessibility.

### Version 0.0.18 - 25-09-2025
* Add new fields for elevators accessibility.

### Version 0.0.17 - 25-09-2025
* Add new fields for school, floor accessibility.
* Add new activities

### Version 0.0.16 - 08-14-2024
* Rename "Sanitaires" into "Toilettes"

### Version 0.0.15 - 03-21-2024
* Rewrite descriptions and examples for array to be compliant with the schema specifications
* Update activities
* Add Handiplage as possible value for labels.

### Version 0.0.14 - 06-19-2023
* Change project metadata

### Version 0.0.13 - 05-09-2023
* Add new fields for hostels, room accessibility.
* Add new activities

### Version 0.0.12 - 04-01-2023
* Add new activities

### Version 0.0.11 - 13-12-2022
* Add audiodescription fields
* Add new activities

### Version 0.0.10 - 26-09-2022
* Reshape schema.json to accept valid examples..

### Version 0.0.9 - 11-04-2022
* Add constraints value for field 'activite'.

### Version 0.0.8 - 31-03-2022
* Add activities.

### Version 0.0.7 - 31-03-2022
* Change xls file and update link for json schema.

### Version 0.0.6 - 29-03-2022
* Change sanitaires_adaptes field type (Integer to boolean)
* Rename cheminement_ext_terrain_accidente to cheminement_ext_terrain_stable

### Version 0.0.5 - 01-02-2022
* Change readme
* Fix schema.json file with activite

### Version 0.0.4 - 19-01-2022
Fix type of accueil_cheminement_rampe field.

### Version 0.0.3 - 19-10-2021
Update schema.json (#15)
      * Update schema.json

* Update exemple-valide.csv

* Update version of schema.

### Version 0.0.2 - 19-10-2021
Update schema.json (#15)
      * Update schema.json

* Update exemple-valide.csv

* Update version of schema.

### Version 0.0.1 - 11-05-2021
Publication initiale.
