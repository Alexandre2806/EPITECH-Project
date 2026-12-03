# BloodHound : audit d'un Active Directory

Test d'intrusion dans un laboratoire autorisé d'EPITECH (module G-SEC-500, 2026), avec Jules Vanden Bosch.
Ce document résume nos rapports. Comptes, machines, adresses, mots de passe et flags ont été retirés.

## Résultat

Depuis un simple compte du domaine, nous avons obtenu :

- les droits d'administrateur local sur quatre machines ;
- les droits `NT AUTHORITY\SYSTEM` sur un serveur MSSQL.

**Limite :** nous n'avons pas atteint Domain Admin. Le contrôleur de domaine a seulement été énuméré.

## Chaîne principale

1. Lecture d'un partage ouvert contenant le mot de passe d'accueil par défaut.
2. Essai de ce seul mot de passe sur les comptes du domaine (password spraying).
3. Accès à un compte administrateur local d'une première machine.
4. Extraction de la base SAM et récupération du hash de l'administrateur local.
5. Pass-the-Hash vers une deuxième machine, car le mot de passe local était réutilisé.
6. Extraction de la SAM et cassage hors ligne d'un mot de passe, valable aussi sur MSSQL.
7. Exécution de commandes avec `xp_cmdshell`.
8. Passage à SYSTEM grâce à `SeImpersonatePrivilege` (GodPotato).

## Techniques et corrections

| Faiblesse | Technique | Correction principale |
|---|---|---|
| Pré-authentification Kerberos désactivée | AS-REP Roasting | La réactiver, mots de passe forts |
| SPN sur un compte au mot de passe faible | Kerberoasting | gMSA, AES |
| Droit `WriteSPN` sur un utilisateur | Kerberoasting ciblé | Retirer l'ACE, surveiller les SPN |
| Mot de passe dans l'attribut `description` | Lecture LDAP | Purger les secrets, changer les mots de passe |
| Droit `ForceChangePassword` | Réinitialisation du mot de passe | Retirer l'ACE, auditer ce droit |
| Écriture sur `msDS-KeyCredentialLink` | Shadow Credentials, PKINIT | Retirer l'ACE, surveiller l'attribut |
| `cpassword` dans SYSVOL (MS14-025) | Déchiffrement avec la clé publiée | Supprimer les valeurs, KB2962486, LAPS |
| Mot de passe d'accueil jamais changé | Password spraying | Mot de passe unique, changement forcé |
| Secret stocké dans LSA | Extraction des secrets LSA | Moindre privilège, retirer les secrets |
| Mot de passe d'administrateur local réutilisé | Pass-the-Hash | Windows LAPS |
| Compte SQL trop privilégié | `xp_cmdshell`, vol de jeton | Retirer sysadmin et `SeImpersonate` |
| `WriteOwner` donné à un compte machine | Prise de contrôle d'un groupe, puis Kerberoasting | Retirer l'ACE, protéger LSA |

## Pistes de détection

| Attaque | Indicateur |
|---|---|
| AS-REP Roasting | Événement 4768, pré-authentification de type 0 |
| Kerberoasting | Événement 4769, chiffrement `0x17` |
| Shadow Credentials | Événement 5136 sur `msDS-KeyCredentialLink` |
| Changement de mot de passe forcé | Événement 4724 par un compte inhabituel |
| Password spraying | Rafale de 4625 suivie d'un 4624 |

## Priorités

1. Déployer LAPS et retirer les secrets des partages, de l'annuaire et de SYSVOL.
2. Passer les comptes de service en gMSA et désactiver RC4.
3. Nettoyer les ACE dangereuses et appliquer le moindre privilège.
4. Mettre ces indicateurs sous surveillance dans un SIEM.

**Outils :** BloodHound, Exegol, Hashcat, GodPotato.
