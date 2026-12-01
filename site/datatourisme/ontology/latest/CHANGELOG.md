<MenuSchema />

# Changelog 3.2.2 → 3.2.3 — 27/11/2026
> Référence : version publiée 3.2.2 (export Git du 07/07/2026)
> +518 triplets, -73 supprimés, ~22 modifiés

---
## INSEE (insee.ttl)
_Aucune modification (COG v3.2 — 2026-04-03)_
---
## Ontologie core (datatourisme.ttl) (datatourisme_core.ttl)
## Nouvelles ressources
- dt:emergencyConditions (owl:DatatypeProperty) — "Conditions d'urgence"
- dt:Guinguette (owl:Class) — "Guinguette"
- dt:EphemeralGuinguette (owl:Class) — "Guinguette éphémère"
- dt:hasExternalLastUpdate (owl:DatatypeProperty, owl:FunctionalProperty) — "a pour date de mise à jour externe (aaaa-mm-jj)"

## Autres modifications
- …core : owl:versionIRI modifié, owl:versionInfo modifié
- dt:ChildrensGite : rdfs:label modifié
- dt:CrossCountrySkiResort : rdfs:label modifié
- dt:Period : rdfs:comment modifié
- dt:providesCuisineOfType : rdfs:label modifié
- dt:Valley : rdfs:label modifié
- dt:EmergencyConditions : rdf:type supprimé, rdfs:domain supprimé, rdfs:range supprimé, owl:equivalentProperty supprimé, dt:hasPriority supprimé
---
## Thésaurus (thesaurus.ttl)
## Nouvelles ressources
- kb:DatatourismePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "DATAtourisme datatourisme"
- kb:AdemePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Data ADEME – Agence de la transition écologique"
- kb:AnettPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "ANETT – Association nationale des élus des territoires touristiques"
- kb:ApidaePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Apidae"
- kb:AtoutFrancePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Atout France – Agence de développement touristique de la France"
- kb:CultureDataPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "culture.data.gouv.fr – Ministère de la Culture"
- kb:DataEsPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Data ES – Ministère des Sports, de la Jeunesse et de la Vie associative"
- kb:IgnPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "IGN – Géoplateforme"
- kb:IngeniePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Ingénie"
- kb:InseePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Insee – Institut national de la statistique et des études économiques"
- kb:LeiPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "LEI"
- kb:OpenAgendaPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Plateforme OpenAgenda"
- kb:ParisDataPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Paris Data – Ville de Paris"
- kb:PassCulturePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "pass Culture"
- kb:ScarePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Data Cinés Indés – SCARE"
- kb:TourinsoftPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Tourinsoft"
- kb:UndefinedPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Plateforme non définie, en cours de déploiement"
- kb:AncvPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "ANCV – Agence nationale pour les chèques-vacances"
- kb:GitesDeFrancePlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Gîtes de France"
- kb:BaseDesLieuxPlatform (owl:NamedIndividual, dt:ExternalPlatform) — "Base des lieux culturels – Ministère de la Culture"

## Renommages
- Renommage : "Télécommunications" → "Téléski nautique" (kb:CableSkiing)
- Renommage : "Click and Collect " → "Click and Collect" (kb:ClickAndCollect)
- Renommage : "Océan indien, territoire britannique de l'" → "Territoire britannique de l'océan Indien" (kb:IndianOceanBritishTerritoryOf)
- Renommage : "Location de salle " → "Location de salle" (kb:RoomRental)

## Autres modifications
- …core : owl:versionIRI modifié, owl:versionInfo modifié, owl:imports modifié
- kb:CastleAndPrestigeMansionRental : rdfs:label modifié
- kb:DirectSkiAccess : rdfs:label modifié
- kb:IndianCuisine : rdfs:label modifié
- kb:Skwal : rdfs:label modifié
---
## Reviews (reviews.ttl)
## Nouvelles ressources
- kb:LabelRating_SitePatrimonialRemarquable (owl:NamedIndividual, dt:LabelRating) — "Site patrimonial remarquable"
- kb:LabelRating_LabelDuPatrimoineEuropeen (owl:NamedIndividual, dt:LabelRating) — "Label du patrimoine européen"
- kb:LabelReviewSystem_LabelDuPatrimoineEuropeen (owl:NamedIndividual, dt:LabelReviewSystem) — "Label du patrimoine européen"

## Commentaires ajoutés
- kb:LabelRating_ArchitectureContemporaineRemarquable : Label attribué par le ministère de la Culture (loi LCAP de 2016) aux immeubles e…

## Autres modifications
- kb:LabelRating_ArchitectureContemporaineRemarquable : rdfs:label modifié
- kb:LabelRating_GrandeRandonneeLongDistanceFootpath : rdfs:label modifié
- kb:LabelRating_QualiteTourisme : dt:isCompliantWith modifié
- kb:LabelRating_Valeur : dt:isCompliantWith modifié
- kb:LabelReviewSystem_CultureMinistry : dt:allowsRating ajouté
- kb:LabelRating_AccueilPaysan : dt:isCompliantWith supprimé
- kb:ScaleReviewSystem_ClassementOfficielDesLocaltouristoffice : dt:allowsRating supprimé

## Notes manuelles
- Harmonisation des préfixes dans tous les fichiers TTL : dt: pour l'ontologie (https://www.datatourisme.fr/ontology/core#) et kb: pour les ressources (https://www.datatourisme.fr/resource/core#), à la place de core:, data: et :. Les IRI sont inchangées. Seuls les outils qui analysent le texte brut des .ttl sont concernés.
- owl:imports de reviews.ttl et du thésaurus : https://www.datatourisme.fr/ontology/core (sans version).
