# FlotteBus

## Contexte 
Des agences de voyage relient Ngaoundéré, Garoua, Maroua et Yaoundé. Chaque car envoie sa position toutes les 10 secondes ; les voyageurs veulent savoir où est leur car.

## Fonctionnalités
- F1 Simulateur de 200 cars sur des trajets réalistes.
- F2 Historique des positions dans Cassandra, partitionné par car et par jour.
- F3 Position courante dans Redis (GEOADD) et cars proches d’une gare (GEOSEARCH).
- F4 Réservation de siège sans double attribution.
- F5 Estimation de l’heure d’arrivée.

## Requêtes minimales
- Q1 trajet d’un car un jour donné ;
- Q2 dernière position d’un car ;
- Q3 cars à moins de 20 km d’une gare ;
- Q4 sièges libres d’un départ ;
- Q5 retards d’une ligne.

## Distribution et cohérence 
- Cluster Cassandra à 3 nœuds, RF = 3 ; 
- Arrêter un nœud et comparer ONE, QUORUM et ALL (succès, latence) ; 
- Observer le hinted handoff au retour du nœud.

## Concurrence 
Deux voyageurs réservent le même siège : INSERT … IF NOT EXISTS.

## Analytique
- Vitesse moyenne par tronçon, 
- Retard moyen par ligne et par jour,
- Taux de remplissage.

## Volume 
- 200 cars,
- 5 millions de positions.
