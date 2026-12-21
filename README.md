# ☀️ Comparateur Photovoltaïque

Application locale (un seul dossier, sans installation, sans serveur) pour analyser et comparer les propositions d'installateurs photovoltaïques.

## Utilisation

1. Ouvrir `index.html` dans un navigateur (double-clic suffit).
2. Les données sont enregistrées automatiquement dans le navigateur (localStorage).
3. Onglets :
   - **Mon profil** : votre maison (pré-remplie) et le dimensionnement recommandé.
   - **Propositions** : un formulaire par installateur. Les champs vides avec question associée génèrent automatiquement la liste des informations manquantes + un mail de demande copiable.
   - **Comparatif & scores** : classement pondéré (prix 30, matériel 25, garanties 20, évolutivité 15, installation 10), €/Wc, production estimée, retour sur investissement, drapeaux rouges (sous-traitance, garanties faibles, batterie chère, onduleur sous-dimensionné…).
   - **Questions à poser** : grille identique de 29 questions à cocher pour chaque installateur.
   - **Stratégie batterie** : règles pour un ajout dans 2-3 ans sans payer deux fois.
   - **Paramètres** : hypothèses (productivité, tarifs, prime, pondérations) + export/import JSON, impression PDF.

## Hypothèses par défaut (à ajuster)

| Paramètre | Valeur | Commentaire |
|---|---|---|
| Productivité | 1 200 kWh/kWc/an | Finistère (plage réaliste 1 150 – 1 250), plein sud, pente 40° |
| Prix électricité | 0,28 €/kWh TTC | Tarif réel constaté sur la facture (Clohars-Carnoët) |
| Rachat du surplus | 0,011 €/kWh | Tarif EDF OA unifié ≤ 100 kWc (EDF + Hello Watt, déc. 2026), indexé 2 %/an sur 20 ans, max 1,6 c€/kWh |
| Consommation annuelle | 4 000 kWh (réel 3 970 kWh / 1 086 €) | Valeur par défaut du profil |
| Prime autoconsommation | 0 €/kWc | SUPPRIMÉE par l'arrêté S21 du 1er juin 2026 (sauf DCR déposées avant le 5 juin 2026) |
| Autoconsommation sans batterie | 30 % | 2 personnes + PAC (à recaler sur les relevés Linky) |
| Autoconsommation avec batterie | 60 % | Batterie ~5 kWh |

## Conçu pour

- Maison 2022 · 140 m² · plein sud · pente 40°
- Pompe à chaleur (chauffage + eau chaude) · 2 occupants · sans VE ni piscine
- Batterie prévue plus tard → système évolutif exigé, pose sans sous-traitance
- Devis comparés : Adekwatt, Artyseo, Sunology, Hellio, EDF (en attente)
