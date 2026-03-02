# Template Google Sheets CRM Débarras

## Structure des onglets

### Onglet 1 : `Leads` (Principal)

| Colonne | Type | Description |
|---------|------|-------------|
| Nom | Texte | Nom du prospect / entreprise |
| Email | Email | Adresse email |
| Téléphone | Texte | Numéro (format: 0X XX XX XX XX) |
| Adresse | Texte | Adresse complète |
| Site Web | URL | Site web du prospect |
| Note Google | Nombre | Note Google Maps (1-5) |
| Nb Avis | Nombre | Nombre d'avis Google |
| Score | Nombre | Score de qualification (0-10) |
| Qualification | Liste | A - Chaud / B - Tiède / C - Froid |
| Statut | Liste | nouveau / email_j0_envoyé / email_j3_envoyé / email_j7_envoyé / contacté / devis_envoyé / gagné / perdu |
| Date Création | Date | Date d'ajout dans le CRM |
| Date Dernier Contact | Date | Dernière interaction |
| Prochaine Action | Texte | Description de l'action |
| Date Prochaine Action | Date | Quand effectuer l'action |
| Source | Liste | google_maps / leboncoin / site_web / référence / réseaux_sociaux |
| Ville | Texte | Ville du prospect |
| Message | Texte long | Message reçu (pour leads site web) |
| Notes Commerciales | Texte long | Vos notes internes |

### Onglet 2 : `Annonces_Prospects` (LeBonCoin)

| Colonne | Type | Description |
|---------|------|-------------|
| ID Annonce | Texte | Identifiant unique LeBonCoin |
| Titre | Texte | Titre de l'annonce |
| Lieu | Texte | Localisation |
| Prix | Texte | Prix demandé |
| URL | URL | Lien vers l'annonce |
| Urgence | Liste | très haute / haute / moyenne |
| Type Lead | Texte | succession / déménagement / besoin_direct |
| Source | Texte | leboncoin |
| Statut | Liste | nouveau / contacté / fermé |
| Date | Date | Date de l'annonce |
| Aperçu | Texte | Début de la description |

### Onglet 3 : `Activites` (Journal)

| Colonne | Type | Description |
|---------|------|-------------|
| Lead | Texte | Nom du prospect |
| Type | Liste | email / SMS / appel / devis / visite |
| Tel | Texte | Numéro de téléphone utilisé |
| Date | DateTime | Date et heure de l'activité |
| Contenu | Texte | Contenu du message/résumé appel |
| Statut | Texte | envoyé / reçu / sans réponse |

### Onglet 4 : `Dashboard` (Formules automatiques)

```excel
=COUNTIF(Leads!K:K,"nouveau")                           Leads nouveaux
=COUNTIF(Leads!I:I,"A - Chaud")                         Leads chauds
=COUNTIF(Leads!K:K,"contacté")                          Leads contactés
=COUNTIF(Leads!K:K,"devis_envoyé")                      Devis envoyés
=COUNTIF(Leads!K:K,"gagné")                             Clients gagnés
=IFERROR(COUNTIF(Leads!K:K,"gagné")/COUNTA(Leads!A2:A),"0%")  Taux closing

Par source:
=COUNTIF(Leads!P:P,"google_maps")
=COUNTIF(Leads!P:P,"leboncoin")
=COUNTIF(Leads!P:P,"site_web")
```

### Onglet 5 : `Leads_Sans_Contact`

Pour les prospects trouvés sans email ni téléphone, à traiter manuellement.

---

## Valeurs de liste autorisées (pour validation)

### Statut :
- `nouveau`
- `email_j0_envoyé`
- `email_j3_envoyé`
- `email_j7_envoyé`
- `sms_envoyé`
- `contacté`
- `devis_demandé`
- `devis_envoyé`
- `négociation`
- `gagné`
- `perdu`
- `sans_suite`

### Qualification :
- `A - Chaud`
- `B - Tiède`
- `C - Froid`

### Source :
- `google_maps`
- `leboncoin`
- `site_web`
- `référence`
- `réseaux_sociaux`
- `bouche_à_oreille`
- `annonce_presse`
