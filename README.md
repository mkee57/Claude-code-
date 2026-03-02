# 🏠 Système de Prospection Automatisé - Débarras

> **Workflow N8N complet pour générer et convertir des clients pour votre activité de débarras / vide-maison**

---

## 🎯 Stratégie de Prospection

Les meilleures sources de leads pour le débarras, classées par taux de conversion :

| Source | Taux de conversion | Volume | Coût |
|--------|-------------------|--------|------|
| Notaires (successions) | ⭐⭐⭐⭐⭐ Très haute | Moyen | Faible |
| Formulaire site web | ⭐⭐⭐⭐⭐ Très haute | Faible | Moyen |
| Agences immobilières | ⭐⭐⭐⭐ Haute | Élevé | Faible |
| LeBonCoin (monitoring) | ⭐⭐⭐⭐ Haute | Élevé | Nul |
| EHPAD / Maisons retraite | ⭐⭐⭐⭐ Haute | Moyen | Faible |
| Commissaires-priseurs | ⭐⭐⭐⭐ Haute | Faible | Faible |
| Google Maps B2B | ⭐⭐⭐ Moyenne | Très élevé | Faible |

---

## 📁 Structure des Workflows

```
workflows/
├── 01_lead_generation_google_maps.json   → Génère leads B2B automatiquement
├── 02_leboncoin_monitoring.json          → Surveille les annonces 24h/24
├── 03_email_sequence_automatique.json    → Séquence email J+0, J+3, J+7
├── 04_sms_relance_appel.json            → SMS leads chauds + webhook site web
└── 05_reporting_hebdomadaire.json        → KPIs et rapport chaque vendredi
```

---

## 🔄 Vue d'ensemble du système

```
                    ┌─────────────────────────────────┐
                    │     SOURCES DE LEADS             │
                    └──────────────┬──────────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
    ┌─────▼──────┐         ┌───────▼──────┐        ┌───────▼──────┐
    │ Google Maps │         │  LeBonCoin   │        │  Site Web    │
    │  (Workflow  │         │  (Workflow   │        │  (Webhook    │
    │    01)      │         │    02)       │        │  Workflow 04)│
    └─────┬───────┘         └──────┬───────┘        └───────┬──────┘
          │                        │                        │
          └────────────────────────▼────────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │     GOOGLE SHEETS CRM        │
                    │  (Base de données leads)     │
                    └──────────────┬───────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   QUALIFICATION & SCORING    │
                    │   A-Chaud / B-Tiède / C-Froid│
                    └──────────────┬───────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
    ┌─────▼──────┐         ┌───────▼──────┐        ┌───────▼──────┐
    │  EMAIL      │         │  SMS Brevo   │        │  TELEGRAM    │
    │  Séquence   │         │  Leads chauds│        │  Alertes     │
    │  J0/J3/J7   │         │  (Workflow 4)│        │  temps réel  │
    └─────────────┘         └──────────────┘        └──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   RAPPORT HEBDO (Workflow 5) │
                    │   KPIs + Taux de conversion  │
                    └─────────────────────────────┘
```

---

## ⚙️ Installation et Configuration

### Prérequis
- N8N (self-hosted ou cloud)
- Compte Google (Sheets + Maps API)
- Bot Telegram
- Compte Brevo (ex-Sendinblue) pour les SMS
- Serveur SMTP (Gmail, OVH, etc.)

### Étape 1 : Configurer Google Sheets

Créez un Google Sheets avec les onglets suivants :

**Onglet "Leads"** - Colonnes requises :
```
Nom | Email | Téléphone | Adresse | Site Web | Note Google | Nb Avis
Score | Qualification | Statut | Date Création | Date Dernier Contact
Prochaine Action | Date Prochaine Action | Source | Ville | Message
```

**Onglet "Annonces_Prospects"** :
```
ID Annonce | Titre | Lieu | Prix | URL | Urgence | Type Lead | Source | Statut | Date | Aperçu
```

**Onglet "Activites"** :
```
Lead | Type | Tel | Date | Contenu | Statut
```

**Onglet "Leads_Sans_Contact"** :
```
Nom | Adresse | Site Web | Note Google | Action Requise | Date
```

### Étape 2 : Obtenir les clés API

#### Google Maps API
1. Aller sur [console.cloud.google.com](https://console.cloud.google.com)
2. Créer un projet → Activer "Places API"
3. Créer une clé API → Restreindre à Places API
4. Budget estimé : ~$50/mois pour 10.000 requêtes

#### Telegram Bot
1. Parler à `@BotFather` sur Telegram
2. `/newbot` → Suivre les instructions
3. Récupérer le token
4. Récupérer votre Chat ID via `@userinfobot`

#### Brevo (SMS)
1. Créer un compte sur [brevo.com](https://www.brevo.com)
2. Section API → Créer une clé API
3. Activer le module SMS (compte prépayé)
4. Coût SMS : ~0,07€/SMS en France

### Étape 3 : Importer les workflows dans N8N

1. Ouvrir N8N → **Workflows** → **Import from file**
2. Importer les 5 fichiers JSON dans l'ordre
3. Configurer les credentials pour chaque nœud

### Étape 4 : Variables à remplacer

Chercher et remplacer dans tous les workflows :

| Placeholder | Votre valeur |
|-------------|-------------|
| `VOTRE_GOOGLE_SHEET_ID` | ID de votre Google Sheet |
| `VOTRE_TELEGRAM_CHAT_ID` | Votre chat ID Telegram |
| `[Votre Prénom]` | Votre prénom |
| `[Votre Société]` | Nom de votre société |
| `[VOTRE SOCIÉTÉ DE DÉBARRAS]` | Nom complet société |
| `0X XX XX XX XX` | Votre numéro de téléphone |
| `contact@votre-debarras.fr` | Votre email professionnel |
| `www.votre-site.fr` | URL de votre site |

---

## 📊 Tableau de bord Google Sheets recommandé

Ajoutez ces formules dans un onglet "Dashboard" :

```
=COUNTIF(Leads!K:K,"nouveau")                    → Leads nouveaux
=COUNTIF(Leads!H:H,"A - Chaud")                  → Leads chauds
=COUNTIFS(Leads!K:K,"gagné")                     → Clients gagnés
=COUNTIF(Leads!K:K,"gagné")/COUNTA(Leads!A:A)   → Taux closing
```

---

## 💡 Conseils Pro pour le Débarras

### Les meilleurs moments pour contacter
- **Appels** : 10h-12h et 14h-17h (éviter 8h-9h et après 18h)
- **Emails** : Mardi et jeudi matin (meilleurs taux d'ouverture)
- **SMS** : 10h-12h uniquement

### Script téléphonique efficace
```
"Bonjour [Prénom], je suis [Votre Prénom] de [Société].
Je vous contacte car nous aidons les [agences immobilières /
notaires / particuliers] à vider rapidement les biens.

Est-ce que vous avez des biens à faire débarrasser
prochainement ?"

→ Si OUI : "Parfait ! Je peux passer faire un devis gratuit,
            vous êtes disponible cette semaine ?"

→ Si NON : "Je comprends. Est-ce que vous pensez avoir
            des besoins dans les 3 prochains mois ?"
```

### Argument prix gagnant
> "Sachez qu'on peut souvent **reprendre du mobilier de valeur**,
> ce qui peut **réduire ou annuler le coût** du débarras."

### Partenariats prioritaires à développer
1. **Notaires** : Proposer une commission de 3-5% sur les missions
2. **Agences immobilières** : Carte de partenaire, devis sous 2h
3. **EHPAD** : Contrat annuel, tarif préférentiel

---

## 🚀 Optimisations avancées

### Ajouter la recherche LinkedIn (Sales Navigator)
Connectez Phantombuster ou Waalaxy pour automatiser la prospection LinkedIn des professionnels (agences, notaires).

### Intégrer l'IA pour personnaliser les emails
Ajoutez un nœud OpenAI/Claude entre la récupération des leads et l'envoi d'email pour générer des messages ultra-personnalisés basés sur le profil du prospect.

### Enrichissement automatique des emails
Utilisez Hunter.io ou Dropcontact (nœuds N8N disponibles) pour trouver les emails professionnels à partir du nom et du domaine de l'entreprise.

---

## 📈 Résultats attendus

| Métrique | Mois 1 | Mois 3 | Mois 6 |
|----------|--------|--------|--------|
| Leads générés/semaine | 20-50 | 50-100 | 100-200 |
| Taux de contact | 30% | 45% | 60% |
| Taux de devis | 20% | 30% | 40% |
| Taux de closing | 15% | 25% | 35% |
| Clients/mois | 1-3 | 4-8 | 10-20 |

---

## ⚠️ Conformité RGPD

- Ajoutez toujours un lien de désinscription dans vos emails
- Conservez les données maximum 3 ans
- Pour les particuliers : obtenir le consentement explicite
- Pour les pros (B2B) : prospection commerciale autorisée par intérêt légitime
- Mentionnez votre traitement des données dans l'email de bienvenue

---

*Workflow créé le 02/03/2026 - Version 1.0*
