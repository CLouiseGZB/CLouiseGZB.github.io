# ✂️ Vitrine CLouise · Couture & customisation

> Une vitrine en ligne pour mes créations couture : pièces uniques à acheter, commandes sur mesure, et un espace d'administration pour tout gérer **depuis mon téléphone**.

🔗 **En ligne : [clouisegzb.github.io/vitrine](https://clouisegzb.github.io/vitrine/)**

---

## 🧵 Le projet

Je couds, je customise, et je vends mes pièces de temps en temps sur Vinted, où elles se mélangent à d'autres articles. Cette vitrine règle trois problèmes :

- **Montrer uniquement mes créations**, dans un univers visuel qui me ressemble.
- **Faire connaître l'offre sur mesure** (délais, tarifs, acompte) en plus des pièces déjà faites.
- **Mettre à jour le catalogue en deux minutes**, depuis mon téléphone, juste après avoir pris les photos.

Les achats passent toujours par Vinted (paiement sécurisé, confiance des acheteuses), mais la cliente arrive d'abord sur ma page, pas sur un profil rempli de vêtements d'occasion.

## ✨ Fonctionnalités

**Côté visiteuse**
- Grille de créations avec prix, taille et statut (disponible / vendue)
- Fiche produit au clic : photos en carrousel, taille, mesures à plat, matière, entretien
- Carrousel tactile (glisser, flèches, indicateurs) sur les cartes et dans la fiche
- Tri automatique : pièces disponibles d'abord, de la plus aimée sur Vinted à la moins aimée, pièces vendues à la fin
- Une pièce vendue reste visible et renvoie vers le **sur-mesure** au lieu d'être une impasse
- Section sur-mesure : déroulé, délais, tarif de départ, acompte si je fournis le tissu
- Bouton de commande qui ouvre directement les DM Instagram
- Thème clair et sombre : automatique selon l'appareil, avec un interrupteur soleil / lune (choix mémorisé), accessible au clavier

**Côté administration** (`admin.html`)
- Formulaire mobile : photos depuis l'appareil ou la galerie, nom, prix, taille, mesures, matière, entretien, lien Vinted
- Photos **redimensionnées et compressées dans le navigateur** avant l'envoi (1 200 px max, JPEG)
- Changer le nombre de favoris, marquer une pièce vendue ou la supprimer en un tap
- Aucun serveur, aucune base de données : tout est écrit directement dans ce dépôt

## 🎨 Direction artistique

La vitrine reprend les codes de mon [portfolio](https://clouisegzb.github.io) : l'interface de l'Animus du menu d'*Assassin's Creed II* (gris clair, panneaux translucides, violet `#53216A`, quadrillage, menus en majuscules, effet glitch sur le titre). Pour la rendre plus mode, j'y ai ajouté des **surpiqûres en pointillés** autour des photos et sous les titres, comme une couture sur le tissu.

## 🗂️ Structure

```
vitrine/
├── index.html      # La vitrine publique (HTML + CSS + JS, un seul fichier)
├── pieces.json     # Le catalogue : une entrée par création
├── admin.html      # L'espace d'administration mobile
├── images/         # Photos des pièces (créé automatiquement par l'admin)
└── README.md
```

## ⚙️ Comment ça marche

```mermaid
flowchart LR
    A[📱 admin.html<br/>formulaire + photos] -->|API GitHub<br/>jeton personnel| B[(Dépôt GitHub<br/>pieces.json + images/)]
    B -->|build automatique| C[GitHub Pages]
    C --> D[🖥️ index.html<br/>lit pieces.json]
```

1. Depuis le téléphone, `admin.html` réduit les photos, puis les envoie dans `vitrine/images/` via l'**API Contents de GitHub**.
2. Elle met ensuite à jour `pieces.json`. Le fichier est relu juste avant chaque écriture, pour ne jamais écraser une modification récente.
3. GitHub Pages republie le site en une à deux minutes.
4. `index.html` charge `pieces.json` et construit la grille.

Le site reste **100 % statique** : pas de backend à héberger, pas de coût, et un historique Git complet de chaque modification du catalogue.

## 🚀 Mise en route

### 1. Publier la vitrine
Placer le dossier `vitrine/` à la racine du dépôt `CLouiseGZB.github.io` (sans toucher à l'`index.html` du portfolio). GitHub Pages le sert à l'adresse `/vitrine/`.

### 2. Créer un jeton d'accès (une seule fois)
Sur GitHub : **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**

| Réglage | Valeur |
|---|---|
| Resource owner | mon compte |
| Expiration | 90 jours |
| Repository access | *Only select repositories* → `CLouiseGZB.github.io` |
| Repository permissions | **Contents : Read and write** (Metadata passe en lecture seule automatiquement) |

### 3. Configurer l'admin
Ouvrir `/vitrine/admin.html`, déplier **Réglages GitHub**, coller le jeton et vérifier les trois autres champs :

| Champ | Valeur |
|---|---|
| Compte | `CLouiseGZB` |
| Dépôt | `CLouiseGZB.github.io` |
| Dossier de la vitrine | `vitrine` |

Le jeton est stocké **uniquement dans le `localStorage` du navigateur** de l'appareil utilisé.

### 4. Ajouter une pièce
Photos → infos → **Ajouter à la vitrine**. La pièce apparaît sur le site après le prochain déploiement.

## 🔐 Sécurité

- Le jeton ne figure **jamais** dans le code ni dans le dépôt.
- Il est limité à un seul dépôt et expire automatiquement.
- Il ne se partage pas : ni en message, ni en capture d'écran. S'il fuit, le révoquer sur GitHub et en générer un nouveau.
- `admin.html` est publique techniquement, mais inutilisable sans jeton ; elle est marquée `noindex`.

## 🧩 Format d'une pièce

```json
{
  "id": "sac-baguette-tartan-mxjjw8xw",
  "nom": "Sac baguette tartan",
  "prix": "25 €",
  "statut": "disponible",
  "favoris": 5,
  "taille": "",
  "mesures": "",
  "matiere": "Polyviscose",
  "entretien": "Lavage à 30 °C, repassage sur l'envers",
  "photos": ["images/sac-baguette-tartan-mxjjw8xw-1.jpg"],
  "vinted": "https://www.vinted.fr/items/…"
}
```

`statut` vaut `"disponible"` ou `"vendue"`. Les champs vides sont simplement masqués sur la fiche.

## 🛠️ Personnalisation

| Je veux changer… | Où |
|---|---|
| Mon compte Instagram (liens DM) | constante `INSTAGRAM` dans `index.html` |
| Les couleurs, le thème sombre | variables CSS `:root` en haut de `index.html` |
| Délais, tarif et acompte du sur-mesure | section « Sur mesure » dans `index.html` |
| La taille max des photos | fonction `reduire()` dans `admin.html` (1 200 px, qualité 0,82) |

## 🧠 Choix techniques

- **HTML, CSS et JavaScript natifs**, sans framework ni étape de build : un site qui ne casse pas et qui se déploie d'un simple `push`.
- **`<dialog>` natif** pour la fiche produit (focus, fermeture à `Échap`, accessibilité gérés par le navigateur).
- **`scroll-snap`** pour le carrousel : fluide et tactile sans bibliothèque.
- **`pieces.json` comme base de données** : lisible, versionné, modifiable à la main en cas de besoin.
- **Favoris Vinted saisis à la main** : Vinted n'offre pas d'API publique, et la lecture automatique de leurs pages serait fragile et contraire à leurs conditions. Le nombre sert uniquement au tri et n'est jamais affiché.

## 🩹 Dépannage

| Symptôme | Cause probable |
|---|---|
| `Resource not accessible by personal access token` | Le jeton n'a pas la permission **Contents : Read and write**, ou le dépôt n'est pas sélectionné |
| La pièce est ajoutée mais n'apparaît pas sur le site | Le champ « Dossier de la vitrine » n'est pas `vitrine`, ou le déploiement GitHub Pages n'est pas terminé |
| Les photos ne s'affichent pas dans l'admin | Même cause : les images sont dans un autre dossier que celui lu par la page |
| Rien ne s'affiche en ouvrant `index.html` en local | `fetch` est bloqué en `file://` : utiliser Live Server ou tester en ligne |
| Ancienne version visible après une mise à jour | Cache du navigateur : rechargement forcé ou navigation privée |

## 🔭 Pistes d'évolution

- [ ] Modifier tous les champs d'une pièce depuis l'admin (pas seulement favoris et statut)
- [ ] Réordonner les pièces à la main
- [ ] Filtres par catégorie ou par taille
- [ ] Page de demande de sur-mesure avec formulaire
- [ ] Bouton « Partager cette pièce »

## 👩‍💻 Autrice

**Louisiane** (CLouise), créatrice couture et développeuse web en formation.
Portfolio : [clouisegzb.github.io](https://clouisegzb.github.io) · Instagram : [@clouisegzb](https://www.instagram.com/clouisegzb/)

---

*Toutes les créations et photos présentées sur ce site sont ma propriété et ne peuvent pas être réutilisées sans mon accord.*
