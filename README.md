<div align="center">

# Axepta BNP Paribas KVP 1.0 – Module de paiement PrestaShop 1.7.7 à 9

![PHP](https://img.shields.io/badge/PHP-7.1%20%E2%86%92%208.5-blue)
![PrestaShop](https://img.shields.io/badge/PrestaShop-1.7.7%20%E2%86%92%209.x-orange)
![API](https://img.shields.io/badge/API%20Axepta-KVP%201.0-lightgrey)
[![Release](https://img.shields.io/github/v/release/AxeptaBNPParibas/AxeptaKVP-Prestashop177-plugin)](https://github.com/AxeptaBNPParibas/AxeptaKVP-Prestashop177-plugin/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/AxeptaBNPParibas/AxeptaKVP-Prestashop177-plugin/total)](https://github.com/AxeptaBNPParibas/AxeptaKVP-Prestashop177-plugin/releases)

</div>

> [!NOTE]
> Ce module utilise l'**API Axepta KVP 1.0** (page de paiement `paymentpage.axepta.bnpparibas`). Pour l'API **REST 2.0**, voir les modules [AxeptaOnline](https://github.com/AxeptaBNPParibas).

## Présentation

Le module Axepta BNP Paribas pour PrestaShop permet d'accepter des paiements sécurisés via Axepta BNP Paribas, avec l'API KVP 1.0.

**Version actuelle : 1.9.0**

> [!IMPORTANT]
> Les trois modules PrestaShop KVP portent le même nom technique (`axepta`). Installez celui qui correspond à la version de votre boutique : chaque module refuse de s'installer en dehors de sa plage.

| Version de PrestaShop | Module à installer |
|---|---|
| 1.6.x | [AxeptaKVP-Prestashop16-plugin](https://github.com/AxeptaBNPParibas/AxeptaKVP-Prestashop16-plugin) |
| 1.7.0 à 1.7.6.x | [AxeptaKVP-Prestashop17-plugin](https://github.com/AxeptaBNPParibas/AxeptaKVP-Prestashop17-plugin) |
| 1.7.7 à 9.x | [AxeptaKVP-Prestashop177-plugin](https://github.com/AxeptaBNPParibas/AxeptaKVP-Prestashop177-plugin) |

## Compatibilité

| | Minimum | Maximum |
|---|---|---|
| PrestaShop | 1.7.7 | 9.x |
| PHP | 7.1 | 8.5 |

PrestaShop **1.7.7** à **9.x**. La version de PHP utilisable dépend aussi de celle que supporte votre version de PrestaShop.

## 💳 Moyens de paiement

À activer par compte, selon le contrat souscrit :

- **Cartes** : CB, Visa, Mastercard, American Express
- **Portefeuilles et paiements alternatifs** : PayPal, Alipay, WeChat Pay, UnionPay, Paysafecard
- **Virements et banques en ligne** : Sofort, iDEAL, Bancontact, EPS, Przelewy24, MyBank, TrustPay, Multibanco, Zimpler, MyClear FPX, RHB Bank, eNets, POLi, Boleto Bancário, Finnish eBanking
- **Prélèvement** SEPA
- **Paiement en plusieurs fois** : Cetelem 3X, 4X et Presto

## ✨ Fonctionnalités

- **Comptes marchands par pays et par devise** : la boutique propose le compte qui correspond au pays et à la devise du client. Chaque compte a ses propres moyens de paiement et son mode test.
- **Affichage** : redirection vers la page de paiement Axepta, ou page intégrée à la boutique (iFrame).
- **Capture** : automatique, ou différée d'un délai défini.
- **Paiement en un clic** : enregistrement de la carte (CB, Visa, Mastercard, Amex) pour les paiements suivants, à la demande du client.
- **Abonnements** : paiements récurrents par carte ou PayPal, déclenchés par tâche planifiée ; le client gère ses abonnements depuis son compte.
- **Remboursements** totaux ou partiels, et annulation d'une autorisation non capturée, depuis l'administration.
- **3-D Secure 2**, avec exemption possible sous un montant défini.
- **Notifications serveur** : signature HMAC vérifiée ; la commande est mise à jour même si le client ne revient pas sur la boutique.
- **Historique des transactions Axepta** sur chaque commande.
- **Journaux de debug** activables et téléchargeables depuis l'administration.

## 🆕 Nouveautés de la version 1.9.0

- Plus de clé d'activation : vous activez vous-même les moyens de paiement souscrits auprès de votre conseiller. Une fenêtre vous le rappelle à chaque activation.
- Devise du compte choisie dans une liste.
- Corrections de sécurité, de compatibilité PHP et d'affichage : voir le `CHANGELOG.md` du module.

## 📦 Installation

1. Téléchargez le zip de la [dernière version](https://github.com/AxeptaBNPParibas/AxeptaKVP-Prestashop177-plugin/releases/latest).
2. Dans l'administration PrestaShop : **Modules → Gestionnaire de modules → Installer un module**, puis sélectionnez le zip.
3. Ouvrez la configuration du module **Axepta** et renseignez vos comptes marchands.

## 🛟 Support

📧 France : [assistance.ecommerce@bnpparibas.com](mailto:assistance.ecommerce@bnpparibas.com)

📧 Benelux : [support@axepta.be](mailto:support@axepta.be)
