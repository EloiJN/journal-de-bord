# Protéger la branche main
## Créer une règle de protection
Depuis l'interface GitHub du dépôt
* Ouvrir **Setting**
* Dans le menu latéral, accéder à **Rulesets**
* Cliquer sur **News ruleset**
* Sélectionne **New branch ruleset**
## Configurer la règle

| Paramètre | Valeur |
| --------- | ------ |
| Ruleset name | Protect main |
| Enforcement status | Active |
| Bypass list | Laisser vide |
| Target branches | Add target -> Include by pattern |
| Branch naming pattern | main |

La **Bypass list** permet à certain utilisateur de contourner les règles. La laisser vide permet de soumettre également les administrateurs aux protection.

## Selection des protections
Voici la configuration que je recommande pour un projet collaboratif.

* [x] Restrict deletions\
 _Interdire la suppression de main_
 * [x] Require a pull request before merging\
 _Interdire les push directs et imposer une pull request_\
 Required approval
    * [x] Dismiss stale pull request approvals when new commits are pushed\
    _Une modification du code après validation nécessite une nouvelle approbation_
    * [x] Require conversation resolution before merging\
    _Les discussions de revue de code doivent être résolue avant la fusion_
* [x] Block force pushes\
_Empêcher la réecriture forcée de l'historique de main_
* [] Require status check to pass\
_A activer lorsque les tests automatisés seront configurés_
* [] Restrict updates\
_Laisse désactivé pour ne pas bloquer les fusions ordinaires_
## Vérification que la protection fonctionne

| Jeu d'essai | Résultat attendu |
| ----------- | ---------------- |
| Push direct sur main | Refusé |
| Force push sur main | Refusé |
| Suppression de main | Refusée |
| Push sur une branch feature | Autorisé |
| Fusion sans approbation (équipe) | Refusée |
| Fusion après approbation et résolution des discussions | Autorisée |

Attention pour les comptes GitHub free les protections des branches sont disponible que pour les dépôt publics. Pour les dépôt privés un abonement GitHub est nécesaire.