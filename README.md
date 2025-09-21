#Ride-Insight: Analyse et Prédiction dans le Ride Hailing

##Objectif du projet
L’objectif de ce projet est d’**analyser et prédire les comportements dans l’industrie du ride hailing** à l’aide de données ouvertes.  
Nous nous sommes concentrés sur :  
- L’exploration des tendances du marché et des défis réglementaires.  
- La création de nouvelles variables et la construction de KPI pertinents.  
- La modélisation et la prédiction des tarifs de trajets à l’aide du machine learning.  



##Données
- Données **open data** sur le secteur du ride hailing.  
- Variables principales : `trip_status`, `trip_distance`, `driver2rider_distance`, `used_discount`, `trip_fee`, etc.  
- Enrichissement des données avec de nouvelles variables (taux d’annulation, taux de complétion, temps d’acceptation, etc.).  



##Analyses et visualisations
- **Distribution des prix des trajets** : majorité concentrée entre 300 et 599 USD.  
- **Distribution des distances** : la plupart des trajets sont courts (200-399 mètres).  
- **Utilisation des réductions** : seulement 31% des trajets bénéficient d’un discount.  
- **Période de la journée** : forte demande le matin (45.7%) et l’après-midi (43.7%).  
- **Répartition géographique** : 96.5% des trajets sont intra-urbains.  
- **Annulations** : la raison la plus fréquente est "UNDEFINED".  



##Méthodologie
### 1. Préparation des données
- Sélection des variables pertinentes.  
- Transformation de `trip_status` en variable binaire (FINISHED = 1, NOT_FINISHED = 0).  
- Nettoyage et suppression des outliers.  
- Normalisation des distances avec **MinMaxScaler**.  

### 2. KPI construits
- **Acceptance Time** = `started_time - accepted_time`  
- **Cancellation Rate** = proportion de `NOT_FINISHED`  
- **Completion Rate** = proportion de `FINISHED` avec date d’acceptation  
- **Average Trip Distance** = moyenne des distances par chauffeur  
- **Total Trip Distance** = somme des distances par chauffeur  

### 3. Modélisation
- Modèle principal : **XGBoost Regressor** pour prédire `trip_fee`.  
- Workflow : sélection → prétraitement → normalisation → entraînement → prédiction.  
- Corrélations principales :  
  - `trip_distance` ↔ `driver2rider_distance` (corrélation ≈ 0.99)  
  - `trip_fee` corrélé positivement avec la distance (≈ 0.95).  



##Résultats
- Forte dépendance entre le prix des trajets et la distance parcourue.  
- Le modèle **XGBoost** s’est montré performant pour prédire les tarifs, avec un bon ajustement aux données.  
- Identification des comportements d’annulation selon les classes de raisons et les prix moyens associés.  

