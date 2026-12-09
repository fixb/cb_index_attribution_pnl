# CB Index PnL Attribution

Outil d'attribution de performance pour le FTSE Convertible Bond Index (fichiers quotidiens `AAAAMMJJ_UCBINDEXxxxx.xls`), en une seule page HTML sans serveur : ouvrir `index.html` dans un navigateur.

## Modes

- **Attribution journalière** : deux fichiers (T₀, T₁), un fichier annexe optionnel de l'index broad pour pricer les obligations sortantes les jours de rebalancement, saisie facultative de la performance réelle pour la réconciliation.
- **Récap mensuel** : tous les fichiers du mois (index principal + fichiers broad annexes). Chaînage géométrique des journées avec lissage de Carino, tableaux par secteur / région / émetteur, top-bottom, détail par obligation et par CB, exports Excel et CSV.

## Jambes d'attribution

Toutes les contributions sont en rendement (% du prix CB en T₀) pondéré par le poids T₀, affichées en bps.

| Jambe | Formule |
|---|---|
| Equity / Delta | (Delta/100) × Parité₀ × (ΔParité/Parité) / CB₀ (repli sur ΔEq/Eq si la parité manque) |
| Gamma | ½ × Gamma × Parité₀ × (ΔParité/Parité)² / CB₀ |
| Crédit | Rho(10bp) × ΔSpread/10 / CB₀ |
| Vega | Vega × ΔVol implicite / CB₀ |
| Taux | −D_CB × Δr avec D_CB = Duration × (1 − Δ) × min(1, Plancher/CB₀) (défaut) ; variantes −Duration × Δr (duration brute) ou Rho(10bp) × Δr/10 / CB₀ ; HKD sans niveau → Δ USD (peg) ; Δr (bp) par devise saisi ou déduit d'un tableau de niveaux collé depuis Excel (interpolation linéaire entre les dates du tableau) |
| Carry | Coupon × jours calendaires / 365 / CB₀ |
| FX | Change devise → devise index, déduit par devise de la médiane des ratios ΔMarket Cap USD / ΔPrix |
| Résiduel | Rendement total − Σ jambes (theta, convexité, termes croisés) |

Le détail des conventions est dans la section « Méthodologie de calcul » en bas de la page.

## Stratégie d'arbitrage (long CB / short action)

Section affichée sous les résultats des deux modes : chaque CB de l'index est détenue avec une vente à découvert de l'action, recalibrée chaque jour sur le delta T₀. Rendement en % du prix CB T₀, mêmes pondérations que l'index ; en mensuel, chaînage Carino propre à la stratégie. Onglets par secteur, région, émetteur et détail ; feuilles « Arbitrage » et « Arbitrage Détail » dans les exports Excel.

| Jambe | Formule |
|---|---|
| Part vendue à découvert q | h × (Delta/100) × Parité₀ / CB₀, h = ratio de couverture (100 % = delta neutre) |
| Couverture delta | −q × ΔAction/Action (repli sur ΔParité/Parité) |
| Dividendes | −q × rendement du dividende × jours/365 |
| Emprunt du titre | −q × coût d'emprunt × jours/365 |
| Rémunération du short | +q × (taux sans risque − décote) × jours/365 |
| Levier L | Exposition longue en multiple de la NAV : toutes les jambes × L (rendement en % de la NAV) ; brut L × (1 + q), net L × (1 − q) |
| Financement | −L × f × (taux sans risque + spread) × jours/365 ; f = 100 % (CB financée en totalité, défaut) ou (L − 1)/L (part empruntée seulement) |
| Gamma, Vega, Carry, Crédit, Taux, FX | Repris de l'attribution de l'index ; change couvert par défaut (rendement en devise locale), taux et crédit neutralisables |

Paramètres par défaut : levier ×1, couverture 100 %, dividende 0 %, emprunt 0,35 %, décote 25 bp, spread de financement 50 bp. Ils sont surchargeables par ISIN ou MACE ID (tableau collé depuis Excel : ISIN, Div, Emprunt, Couverture). Taux sans risque lus dans le tableau de niveaux de la section Taux.

## Tests

Tests fonctionnels en Chromium headless (Playwright) : génération de fichiers UCBINDEX synthétiques, vérification des formules de chaque jambe, de l'identité Σ jambes = rendement total, du chaînage Carino, des exports et de l'interface.

```
cd tests
npm install
npx playwright install chromium   # une seule fois
npm test
```
