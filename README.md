<p align="center">
  <img src="assets/banner.png" alt="Black Box" width="100%">
</p>

<h1 align="center">Black Box</h1>
<p align="center">
  <b>L'application de commande B2B pour un grossiste et ses clients</b><br>
  Épiceries et supérettes commandent depuis leur téléphone ; le grossiste gère stock, bons, livraisons et crédit au même endroit.<br>
  <i>A B2B ordering app for a wholesaler and the shops he supplies.</i>
</p>

<p align="center">
  <a href="https://github.com/yasxer/blackbox-app/releases/latest/download/BlackBox.apk"><b>⬇️ Télécharger l'APK (Android)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/yasxer/blackbox-app/releases/latest/download/BlackBox-Demo.apk">Version démo (sans compte)</a>
</p>

---

## Télécharger

<table>
<tr>
<td width="260" align="center">
  <img src="assets/qr-android.png" width="220" alt="QR code de téléchargement"><br>
  <sub>Scannez avec un téléphone Android</sub>
</td>
<td>

- **[BlackBox.apk](https://github.com/yasxer/blackbox-app/releases/latest/download/BlackBox.apk)** : l'application pour les clients du grossiste (compte validé par le grossiste).
- **[BlackBox-Demo.apk](https://github.com/yasxer/blackbox-app/releases/latest/download/BlackBox-Demo.apk)** : version démo avec des données d'exemple. Deux boutons pour entrer comme *grossiste* ou comme *client*, rien n'est enregistré.
- Si le téléphone le demande, autorisez l'installation depuis cette source.
- Affiche à imprimer avec le QR code : [affiche-telechargement.pdf](assets/affiche-telechargement.pdf)

Le lien du QR code mène toujours à la **dernière version** : il ne change pas avec les mises à jour.

</td>
</tr>
</table>

## Ce que fait l'application

### Côté client (épicerie, supérette)
- Inscription avec numéro de téléphone et position GPS de la boutique, compte validé par le grossiste
- Catalogue par catégories, recherche, fiches produits avec photos, quantité minimum
- Panier animé, commande en un geste, « Commander à nouveau »
- Suivi des commandes (en attente, confirmée, livrée) avec notifications sur le téléphone
- **Mon crédit** : bons, versements et reste à payer
- Bon de livraison en PDF (partage WhatsApp, impression)

### Côté grossiste
- **Tableau de bord** : chiffre d'affaires, bénéfice, commandes à confirmer et à livrer
- **Stock** : produits, catégories, prix d'achat et de vente, entrées de stock (bons d'achat)
- **Commandes** : confirmer, livrer, modifier un bon confirmé (le stock suit), itinéraire Google Maps vers le client
- **Commande qui dépasse le stock** : alerte avec deux choix, livrer ce qu'il y a ou ajouter du stock
- **Clients** : validation des nouveaux comptes, crédit de chaque client, versements, bons écrits par le grossiste, nouveau mot de passe envoyé sur WhatsApp
- Notifications : nouvelle commande (avec son), commande annulée, nouveau client

### Partout
- 3 langues : **français, العربية (de droite à gauche), English**
- Mode sombre automatique
- Mises à jour en direct (temps réel) et notifications push, même application fermée

## Captures d'écran

**Client**

<p>
  <img src="screenshots/02_home.png" width="24%">
  <img src="screenshots/03_category.png" width="24%">
  <img src="screenshots/04_product.png" width="24%">
  <img src="screenshots/05_added.png" width="24%">
</p>
<p>
  <img src="screenshots/06_cart.png" width="24%">
  <img src="screenshots/07_sent.png" width="24%">
  <img src="screenshots/09_order.png" width="24%">
  <img src="screenshots/10_credit.png" width="24%">
</p>

**Grossiste**

<p>
  <img src="screenshots/12_dashboard_alert.png" width="24%">
  <img src="screenshots/13_stock.png" width="24%">
  <img src="screenshots/14_seller_orders.png" width="24%">
  <img src="screenshots/15_seller_order.png" width="24%">
</p>
<p>
  <img src="screenshots/16_clients.png" width="24%">
  <img src="screenshots/17_client.png" width="24%">
  <img src="screenshots/11_account.png" width="24%">
  <img src="screenshots/01_login.png" width="24%">
</p>

**Mode sombre et arabe**

<p>
  <img src="screenshots/18_dark_dashboard.png" width="24%">
  <img src="screenshots/20_dark_clients.png" width="24%">
  <img src="screenshots/19_arabic_dashboard.png" width="24%">
  <img src="screenshots/08_orders.png" width="24%">
</p>

## Technique

| | |
|---|---|
| Application | **Flutter** (Android et iOS), Riverpod, animations sur mesure |
| Données | **Supabase** : PostgreSQL, Row Level Security, fonctions SQL pour toutes les règles métier (stock, crédit, statuts) |
| Temps réel | Supabase Realtime |
| Notifications | **Firebase Cloud Messaging**, envoyées par une Edge Function déclenchée par la base |
| Photos | **Cloudflare R2** (URL d'envoi signées par une Edge Function, clés jamais dans l'application) |
| Sauvegarde | Copie de la base chaque nuit avec GitHub Actions |
| Qualité | Tests de la base (règles, droits, stock, crédit) et tests de l'application |

Le code source est privé. Ce dépôt sert à présenter l'application et à la télécharger.

---

<p align="center">Réalisé par <a href="https://github.com/yasxer">@yasxer</a></p>
