# Data dictionary

Cleaned tables built from the ANSES e-Phy open data CSV export. Each field lists its English name, the original French e-Phy column (or *derived* when the pipeline computes it), its type, its unit and a definition.

- Files are UTF-8 CSV (comma-separated, `"` quoting, header row) and Parquet with the same columns.
- Dates are ISO 8601 (`YYYY-MM-DD`). Booleans are `true` / `false`. Empty means no value.
- *list* fields hold several values joined by `|` (with a space on each side), as e-Phy publishes them.
- Coded values (status, product type…) are translated to English codes; the French source value of each code is given below. Free text stays in French.

> Source: ANSES, e-Phy catalogue open data (https://www.data.gouv.fr/datasets/575e9fac88ee38072a640390), Licence Ouverte / Etalab 2.0. Cleaned and restructured; not an official ANSES product. Only the official authorisation decisions are legally binding.

## `products`

Every product in the e-Phy catalogue: plant protection products, fertilisers and growing media, adjuvants, mixed products and tank mixes.

One row per product (authorised or withdrawn). Key: `product_id`. Source file: `produits`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `product_id` | *derived* | string |  | yes | Stable ID: `fr:` followed by the authorisation number. Tank mixes that list two numbers join them with `+`, e.g. `fr:2190686+2161101`. |
| `authorisation_number` | `numero AMM` | string |  | yes | Authorisation number (numéro d'AMM) as published, whitespace trimmed. |
| `product_type` | `type produit` | string |  | yes | Kind of product. Values: `plant_protection_product` (*PPP*); `fertiliser_or_growing_medium` (*MFSC*); `adjuvant` (*ADJUVANT*); `mixed_product` (*PRODUIT-MIXTE*); `tank_mix` (*MELANGE*). |
| `trade_name` | `nom produit` | string |  | yes | Main trade name. |
| `secondary_trade_names` | `seconds noms commerciaux` | string (list) |  |  | Other trade names sold under the same authorisation. |
| `holder` | `titulaire` | string |  | yes | Authorisation holder (company). |
| `commercial_type` | `type commercial` | string |  | yes | Commercial status: reference product, resale (re-labelled copy of another holder's product), second brand of the same holder, or generic. Values: `reference_product` (*Produit de référence*); `resale_product` (*Produit de revente*); `second_brand` (*Deuxième gamme*); `generic` (*Générique*). |
| `user_range` | `gamme usage` | string |  |  | Intended users: professional, or amateur (home garden). Often empty, mainly for withdrawn products. Values: `professional` (*Professionnel*); `amateur_garden` (*Amateur / emploi autorisé dans les jardins*). |
| `authorised_mentions` | `mentions autorisees` | string (list) |  |  | Authorised label claims, in French, e.g. `Liste biocontrôle`, `Utilisable en agriculture biologique`, `Emploi autorisé dans les jardins`. |
| `usage_restrictions` | `restrictions usage` | string (list) |  |  | Short names of legal restrictions, in French, e.g. `Restriction néonicotinoïdes`. |
| `usage_restrictions_text` | `restrictions usage libelle` | string (list) |  |  | Full French text of the legal restrictions. |
| `functions` | `fonctions` | string (list) |  |  | Functions, in French, e.g. `Herbicide`, `Fongicide`, `Insecticide`. |
| `formulation` | `formulations` | string (list) |  |  | Formulation type, in French, e.g. `Concentré émulsionnable`. |
| `fertiliser_class` | `Dénomination de classe` | string |  |  | For fertilisers, growing media and mixed products: class name, in French, e.g. `Matière fertilisante`, `Préparation bactérienne`. From the file `mfsc_et_mixte_composition`. |
| `status` | `Etat d’autorisation` | string |  | yes | Authorisation status. Values: `authorised` (*AUTORISE*); `withdrawn` (*RETIRE*). |
| `authorised_on` | `Date de première autorisation` | date |  |  | Date of first authorisation. |
| `withdrawn_on` | `Date de retrait du produit` | date |  |  | Date the authorisation was withdrawn. Uses may stay legal after this date until their own end-of-use date; see `uses.end_of_use_date`. |
| `reference_authorisation_number` | `Numéro AMM du produit de référence` | string (list) |  |  | For resale, second-brand and generic products: authorisation number of the reference product. Tank mixes may list several. Empty when e-Phy gives `N/A`. |
| `reference_product_id` | *derived* | string (list) |  |  | `product_id` of the reference product(s), built from `reference_authorisation_number`. |
| `reference_trade_name` | `Nom du produit de référence` | string (list) |  |  | Trade name of the reference product(s). |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `product_substances`

Active substances of each product, split out of the `Substances actives` column of the products file. Exact duplicate entries within one product are removed.

One row per product × active substance. Key: `product_id, substance_name_fr, concentration, unit`. Source file: `produits`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `product_id` | *derived* | string |  | yes | Product this substance belongs to. |
| `substance_name_fr` | `Substances actives` | string |  | yes | Substance name as written in French in the product entry (may name a salt or variant, e.g. `glyphosate sel d'isopropylamine`). |
| `substance_name` | `Substances actives` | string |  |  | Substance name in English, the name in brackets in the product entry. Matches `Nom substance active` in the substances file. |
| `cas_number` | `Numero CAS` | string |  |  | CAS registry number, looked up in the e-Phy active substances file by English name. Empty when e-Phy gives none or the name does not match. |
| `substance_status` | `Etat d’autorisation` | string |  |  | EU approval status of the substance, from the e-Phy substances file. Values: `approved` (*INSCRITE*); `not_approved` (*NON_INSCRITE*); `other` (*AUTRE_CAS*). |
| `concentration` | `Substances actives` | number |  |  | Amount of the substance in the product, in `unit`. |
| `unit` | `Substances actives` | string |  |  | Unit of `concentration` as published, e.g. `g/L`, `%`, `g/kg`, `10^10 UFC/kg`. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `uses`

Every use of every product, authorised or withdrawn. One product can have several rows for the same crop and target with different conditions (e.g. a different dose or harvest interval); each is a separate use. Withdrawn uses that disappear from e-Phy are kept until their end-of-use date has passed, marked `in_source = false`.

One row per authorised use (product × crop × treatment × target × conditions). Key: `use_id`. Source file: `produits_usages`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `use_id` | *derived* | string |  | yes | Stable ID: `fr-use:` + the first 16 hex characters of a SHA-256 hash of product_id, usage label, decision date and every condition field (BBCH stages, dose, unit, harvest interval, number of applications, interval, buffer zones, condition text). Status and end dates are not hashed, so a withdrawal keeps the same ID; a change of dose or conditions gives a new ID. Where two rows would still get the same ID (a handful of old withdrawn rows that differ only in end dates), the end dates are hashed too for those rows. |
| `product_id` | *derived* | string |  | yes | Product this use belongs to. |
| `usage_label` | `identifiant usage` | string |  | yes | e-Phy usage label as published: `crop*treatment*target`, or `crop*treatment` when there is no single target (e.g. weed control). |
| `usage_code` | `identifiant usage lib court` | string |  |  | e-Phy 8-digit code of the usage label from the national usage catalogue, e.g. `00701017`. It identifies the usage (crop × treatment × target), not the product. e-Phy publishes it only in the file of authorised uses, so it is empty for usage labels no longer used by any authorised product. |
| `crop` | `identifiant usage` | string |  | yes | Crop or situation, in French (first part of the usage label). |
| `treatment` | `identifiant usage` | string |  |  | Treatment type, in French abbreviation (second part of the usage label), e.g. `Trt Part.Aer.` (aerial parts), `Désherbage` (weed control). |
| `target_pest` | `identifiant usage` | string |  |  | Target pest, disease or weed, in French (third part of the usage label). Empty when the label has no target. |
| `status` | `etat usage` | string |  | yes | Status of this use. Values: `authorised` (*Autorisé*); `provisionally_authorised` (*Autorisé (Provisoire)*); `withdrawn` (*Retrait*). |
| `decision_date` | `date decision` | date |  |  | Date of the decision for this use. |
| `max_dose` | `dose retenue` | number |  |  | Authorised dose per application (dose retenue), in `dose_unit`. |
| `dose_unit` | `dose retenue unite` | string |  |  | Unit of `max_dose` as published, e.g. `L/ha`, `kg/ha`, `L/hL`, `mL/10 m²`. |
| `max_applications` | `nombre max d'application` | integer |  |  | Maximum number of applications. |
| `min_interval_days` | `intervalle minimum entre applications (jour)` | number | days |  | Minimum interval between applications. |
| `pre_harvest_interval_days` | `delai avant recolte jour` | integer | days |  | Pre-harvest interval: minimum days between the last application and harvest. |
| `pre_harvest_interval_bbch` | `delai avant recolte bbch` | integer |  |  | Pre-harvest interval expressed as the last allowed BBCH growth stage. |
| `bbch_min` | `stade cultural min (BBCH)` | integer |  |  | Earliest crop growth stage (BBCH scale) for application. |
| `bbch_max` | `tade cultural max (BBCH)` | integer |  |  | Latest crop growth stage (BBCH scale) for application. The source column name has a typo (`tade`). |
| `buffer_zone_aquatic_m` | `ZNT aquatique (en m)` | number | m |  | Untreated buffer zone next to water bodies (zone non traitée). |
| `buffer_zone_arthropods_m` | `ZNT arthropodes non cibles (en m)` | number | m |  | Untreated buffer zone to protect non-target arthropods. |
| `buffer_zone_plants_m` | `ZNT plantes non cibles (en m)` | number | m |  | Untreated buffer zone to protect non-target plants. |
| `conditions_text` | `condition emploi` | string |  |  | Conditions of use for this use, free text in French. |
| `end_of_sale_date` | `date fin distribution` | date |  |  | For withdrawn uses: last date the product may be sold for this use. |
| `end_of_use_date` | `date fin utilisation` | date |  |  | For withdrawn uses: last date the product may be used for this use. |
| `in_source` | *derived* | boolean |  | yes | `true` if the row is in this week's e-Phy file. `false` for a withdrawn use that e-Phy has dropped but whose end-of-use date has not yet passed. |
| `usable` | *derived* | boolean |  | yes | `true` if the use is authorised, or withdrawn with an end-of-use date on or after the build date. Not legal advice; check the official decision. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `parallel_permits`

Parallel trade permits (permis de commerce parallèle): products imported from another EU member state and sold in France as identical to a French reference product.

One row per parallel trade permit. Key: `permit_number`. Source file: `permis_de_commerce_parallele`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `permit_number` | `N° Permis` | string |  | yes | Permit number. |
| `permit_id` | *derived* | string |  | yes | Stable ID: `fr-pcp:` + permit number. |
| `trade_name` | `Nom du produit` | string |  | yes | Trade name in France. |
| `holder` | `Détenteur PCP` | string |  | yes | Permit holder. |
| `status` | `Etat d’autorisation` | string |  | yes | Permit status. Values: `authorised` (*AUTORISE*); `withdrawn` (*RETIRE*). |
| `reference_authorisation_number` | `N° AMM de référence français` | string |  |  | Authorisation number of the French reference product. Empty for a few permits. |
| `reference_product_id` | *derived* | string |  |  | `product_id` of the French reference product. |
| `reference_trade_name` | `Produit de référence français` | string |  |  | Trade name of the French reference product. |
| `reference_in_products` | *derived* | boolean |  | yes | `true` if the reference product is present in `products`. |
| `label_mentions` | `Mentions d'étiquetage` | string |  |  | Labelling statements, in French. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `parallel_permit_origins`

The foreign products a parallel trade permit covers. One permit can cover products from several member states.

One row per parallel trade permit × imported product. Key: `permit_number, origin_member_state, imported_authorisation_number, imported_trade_name`. Source file: `permis_de_commerce_parallele`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `permit_number` | `N° Permis` | string |  | yes | Permit number. |
| `origin_member_state` | `Etat Membre d'origine` | string |  |  | Member state the product is imported from, in French, e.g. `Espagne`. |
| `imported_trade_name` | `Nom du produit importé` | string |  |  | Trade name in the member state of origin. |
| `imported_authorisation_number` | `N° AMM du produit importé` | string |  |  | Authorisation number in the member state of origin, as published (free text). |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `product_hazard_statements`

Hazard (H) and supplementary (EUH) statements on each product's label.

One row per product × hazard statement. Key: `product_id, code, text`. Source file: `produits_phrases_de_risque`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `product_id` | *derived* | string |  | yes | Product. |
| `code` | `Libellé court phrase de risque` | string |  | yes | Statement code, e.g. `H302`, `EUH401`. |
| `text` | `Libellé long phrase de risque` | string |  |  | Statement text, in French. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `product_conditions`

Product-level conditions of use, such as operator protection and re-entry intervals.

One row per product × condition of use. Key: `product_id, category, text`. Source file: `produits_condition_emploi`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `product_id` | *derived* | string |  | yes | Product. |
| `category` | `catégorie de condition d’emploi` | string |  |  | Category, in French, e.g. `Protection de l'opérateur`, `Délai de rentrée`. |
| `text` | `condition d’emploi libelle` | string |  |  | Condition text, in French. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `fertiliser_uses`

Uses of fertilisers and growing media (MFSC) and mixed products, by crop group. These products have no per-pest uses; doses are given per application. Source rows that are identical once whitespace is cleaned up are kept once.

One row per use of a fertiliser, growing medium or mixed product. Key: `use_id`. Source file: `mfsc_et_mixte_usage`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `use_id` | *derived* | string |  | yes | Stable ID: `fr-fuse:` + the first 16 hex characters of a SHA-256 hash of every field except `status`, so a withdrawal keeps the same ID. |
| `product_id` | *derived* | string |  | yes | Product this use belongs to. |
| `crop_group` | `type culture libelle` | string |  |  | Crop group, in French, e.g. `Grandes cultures`, `Cultures légumières`, `Autres`. |
| `crop_note` | `culture commentaire` | string |  |  | Free-text note on crops and application method, in French. |
| `status` | `etat usage` | string |  | yes | Status of this use. Values: `authorised` (*Autorisé*); `provisionally_authorised` (*Autorisé (Provisoire)*); `withdrawn` (*Retrait*). |
| `decision_date` | `date decision` | date |  |  | Date of the decision for this use. |
| `min_dose` | `dose min par apport` | number |  |  | Minimum dose per application, in `min_dose_unit`. |
| `min_dose_unit` | `dose min par apport unite` | string |  |  | Unit of `min_dose` as published. |
| `max_dose` | `dose max par apport` | number |  |  | Maximum dose per application, in `max_dose_unit`. |
| `max_dose_unit` | `dose max par apport unite` | string |  |  | Unit of `max_dose` as published. |
| `bbch_min` | `stade cultural min (BBCH)` | integer |  |  | Earliest crop growth stage (BBCH). |
| `bbch_max` | `stade cultural max (BBCH)` | integer |  |  | Latest crop growth stage (BBCH). |
| `application_period_start` | `saison application min` | string |  |  | Start of the application period, in French, e.g. `Au semis`, `Printemps`, `Mars`. |
| `application_period_end` | `saison application max` | string |  |  | End of the application period, in French. |
| `application_period_start_note` | `saison application min commentaire` | string |  |  | Free-text note on the application period, in French. Often the only period information given. |
| `application_period_end_note` | `saison application max commentaire` | string |  |  | Free-text note on the end of the application period, in French. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `fertiliser_components`

Declared composition (guaranteed contents) and claimed components of fertilisers, growing media and mixed products, split out of the `Composition` and `Revendication` columns. Exact duplicate entries within one product are removed.

One row per fertiliser product × declared component. Key: `product_id, kind, component, min_value, min_unit, max_value, max_unit`. Source file: `mfsc_et_mixte_composition`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `product_id` | *derived* | string |  | yes | Product. |
| `kind` | *derived* | string |  | yes | `composition` (from `Composition`: guaranteed content) or `claim` (from `Revendication`: claimed component, often without values). |
| `component` | `Composition / Revendication` | string |  | yes | Component name as published, in French or Latin, e.g. `Matière sèche`, `Bacillus methylotrophicus souche B25`. |
| `min_value` | `Composition / Revendication` | number |  |  | Declared minimum, in `min_unit`. |
| `min_unit` | `Composition / Revendication` | string |  |  | Unit of `min_value` as published, e.g. `%`, `% MB` (of raw mass), `UFC/g`. |
| `max_value` | `Composition / Revendication` | number |  |  | Declared maximum, in `max_unit`. |
| `max_unit` | `Composition / Revendication` | string |  |  | Unit of `max_value` as published. |
| `source_date` | *derived* | date |  | yes | Date of the e-Phy export this row was read from (taken from the archive file name). See manifest.json for the archive URL and SHA-256 hash. |

## `changes`

Change log, cumulative across weeks. Compares each week's tables with the previous week's for `products`, `uses`, `fertiliser_uses` and `parallel_permits`.

One row per weekly change to one field of one record. Key: `source_date, entity, id, change_type, field`.

| Field | French source column | Type | Unit | Required | Definition |
|---|---|---|---|---|---|
| `source_date` | *derived* | date |  | yes | e-Phy export date of the week the change appeared. |
| `previous_source_date` | *derived* | date |  | yes | e-Phy export date it was compared with. |
| `entity` | *derived* | string |  | yes | Table name: `products`, `uses`, `fertiliser_uses` or `parallel_permits`. |
| `id` | *derived* | string |  | yes | Key of the changed row in that table. |
| `change_type` | *derived* | string |  | yes | `added` (new row), `removed` (row no longer published) or `amended` (one field changed; one change row per field). |
| `field` | *derived* | string |  |  | Changed field, for `amended` rows. |
| `old_value` | *derived* | string |  |  | Previous value, for `amended` rows. |
| `new_value` | *derived* | string |  |  | New value, for `amended` rows. |
