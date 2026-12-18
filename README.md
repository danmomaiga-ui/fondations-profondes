# Fondations profondes

Application de **dimensionnement des fondations profondes** d'un ouvrage par la
**méthode pressiométrique** (NF P 94-262). Fichier HTML unique, qui fonctionne
**hors ligne** dans un navigateur, sans installation ni connexion Internet.

© 2026 **Adama MAIGA** – Institut International d'Ingénierie de l'Eau et de
l'Environnement (2iE). Tous droits réservés (voir `LICENCE.txt`).

## Ce que fait l'application

En neuf étapes :

1. **Projet et pieu** — catégorie de pieu (tableau A.1), diamètre, matériau.
2. **Appuis et modèle de terrain** — cotes et couches de sol (pl*, EM, pf*, α, γ).
3. **Portance** — qs, kp, Rb, Rs, Rc, vérifications ELU/ELS, effet de groupe.
4. **Frottement négatif** — Combarieu, plan neutre.
5. **Interaction verticale et tassements** — raideurs (Frank et Zhao), groupe.
6. **Interaction horizontale** — lois de réaction, import de combinaisons (CSV).
7. **Dimensionnement structural** — béton armé (NF EN 1992, NF P 94-262) ou
   acier (NF EN 1993) ; diagramme d'interaction N-M interactif ; ancrage et
   recouvrement des armatures.
8. **Métré et devis** — quantités, devis estimatif (lignes modifiables,
   ajoutables ou exclues), graphiques, ratios, variante d'ancrage.
9. **Note de calcul** — en PDF ou en Word (.docx) modifiable : données, résultats,
   figures et plans de ferraillage A3.

L'application produit aussi les **plans de coffrage et de ferraillage** des pieux
(format A3, un plan par appui, nomenclature des armatures), imprimables ou
exportables en **DXF** (AutoCAD 2010, une présentation par appui, cotes réelles).

## Utilisation

**En ligne :** https://danmomaiga-ui.github.io/fondations-profondes/

L'application fonctionne dans un navigateur récent (Chrome, Edge). Le bouton
**« Exemple OA16 »** charge un cas complet. Les projets s'enregistrent et se
rechargent au format `.json`. Les calculs se font entièrement dans le navigateur
de chaque utilisateur ; aucune donnée n'est envoyée en ligne.

## Avertissement

Outil d'aide au dimensionnement : les résultats sont indicatifs et doivent être
vérifiés par un ingénieur, qui reste responsable des données et de la
conformité aux normes.

## Droits

Utilisation libre ; **copie, modification et redistribution interdites sans
l'accord écrit de l'auteur**. Voir `LICENCE.txt`.
