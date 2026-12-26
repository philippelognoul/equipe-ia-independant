---
name: relance-des-factures
description: Dresse l’état des factures échues à partir du registre et du dernier relevé bancaire, et prépare en brouillon la relance du palier atteint. À employer sur demande de préparer les relances.
---

# Relance des factures

## Réglages

- Registre des factures : [emplacement]
- Relevés bancaires : [dossier]
- Messages envoyés : dossier des messages envoyés de [adresse]
- Lettres types : [emplacement]
- Calendrier : rappel courtois à [nombre] jours de l’échéance, rappel ferme à [nombre] jours, mise en demeure à [nombre] jours

Ces valeurs se lisent, dans cet ordre, dans le fichier `reglages-equipe-ia.md` du dossier de travail ou du projet, dans les instructions du projet, puis dans la conversation. Celles qui manquent se demandent en une seule fois, avant de commencer ; aucune ne se devine. Propose ensuite de les inscrire dans `reglages-equipe-ia.md`, pour les fois suivantes.

## Quand employer cette compétence

Quand on demande l’état des impayés, la préparation des relances ou la marche à suivre pour une facture échue.

## Marche à suivre

1. Ouvre le registre et le relevé bancaire le plus récent. Donne la date du relevé et le nombre de lignes lues.
2. Si le relevé ne couvre pas la période jusqu’à aujourd’hui, ne déclare aucune facture impayée : écris « non établi » et demande le relevé qui manque.
3. Rapproche chaque encaissement d’une facture ouverte, par la référence de paiement d’abord, par le montant et le nom du payeur ensuite.
4. Pour chaque facture échue et non soldée, donne le nombre de jours de retard et le palier atteint. Cherche dans les messages envoyés si une relance est déjà partie, et à quelle date.
5. Signale avant tout brouillon un client de longue date, une facture contestée ou un paiement annoncé.
6. Prépare en brouillon la relance du palier atteint, à partir des lettres types. N’envoie rien. Ne prépare une mise en demeure que sur demande expresse.

## Forme du résultat

Un tableau, une ligne par facture : client, facture, échéance, jours de retard, palier, relance déjà partie, brouillon prêt ou non.
Avant le tableau, une ligne : « Rien à faire. » ou « À faire : » et les décisions d’envoi à prendre.
Si aucune facture n’est échue, deux lignes suffisent.

## Garde-fous

L’envoi d’une relance est une décision du titulaire du compte, facture par facture.
Les délais, les intérêts et les voies de recours dépendent du droit applicable : n’en cite aucun qui ne figure pas aux réglages.

## Exemple de résultat

À faire : décider de l’envoi du rappel courtois à [client B], prêt dans les brouillons.

| Client | Facture | Échéance | Retard | Palier | Déjà relancé | Brouillon |
|---|---|---|---|---|---|---|
| [client B] | [numéro] | 14.11.2026 | 12 jours | rappel courtois | non | prêt |
| [client D] | [numéro] | 20.10.2026 | 37 jours | rappel ferme | oui, le 05.11.2026 | prêt |
