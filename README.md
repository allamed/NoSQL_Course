# TP Neo4j — Football (Top‑5 Europe) : Jeu de données + Requêtes

> **But pédagogique.** Fournir un jeu de données prêt à charger dans Neo4j (script Cypher) + une progression de requêtes **du plus simple au plus “graph”**, avec explications. Données **fictives mais plausibles** (repère \~2019–2024) pour favoriser des patterns intéressants (transferts, rivalités, nationalités, etc.).

---

## 1) Mode d’emploi rapide

1. **Créer une base** (vierge) Neo4j (Desktop, AuraDB, Docker…).
2. Ouvrir **Neo4j Browser** et **exécuter** le script de chargement (§3).
3. Lancer les **requêtes d’exploration** (§4) dans l’ordre proposé.
4. (Optionnel) Ajuster l’**affichage** dans le Browser (§2.3) pour voir les noms des joueurs.

---

## 2) Schéma de données

### 2.1 Labels (nœuds)

* **Ligue** `(nom, pays, code_pays)`
* **Club** `(nom, pays)`
* **Ville** `(nom, pays)`
* **Stade** `(nom, capacite)`
* **Coach** `(nom)`
* **Joueur** `(nom, position, pied, numero, valeur_m_eur, note, capitaine)`
* **Pays** `(code, nom)`  (sert d’**équipe nationale**)

### 2.2 Relations (arêtes)

* `(:Club)-[:PARTIE_DE]->(:Ligue)`
* `(:Club)-[:BASE_A]->(:Ville)`
* `(:Club)-[:STADE_DOMICILE]->(:Stade)`
* `(:Coach)-[:COACHE {depuis}]->(:Club)`
* `(:Club)-[:RIVAL_DE]->(:Club)` (symétrique, 2 directions créées)
* `(:Joueur)-[:JOUE_AU_CLUB {depuis}]->(:Club)`
* `(:Joueur)-[:JOUE_EQUIPE_NATIONALE]->(:Pays)`
* `(:Joueur)-[:DEJA_JOUE_A {de, a, transfert_m_eur}]->(:Club)`

### 2.3 Astuce d’affichage dans Neo4j Browser

* Par défaut, le Browser peut afficher un **booléen** (ex. `capitaine:false`) en **caption** pour les joueurs.
* Ouvrir l’outil **Style** (`:style`) → **Nodes** → Label **Joueur** → **Caption = `nom`**.
  (Alternative : créer un alias `name` → `MATCH (p:Joueur) SET p.name = p.nom;` puis utiliser `name`.)

---

## 3) Script Cypher — Chargement complet

> **Exécute tout ce bloc dans Neo4j Browser.**

```cypher
// ======================================================================
//  Jeu de données "Top-5 Europe" pour TP Neo4j (FR)
//  Noeuds: Ligue, Club, Ville, Stade, Coach, Joueur, Pays
//  Relations: PARTIE_DE, STADE_DOMICILE, BASE_A, COACHE,
//             JOUE_AU_CLUB, JOUE_EQUIPE_NATIONALE, DEJA_JOUE_A, RIVAL_DE
// ======================================================================

// =========================[ CONSTRAINTS / INDEX ]=======================
CREATE CONSTRAINT IF NOT EXISTS
FOR (l:Ligue) REQUIRE l.nom IS UNIQUE;

CREATE CONSTRAINT IF NOT EXISTS
FOR (c:Club) REQUIRE c.nom IS UNIQUE;

CREATE CONSTRAINT IF NOT EXISTS
FOR (s:Stade) REQUIRE s.nom IS UNIQUE;

CREATE CONSTRAINT IF NOT EXISTS
FOR (v:Ville) REQUIRE v.nom IS UNIQUE;

CREATE CONSTRAINT IF NOT EXISTS
FOR (co:Coach) REQUIRE co.nom IS UNIQUE;

CREATE CONSTRAINT IF NOT EXISTS
FOR (p:Joueur) REQUIRE p.nom IS UNIQUE;

CREATE CONSTRAINT IF NOT EXISTS
FOR (pa:Pays) REQUIRE pa.code IS UNIQUE;

// =============================[ PAYS ]==================================
WITH [
  {code:'ENG', nom:'Angleterre'}, {code:'ESP', nom:'Espagne'}, {code:'ITA', nom:'Italie'},
  {code:'FRA', nom:'France'}, {code:'DEU', nom:'Allemagne'}, {code:'BRA', nom:'Brésil'},
  {code:'ARG', nom:'Argentine'}, {code:'BEL', nom:'Belgique'}, {code:'NOR', nom:'Norvège'},
  {code:'POR', nom:'Portugal'}, {code:'MAR', nom:'Maroc'}, {code:'NLD', nom:'Pays-Bas'},
  {code:'POL', nom:'Pologne'}, {code:'URY', nom:'Uruguay'}, {code:'HRV', nom:'Croatie'},
  {code:'SEN', nom:'Sénégal'}, {code:'EGY', nom:'Égypte'}, {code:'SRB', nom:'Serbie'},
  {code:'TUR', nom:'Turquie'}, {code:'CHE', nom:'Suisse'}, {code:'GAB', nom:'Gabon'},
  {code:'COD', nom:'RD Congo'}
] AS pays
UNWIND pays AS p
MERGE (pa:Pays {code:p.code})
ON CREATE SET pa.nom=p.nom;

// =============================[ LIGUES ]================================
WITH [
  {nom:'Premier League', pays:'Angleterre', code_pays:'ENG'},
  {nom:'LaLiga',         pays:'Espagne',    code_pays:'ESP'},
  {nom:'Serie A',        pays:'Italie',     code_pays:'ITA'},
  {nom:'Bundesliga',     pays:'Allemagne',  code_pays:'DEU'},
  {nom:'Ligue 1',        pays:'France',     code_pays:'FRA'}
] AS ligues
UNWIND ligues AS l
MERGE (lg:Ligue {nom:l.nom})
ON CREATE SET lg.pays=l.pays, lg.code_pays=l.code_pays;

// =============================[ VILLES ]================================
WITH [
  {nom:'Manchester', pays:'Angleterre'}, {nom:'Liverpool',  pays:'Angleterre'},
  {nom:'Madrid',     pays:'Espagne'},    {nom:'Barcelone',  pays:'Espagne'},
  {nom:'Milan',      pays:'Italie'},     {nom:'Turin',      pays:'Italie'},
  {nom:'Munich',     pays:'Allemagne'},  {nom:'Dortmund',   pays:'Allemagne'},
  {nom:'Paris',      pays:'France'},     {nom:'Marseille',  pays:'France'}
] AS villes
UNWIND villes AS v
MERGE (ville:Ville {nom:v.nom})
ON CREATE SET ville.pays=v.pays;

// =============================[ CLUBS ]=================================
// 10 clubs (2 par ligue) avec stade & coach
WITH [
  // Premier League
  {nom:'Manchester City', ligue:'Premier League', ville:'Manchester',  stade:'Etihad Stadium',         capacite: 53400, coach:'Pep Guardiola',        coach_depuis:2016},
  {nom:'Liverpool',       ligue:'Premier League', ville:'Liverpool',   stade:'Anfield',                capacite: 54074, coach:'Jürgen Klopp',         coach_depuis:2015},

  // LaLiga
  {nom:'Real Madrid',     ligue:'LaLiga',         ville:'Madrid',      stade:'Santiago Bernabéu',      capacite: 81044, coach:'Carlo Ancelotti',      coach_depuis:2021},
  {nom:'FC Barcelona',    ligue:'LaLiga',         ville:'Barcelone',   stade:'Camp Nou',               capacite: 99354, coach:'Xavi Hernández',       coach_depuis:2021},

  // Serie A
  {nom:'Inter Milan',     ligue:'Serie A',        ville:'Milan',       stade:'San Siro',               capacite: 80018, coach:'Simone Inzaghi',       coach_depuis:2021},
  {nom:'Juventus',        ligue:'Serie A',        ville:'Turin',       stade:'Allianz Stadium',        capacite: 41507, coach:'Massimiliano Allegri', coach_depuis:2021},

  // Bundesliga
  {nom:'Bayern Munich',   ligue:'Bundesliga',     ville:'Munich',      stade:'Allianz Arena',          capacite: 75000, coach:'Thomas Tuchel',        coach_depuis:2023},
  {nom:'Borussia Dortmund',ligue:'Bundesliga',    ville:'Dortmund',    stade:'Signal Iduna Park',      capacite: 81365, coach:'Edin Terzić',          coach_depuis:2022},

  // Ligue 1
  {nom:'Paris Saint-Germain', ligue:'Ligue 1',    ville:'Paris',       stade:'Parc des Princes',       capacite: 47929, coach:'Luis Enrique',         coach_depuis:2023},
  {nom:'Olympique de Marseille', ligue:'Ligue 1', ville:'Marseille',   stade:'Stade Vélodrome',        capacite: 67394, coach:'Gennaro Gattuso',      coach_depuis:2023}
] AS clubs
UNWIND clubs AS c
MATCH (lg:Ligue {nom:c.ligue})
MATCH (v:Ville {nom:c.ville})
MERGE (club:Club {nom:c.nom})
  ON CREATE SET club.pays=lg.pays
MERGE (club)-[:PARTIE_DE]->(lg)
MERGE (club)-[:BASE_A]->(v)
MERGE (s:Stade {nom:c.stade})
  ON CREATE SET s.capacite=c.capacite
MERGE (club)-[:STADE_DOMICILE]->(s)
MERGE (co:Coach {nom:c.coach})
MERGE (co)-[:COACHE {depuis:c.coach_depuis}]->(club);

// ============================[ RIVALITES ]===============================
WITH [
  ['Real Madrid','FC Barcelona'],
  ['Bayern Munich','Borussia Dortmund'],
  ['Paris Saint-Germain','Olympique de Marseille'],
  ['Inter Milan','Juventus'],
  ['Manchester City','Liverpool']
] AS paires
UNWIND paires AS pair
MATCH (c1:Club {nom:pair[0]}), (c2:Club {nom:pair[1]})
MERGE (c1)-[:RIVAL_DE]->(c2)
MERGE (c2)-[:RIVAL_DE]->(c1);

// =============================[ JOUEURS ]================================
// Pour chaque joueur: nom, club actuel, nationalité, position, pied, numero,
// valeur_m_eur (approx), note (1-99), capitaine (bool), depuis (année),
// historique = [{club, de, a, fee}]
WITH [
  // Manchester City
  {nom:'Erling Haaland', club:'Manchester City', nat:'NOR', position:'Attaquant', pied:'G', numero:9,  valeur:180, note:93, capitaine:false, depuis:2022,
    historique:[{club:'Borussia Dortmund',de:2020,a:2022,fee:60}]},
  {nom:'Kevin De Bruyne',club:'Manchester City', nat:'BEL', position:'Milieu',    pied:'D', numero:17, valeur:80,  note:92, capitaine:false, depuis:2015,
    historique:[{club:'VfL Wolfsburg',de:2014,a:2015,fee:75}]},
  {nom:'Phil Foden',     club:'Manchester City', nat:'ENG', position:'Milieu',    pied:'G', numero:47, valeur:120, note:91, capitaine:false, depuis:2017, historique:[]},
  {nom:'Rodri',          club:'Manchester City', nat:'ESP', position:'Milieu défensif', pied:'D', numero:16, valeur:110, note:91, capitaine:false, depuis:2019,
    historique:[{club:'Atlético Madrid',de:2018,a:2019,fee:70}]},
  {nom:'Ederson',        club:'Manchester City', nat:'BRA', position:'Gardien',   pied:'G', numero:31, valeur:45,  note:89, capitaine:false, depuis:2017,
    historique:[{club:'Benfica',de:2015,a:2017,fee:40}]},

  // Liverpool
  {nom:'Mohamed Salah',  club:'Liverpool',       nat:'EGY', position:'Ailier droit', pied:'G', numero:11, valeur:90, note:91, capitaine:false, depuis:2017,
    historique:[{club:'AS Roma',de:2015,a:2017,fee:42}]},
  {nom:'Virgil van Dijk',club:'Liverpool',       nat:'NLD', position:'Défenseur central', pied:'D', numero:4, valeur:50, note:90, capitaine:true, depuis:2018,
    historique:[{club:'Southampton',de:2015,a:2018,fee:84}]},
  {nom:'Alisson Becker', club:'Liverpool',       nat:'BRA', position:'Gardien',   pied:'D', numero:1,  valeur:45, note:89, capitaine:false, depuis:2018,
    historique:[{club:'AS Roma',de:2016,a:2018,fee:62}]},
  {nom:'Trent Alexander-Arnold', club:'Liverpool', nat:'ENG', position:'Latéral droit', pied:'D', numero:66, valeur:85, note:90, capitaine:false, depuis:2016, historique:[]},
  {nom:'Darwin Núñez',   club:'Liverpool',       nat:'URY', position:'Attaquant', pied:'D', numero:9,  valeur:70, note:86, capitaine:false, depuis:2022,
    historique:[{club:'Benfica',de:2020,a:2022,fee:75}]},

  // Real Madrid
  {nom:'Jude Bellingham',club:'Real Madrid',     nat:'ENG', position:'Milieu offensif', pied:'D', numero:5,  valeur:180, note:93, capitaine:false, depuis:2023,
    historique:[{club:'Borussia Dortmund',de:2020,a:2023,fee:103},{club:'Birmingham City',de:2019,a:2020,fee:0}]},
  {nom:'Vinícius Júnior',club:'Real Madrid',     nat:'BRA', position:'Ailier gauche',  pied:'D', numero:7,  valeur:150, note:92, capitaine:false, depuis:2018,
    historique:[{club:'Flamengo',de:2017,a:2018,fee:45}]},
  {nom:'Luka Modrić',    club:'Real Madrid',     nat:'HRV', position:'Milieu',    pied:'D', numero:10, valeur:10, note:88, capitaine:false, depuis:2012,
    historique:[{club:'Tottenham',de:2008,a:2012,fee:35}]},
  {nom:'Toni Kroos',     club:'Real Madrid',     nat:'DEU', position:'Milieu',    pied:'D', numero:8,  valeur:8,  note:88, capitaine:false, depuis:2014,
    historique:[{club:'Bayern Munich',de:2007,a:2014,fee:25}]},
  {nom:'Thibaut Courtois',club:'Real Madrid',    nat:'BEL', position:'Gardien',   pied:'G', numero:1,  valeur:35, note:90, capitaine:false, depuis:2018,
    historique:[{club:'Chelsea',de:2011,a:2018,fee:35}]},

  // FC Barcelona
  {nom:'Robert Lewandowski',club:'FC Barcelona', nat:'POL', position:'Attaquant', pied:'D', numero:9,  valeur:35, note:90, capitaine:false, depuis:2022,
    historique:[{club:'Bayern Munich',de:2014,a:2022,fee:45},{club:'Borussia Dortmund',de:2010,a:2014,fee:0}]},
  {nom:'Pedri',          club:'FC Barcelona',    nat:'ESP', position:'Milieu',    pied:'D', numero:8,  valeur:100, note:90, capitaine:false, depuis:2020,
    historique:[{club:'Las Palmas',de:2019,a:2020,fee:5}]},
  {nom:'Gavi',           club:'FC Barcelona',    nat:'ESP', position:'Milieu',    pied:'D', numero:6,  valeur:90,  note:89, capitaine:false, depuis:2021, historique:[]},
  {nom:'Ronald Araújo',  club:'FC Barcelona',    nat:'URY', position:'Défenseur central', pied:'D', numero:4, valeur:70, note:88, capitaine:false, depuis:2018,
    historique:[{club:'Boston River',de:2016,a:2018,fee:2}]},
  {nom:'Marc-André ter Stegen', club:'FC Barcelona', nat:'DEU', position:'Gardien', pied:'D', numero:1, valeur:30, note:90, capitaine:false, depuis:2014,
    historique:[{club:'Borussia Mönchengladbach',de:2010,a:2014,fee:12}]},

  // Inter Milan
  {nom:'Lautaro Martínez',club:'Inter Milan',    nat:'ARG', position:'Attaquant', pied:'D', numero:10, valeur:120, note:91, capitaine:true,  depuis:2018,
    historique:[{club:'Racing Club',de:2015,a:2018,fee:25}]},
  {nom:'Nicolò Barella', club:'Inter Milan',     nat:'ITA', position:'Milieu',    pied:'D', numero:23, valeur:75,  note:89, capitaine:false, depuis:2019,
    historique:[{club:'Cagliari',de:2015,a:2019,fee:32}]},
  {nom:'Hakan Çalhanoğlu',club:'Inter Milan',    nat:'TUR', position:'Milieu',    pied:'D', numero:20, valeur:45,  note:88, capitaine:false, depuis:2021,
    historique:[{club:'AC Milan',de:2017,a:2021,fee:0}]},
  {nom:'Federico Dimarco',club:'Inter Milan',    nat:'ITA', position:'Latéral gauche', pied:'G', numero:32, valeur:45, note:86, capitaine:false, depuis:2017,
    historique:[{club:'Hellas Verona',de:2019,a:2021,fee:0}]},
  {nom:'Benjamin Pavard',club:'Inter Milan',     nat:'FRA', position:'Défenseur', pied:'D', numero:28, valeur:40,  note:86, capitaine:false, depuis:2023,
    historique:[{club:'VfB Stuttgart',de:2016,a:2019,fee:35},{club:'Bayern Munich',de:2019,a:2023,fee:50}]},

  // Juventus
  {nom:'Dušan Vlahović', club:'Juventus',        nat:'SRB', position:'Attaquant', pied:'G', numero:9,  valeur:70,  note:86, capitaine:false, depuis:2022,
    historique:[{club:'Fiorentina',de:2018,a:2022,fee:81}]},
  {nom:'Federico Chiesa',club:'Juventus',        nat:'ITA', position:'Ailier',    pied:'D', numero:7,  valeur:60,  note:86, capitaine:false, depuis:2020,
    historique:[{club:'Fiorentina',de:2016,a:2020,fee:50}]},
  {nom:'Adrien Rabiot',  club:'Juventus',        nat:'FRA', position:'Milieu',    pied:'G', numero:25, valeur:35,  note:85, capitaine:false, depuis:2019,
    historique:[{club:'Paris Saint-Germain',de:2012,a:2019,fee:0}]},
  {nom:'Manuel Locatelli',club:'Juventus',       nat:'ITA', position:'Milieu',    pied:'D', numero:5,  valeur:35,  note:84, capitaine:false, depuis:2021,
    historique:[{club:'Sassuolo',de:2019,a:2021,fee:37}]},
  {nom:'Wojciech Szczęsny',club:'Juventus',      nat:'POL', position:'Gardien',   pied:'D', numero:1,  valeur:12,  note:84, capitaine:false, depuis:2017,
    historique:[{club:'Arsenal',de:2009,a:2017,fee:14}]},

  // Bayern Munich
  {nom:'Harry Kane',     club:'Bayern Munich',   nat:'ENG', position:'Attaquant', pied:'D', numero:9,  valeur:110, note:91, capitaine:false, depuis:2023,
    historique:[{club:'Tottenham Hotspur',de:2011,a:2023,fee:100}]},
  {nom:'Jamal Musiala',  club:'Bayern Munich',   nat:'DEU', position:'Milieu offensif', pied:'D', numero:42, valeur:120, note:91, capitaine:false, depuis:2019,
    historique:[{club:'Chelsea',de:2011,a:2019,fee:0}]},
  {nom:'Joshua Kimmich', club:'Bayern Munich',   nat:'DEU', position:'Milieu défensif', pied:'D', numero:6, valeur:65, note:89, capitaine:false, depuis:2015,
    historique:[{club:'RB Leipzig',de:2013,a:2015,fee:8}]},
  {nom:'Thomas Müller',  club:'Bayern Munich',   nat:'DEU', position:'Milieu offensif', pied:'D', numero:25, valeur:10, note:87, capitaine:false, depuis:2008, historique:[]},
  {nom:'Manuel Neuer',   club:'Bayern Munich',   nat:'DEU', position:'Gardien',   pied:'D', numero:1,  valeur:8,  note:87, capitaine:true,  depuis:2011,
    historique:[{club:'Schalke 04',de:2005,a:2011,fee:30}]},

  // Borussia Dortmund
  {nom:'Marco Reus',     club:'Borussia Dortmund', nat:'DEU', position:'Milieu offensif', pied:'D', numero:11, valeur:8, note:85, capitaine:false, depuis:2012,
    historique:[{club:'Borussia Mönchengladbach',de:2009,a:2012,fee:17}]},
  {nom:'Mats Hummels',   club:'Borussia Dortmund', nat:'DEU', position:'Défenseur central', pied:'D', numero:15, valeur:5, note:85, capitaine:false, depuis:2019,
    historique:[{club:'Bayern Munich',de:2016,a:2019,fee:35}]},
  {nom:'Julian Brandt',  club:'Borussia Dortmund', nat:'DEU', position:'Milieu offensif', pied:'D', numero:19, valeur:35, note:85, capitaine:false, depuis:2019,
    historique:[{club:'Bayer Leverkusen',de:2014,a:2019,fee:25}]},
  {nom:'Gregor Kobel',   club:'Borussia Dortmund', nat:'CHE', position:'Gardien', pied:'D', numero:1,  valeur:35, note:85, capitaine:false, depuis:2021,
    historique:[{club:'VfB Stuttgart',de:2020,a:2021,fee:15}]},
  {nom:'Karim Adeyemi',  club:'Borussia Dortmund', nat:'DEU', position:'Ailier',  pied:'D', numero:27, valeur:28, note:83, capitaine:false, depuis:2022,
    historique:[{club:'RB Salzburg',de:2018,a:2022,fee:38}]},

  // Paris Saint-Germain
  {nom:'Kylian Mbappé',  club:'Paris Saint-Germain', nat:'FRA', position:'Attaquant', pied:'D', numero:7,  valeur:180, note:93, capitaine:false, depuis:2017,
    historique:[{club:'AS Monaco',de:2015,a:2017,fee:180}]},
  {nom:'Achraf Hakimi',  club:'Paris Saint-Germain', nat:'MAR', position:'Latéral droit', pied:'D', numero:2,  valeur:70, note:88, capitaine:false, depuis:2021,
    historique:[{club:'Inter Milan',de:2020,a:2021,fee:60},{club:'Borussia Dortmund',de:2018,a:2020,fee:0}]},
  {nom:'Ousmane Dembélé',club:'Paris Saint-Germain', nat:'FRA', position:'Ailier',   pied:'G', numero:10, valeur:60, note:87, capitaine:false, depuis:2023,
    historique:[{club:'FC Barcelona',de:2017,a:2023,fee:135},{club:'Borussia Dortmund',de:2016,a:2017,fee:15}]},
  {nom:'Marquinhos',     club:'Paris Saint-Germain', nat:'BRA', position:'Défenseur central', pied:'D', numero:5, valeur:50, note:88, capitaine:true, depuis:2013,
    historique:[{club:'AS Roma',de:2012,a:2013,fee:31}]},
  {nom:'Gianluigi Donnarumma', club:'Paris Saint-Germain', nat:'ITA', position:'Gardien', pied:'D', numero:99, valeur:45, note:88, capitaine:false, depuis:2021,
    historique:[{club:'AC Milan',de:2015,a:2021,fee:0}]},

  // Olympique de Marseille
  {nom:'Pierre-Emerick Aubameyang', club:'Olympique de Marseille', nat:'GAB', position:'Attaquant', pied:'D', numero:10, valeur:6, note:83, capitaine:false, depuis:2023,
    historique:[{club:'Arsenal',de:2018,a:2022,fee:64}]},
  {nom:'Jonathan Clauss', club:'Olympique de Marseille', nat:'FRA', position:'Latéral droit', pied:'D', numero:7, valeur:20, note:84, capitaine:false, depuis:2022,
    historique:[{club:'RC Lens',de:2020,a:2022,fee:9}]},
  {nom:'Pau López',       club:'Olympique de Marseille', nat:'ESP', position:'Gardien', pied:'D', numero:16, valeur:10, note:82, capitaine:false, depuis:2021,
    historique:[{club:'AS Roma',de:2019,a:2021,fee:23}]},
  {nom:'Jordan Veretout', club:'Olympique de Marseille', nat:'FRA', position:'Milieu',  pied:'D', numero:27, valeur:12, note:82, capitaine:false, depuis:2022,
    historique:[{club:'AS Roma',de:2019,a:2022,fee:13}]},
  {nom:'Chancel Mbemba',  club:'Olympique de Marseille', nat:'COD', position:'Défenseur central', pied:'D', numero:99, valeur:14, note:82, capitaine:false, depuis:2022,
    historique:[{club:'FC Porto',de:2018,a:2022,fee:0}]}
] AS joueurs

UNWIND joueurs AS j
// Joueur + nationalité
MERGE (p:Joueur {nom:j.nom})
  ON CREATE SET p.position=j.position, p.pied=j.pied, p.numero=j.numero,
                p.valeur_m_eur=j.valeur, p.note=j.note, p.capitaine=j.capitaine
  ON MATCH  SET p.position=j.position, p.pied=j.pied, p.numero=j.numero,
                p.valeur_m_eur=j.valeur, p.note=j.note, p.capitaine=j.capitaine
WITH j, p
MATCH (c:Club {nom:j.club})
MERGE (p)-[:JOUE_AU_CLUB {depuis:j.depuis}]->(c)
WITH j, p
MATCH (pa:Pays {code:j.nat})
MERGE (p)-[:JOUE_EQUIPE_NATIONALE]->(pa)
// Historique (clubs précédents)
FOREACH (h IN coalesce(j.historique,[]) |
  MERGE (pc:Club {nom:h.club})
    ON CREATE SET pc.pays = 'Inconnu'
  MERGE (p)-[:DEJA_JOUE_A {de:h.de, a:h.a, transfert_m_eur:coalesce(h.fee,0)}]->(pc)
);

// (Optionnel) Alias d’affichage pour Neo4j Browser/Bloom
// MATCH (p:Joueur) SET p.name = p.nom;

// ======================================================================
//                           EXEMPLES DE REQUETES
//   (Des requêtes plus détaillées et expliquées figurent en §4)
// ======================================================================
```

---

## 4) Parcours de requêtes (du simple au “graph”) — avec explications

> **Conseil.** Exécute ces blocs dans l’ordre pour une montée en puissance progressive.

### 4.0 — Sanity check & découverte

```cypher
// L0.1 — Compter les nœuds par label (vue d’ensemble)
MATCH (n) RETURN labels(n) AS labels, count(*) AS nb ORDER BY nb DESC;
// Utile pour vérifier que le chargement s’est bien passé.

// L0.2 — Schéma logique (si supporté)
CALL db.schema.visualization();
// Affiche labels & relations (non pondéré par cardinalités).

// L0.3 — Contraintes/index
SHOW CONSTRAINTS;
// Vérifie l’unicité sur nom/code.
```

### 4.1 — Bases (listes & filtres simples)

```cypher
// L1.1 — Tous les joueurs (ordre alpha)
MATCH (p:Joueur) RETURN p.nom ORDER BY p.nom;
// Découverte brute de l’entité Joueur.

// L1.2 — Joueurs avec leur club actuel
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club)
RETURN p.nom, c.nom AS club ORDER BY club, p.nom;
// Premier pattern 1‑hop.

// L1.3 — Joueurs d’un club donné (paramétrable)
:param club => 'Real Madrid';
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club {nom:$club})
RETURN p.nom, p.position, p.numero ORDER BY p.position, p.nom;
// Introduction aux paramètres (bonne pratique pour réutiliser).

// L1.4 — Clubs et leur ligue
MATCH (c:Club)-[:PARTIE_DE]->(l:Ligue)
RETURN c.nom AS club, l.nom AS ligue ORDER BY ligue, club;

// L1.5 — Clubs, ville & stade (infrastructure)
MATCH (c:Club)-[:BASE_A]->(v:Ville), (c)-[:STADE_DOMICILE]->(s:Stade)
RETURN c.nom AS club, v.nom AS ville, s.nom AS stade, s.capacite AS capacite
ORDER BY capacite DESC;
```

**Pourquoi c’est utile ?**
Ces requêtes valident le chargement et familiarisent avec les **patterns 1 saut**, l’usage des **paramètres**, et l’**agrégation** simple.

### 4.2 — Agrégations & classements

```cypher
// L2.1 — Nb de joueurs par ligue
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club)-[:PARTIE_DE]->(l:Ligue)
RETURN l.nom AS ligue, count(p) AS nb_joueurs ORDER BY nb_joueurs DESC;
// Group by classique.

// L2.2 — Répartition des nationalités par ligue (TOP 5 par ligue)
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(:Club)-[:PARTIE_DE]->(l:Ligue),
      (p)-[:JOUE_EQUIPE_NATIONALE]->(pa:Pays)
WITH l, pa, count(*) AS nb
ORDER BY l.nom, nb DESC
WITH l, collect({pays:pa.nom, nb:nb})[0..5] AS top5
RETURN l.nom AS ligue, top5;
// Illustration de collect() + slicing.

// L2.3 — Valeur totale de l’effectif par club
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club)
RETURN c.nom AS club, round(sum(p.valeur_m_eur)) AS valeur_totale_M€
ORDER BY valeur_totale_M€ DESC;
// SUM, ORDER BY et arrondi pour lisibilité.

// L2.4 — TOP 5 joueurs les plus chers par ligue
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(:Club)-[:PARTIE_DE]->(l:Ligue)
WITH l, p ORDER BY l.nom, p.valeur_m_eur DESC
WITH l, collect({joueur:p.nom, valeur:p.valeur_m_eur})[0..5] AS top5
RETURN l.nom AS ligue, top5;
// Classement par sous‑groupe.

// L2.5 — Ancienneté des joueurs dans leur club
MATCH (p:Joueur)-[r:JOUE_AU_CLUB]->(c:Club)
RETURN p.nom, c.nom AS club, (2025 - r.depuis) AS anciennete
ORDER BY anciennete DESC, p.nom;
// Calcul sur propriété relationnelle (r.depuis).

// L2.6 — Capacité des stades par ligue
MATCH (c:Club)-[:PARTIE_DE]->(l:Ligue), (c)-[:STADE_DOMICILE]->(s:Stade)
RETURN l.nom AS ligue, c.nom AS club, s.capacite AS capacite
ORDER BY ligue, capacite DESC;
```

**Pourquoi c’est utile ?**
On combine **patterns** et **agrégations** pour produire des **indicateurs** (effectifs, valeurs, ancienneté, capacités).

### 4.3 — Requêtes “graph” (patterns & parcours)

```cypher
// L3.1 — Coéquipiers actuels d’un joueur
:param joueur => 'Erling Haaland';
MATCH (p:Joueur {nom:$joueur})-[:JOUE_AU_CLUB]->(c:Club)<-[:JOUE_AU_CLUB]-(t:Joueur)
WHERE t <> p
RETURN t.nom AS coequipier, c.nom AS club ORDER BY coequipier;
// Pattern 2‑hops via le club.

// L3.2 — Chemin le plus court entre deux stars
:param a => 'Kylian Mbappé';
:param b => 'Robert Lewandowski';
MATCH (a:Joueur {nom:$a}), (b:Joueur {nom:$b})
MATCH p = shortestPath((a)-[*..4]-(b))
RETURN p;
// Découverte de shortestPath sur sous‑graphe implicite.

// L3.3 — Joueurs ayant déjà joué dans ≥ 2 clubs (carrière mobile)
MATCH (p:Joueur)-[:DEJA_JOUE_A]->(c1:Club), (p)-[:DEJA_JOUE_A]->(c2:Club)
WHERE c1 <> c2
RETURN p.nom AS joueur, count(DISTINCT c1) AS nb_clubs
ORDER BY nb_clubs DESC, joueur;
// Détection de trajectoires multiples.

// L3.4 — Liste des anciens clubs d’un joueur (pattern comprehension)
:param joueur => 'Kevin De Bruyne';
MATCH (p:Joueur {nom:$joueur})
RETURN p.nom AS joueur,
       [(p)-[r:DEJA_JOUE_A]->(c) | c.nom] AS anciens_clubs;

// L3.5 — Joueurs ayant été dans un club rival de leur club actuel
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club),
      (c)-[:RIVAL_DE]->(r:Club),
      (p)-[:DEJA_JOUE_A]->(r)
RETURN p.nom, c.nom AS club_actuel, r.nom AS ancien_rival
ORDER BY p.nom;

// L3.6 — Clubs classés par degré de rivalités
MATCH (c:Club)-[:RIVAL_DE]-()
RETURN c.nom AS club, count(*) AS degre_rivalites
ORDER BY degre_rivalites DESC;

// L3.7 — Paires partageant la même sélection ET le même club actuel
MATCH (p1:Joueur)-[:JOUE_EQUIPE_NATIONALE]->(pa:Pays)<-[:JOUE_EQUIPE_NATIONALE]-(p2:Joueur),
      (p1)-[:JOUE_AU_CLUB]->(c:Club)<-[:JOUE_AU_CLUB]-(p2)
WHERE p1.nom < p2.nom
RETURN pa.nom AS pays, c.nom AS club, p1.nom, p2.nom
ORDER BY pays, club;

// L3.8 — “Ex-Bayern” aujourd’hui ailleurs
MATCH (p:Joueur)-[:DEJA_JOUE_A]->(:Club {nom:'Bayern Munich'}),
      (p)-[:JOUE_AU_CLUB]->(cAct:Club)
WHERE cAct.nom <> 'Bayern Munich'
RETURN p.nom, cAct.nom AS club_actuel
ORDER BY club_actuel, p.nom;

// L3.9 — Joueurs dont la sélection = pays de la ligue (local heroes)
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(:Club)-[:PARTIE_DE]->(l:Ligue),
      (p)-[:JOUE_EQUIPE_NATIONALE]->(pa:Pays)
WHERE pa.code = l.code_pays
RETURN p.nom, pa.nom AS pays, l.nom AS ligue
ORDER BY ligue, p.nom;

// L3.10 — Derby graph : joueurs des clubs rivaux
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club)-[:RIVAL_DE]->(r:Club)<-[:JOUE_AU_CLUB]-(q:Joueur)
WHERE p <> q
RETURN p.nom AS joueur, c.nom AS club, r.nom AS club_rival, q.nom AS joueur_du_rival
ORDER BY club, joueur;
```

**Pourquoi c’est utile ?**
On exploite **plusieurs labels & relations** dans une même requête et on illustre des **cas métiers** (rivalités, alumni, cœurs nationaux, etc.).

### 4.4 — Analyses ciblées (transferts, ligues, filtres)

```cypher
// L4.1 — Transferts sortants d’un joueur (historique + montants)
:param joueur => 'Kylian Mbappé';
MATCH (p:Joueur {nom:$joueur})-[r:DEJA_JOUE_A]->(c:Club)
RETURN c.nom AS ancien_club, r.de AS de, r.a AS a, r.transfert_m_eur AS montant_M€
ORDER BY r.a DESC;

// L4.2 — Passés par Dortmund -> aujourd’hui au Barça/Real
MATCH (p:Joueur)-[:DEJA_JOUE_A]->(bd:Club {nom:'Borussia Dortmund'}),
      (p)-[:JOUE_AU_CLUB]->(cAct:Club)
WHERE cAct.nom IN ['FC Barcelona','Real Madrid']
RETURN p.nom, cAct.nom AS club_actuel
ORDER BY p.nom;

// L4.3 — Valeur totale par ligue
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club)-[:PARTIE_DE]->(l:Ligue)
WITH l, sum(p.valeur_m_eur) AS somme
RETURN l.nom AS ligue, round(somme) AS valeur_totale_M€
ORDER BY valeur_totale_M€ DESC;

// L4.4 — Distribution des postes par club
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c:Club)
RETURN c.nom AS club, p.position AS poste, count(*) AS nb
ORDER BY club, nb DESC;

// L4.5 — Joueurs marocains (ou param code pays)
:param codePays => 'MAR';
MATCH (p:Joueur)-[:JOUE_EQUIPE_NATIONALE]->(pa:Pays {code:$codePays})
OPTIONAL MATCH (p)-[:JOUE_AU_CLUB]->(c:Club)-[:PARTIE_DE]->(l:Ligue)
RETURN p.nom, pa.nom AS pays, c.nom AS club, l.nom AS ligue
ORDER BY ligue, club, p.nom;
```

### 4.5 — Patterns avancés & “trucs de graphe”

```cypher
// L5.1 — Réseau d’alumni (même ancien club)
MATCH (p1:Joueur)-[:DEJA_JOUE_A]->(c:Club)<-[:DEJA_JOUE_A]-(p2:Joueur)
WHERE p1.nom < p2.nom
RETURN c.nom AS ancien_club, p1.nom, p2.nom
ORDER BY ancien_club, p1.nom;

// L5.2 — Paires connectées en ≤ 3 sauts (club/selection/rivalités)
MATCH (p1:Joueur), (p2:Joueur)
WHERE p1.nom < p2.nom
MATCH p = shortestPath((p1)-[*..3]-(p2))
RETURN p1.nom, p2.nom, length(p) AS hops
ORDER BY hops, p1.nom
LIMIT 20;

// L5.3 — “Anciens du rival” aujourd’hui dans le club
MATCH (c:Club)-[:RIVAL_DE]->(r:Club)
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c),
      (p)-[:DEJA_JOUE_A]->(r)
RETURN c.nom AS club, r.nom AS ancien_rival, p.nom
ORDER BY club, p.nom;

// L5.4 — Clubs “hub” d’anciens (nb d’arêtes DEJA_JOUE_A entrants)
MATCH (p:Joueur)-[:DEJA_JOUE_A]->(c:Club)
RETURN c.nom AS club, count(*) AS alumni_in
ORDER BY alumni_in DESC;

// L5.5 — Chaînes joueur→club→ligue→club (2 ligues différentes)
MATCH (p:Joueur)-[:JOUE_AU_CLUB]->(c1:Club)-[:PARTIE_DE]->(l1:Ligue),
      (p)-[:DEJA_JOUE_A]->(c2:Club)-[:PARTIE_DE]->(l2:Ligue)
WHERE l1 <> l2
RETURN p.nom, c2.nom AS ancien_club, l2.nom AS ancienne_ligue, c1.nom AS club_actuel, l1.nom AS ligue_actuelle
ORDER BY p.nom;
```

### 4.6 — Bonus (si **GDS** installé)

```cypher
// Degré sur le sous-graphe Rivalités (projection non persistante)
CALL gds.graph.project('rivalites', 'Club', 'RIVAL_DE');
CALL gds.degree.stream('rivalites')
YIELD nodeId, score
RETURN gds.util.asNode(nodeId).nom AS club, score AS degre
ORDER BY degre DESC;
CALL gds.graph.drop('rivalites');
```

---

## 5) Pistes d’exercices (pour ton TP)

1. **Écrire 3 questions métier** (ex. “Quels joueurs évoluent dans une ligue du même pays que leur sélection ?”) et les traduire en Cypher.
2. **Trouver un chemin** entre deux joueurs en imposant un passage par un **rival**.
3. Calculer la **valeur moyenne** des joueurs par **poste** et par **ligue**.
4. Identifier le **club** avec le plus grand nombre de **nationalités** différentes.
5. Construire un sous-graphe “**Derby Day**” (clubs + rivaux + joueurs actuels) et l’exporter (via APOC si disponible).

---

## 6) Notes & adaptations

* Les données sont conçues pour **illustrer** : n’hésite pas à **ajouter** des joueurs/clubs/relations pour ton public.
* Tu peux transformer ce script en **CSV + Data Importer** si tu préfères une approche “ETL visuel”.
* Pour Bloom/Browser, règle le **caption** des nœuds **Joueur** sur `nom` pour éviter l’affichage de `false`.

---

**Fin du document.**
