# 📚 Base de Connaissances — Support IT Niveau 1 (ITIL)

## 🎯 Objectif du projet
Base de connaissances opérationnelle (*Knowledge Base*) regroupant les **procédures de dépannage standardisées (SOP)**, **fiches réflexes** et **modèles de communication utilisateur** pour un poste de Technicien Support Informatique N1.

L'objectif est double :
1. **Résoudre dès le premier contact (First Contact Resolution - FCR)** les incidents les plus fréquents en entreprise.
2. **Escalader proprement au Niveau 2** avec un ticket qualifié (tests déjà effectués, captures, logs, impact métier).

---

## 🗂️ Sommaire des procédures

### 1. 🔐 Comptes, Identités & Accès (Active Directory / M365)
- [`01-comptes-et-acces/mot-de-passe-ad-verrouille.md`](01-comptes-et-acces/mot-de-passe-ad-verrouille.md) : Déverrouillage de compte AD, réinitialisation sécurisée et vérification d'identité.
- [`01-comptes-et-acces/procedure-onboarding-offboarding.md`](01-comptes-et-acces/procedure-onboarding-offboarding.md) : Checklist d'arrivée et de départ d'un collaborateur (création compte, groupes, matériel, révocation accès).

### 2. 🌐 Réseau, Connectivité & Télétravail
- [`02-reseau-et-connectivite/diagnostic-wifi-ethernet.md`](02-reseau-et-connectivite/diagnostic-wifi-ethernet.md) : Méthodologie de diagnostic couche par couche (Physique -> IP/DHCP -> Passerelle -> DNS).
- [`02-reseau-et-connectivite/depannage-vpn-teletravail.md`](02-reseau-et-connectivite/depannage-vpn-teletravail.md) : Résolution des échecs de connexion VPN (certificat, MFA, conflit DNS, accès partages).

### 3. 💻 Poste de Travail & Périphériques
- [`03-poste-de-travail-et-peripheriques/imprimante-reseau-indisponible.md`](03-poste-de-travail-et-peripheriques/imprimante-reseau-indisponible.md) : Diagnostic spouleur, port TCP/IP, pilote et file d'attente bloquée.
- [`03-poste-de-travail-et-peripheriques/lenteur-poste-windows-10-11.md`](03-poste-de-travail-et-peripheriques/lenteur-poste-windows-10-11.md) : Checklist de remédiation rapide (uptime/démarrage rapide, saturation disque C:, processus, Windows Update).

### 4. 📧 Messagerie & Outils Collaboratifs
- [`04-messagerie-et-collaboratif/outlook-profil-et-ost-corrompu.md`](04-messagerie-et-collaboratif/outlook-profil-et-ost-corrompu.md) : Réparation du cache `.ost`, mode sans échec (`outlook.exe /safe`), recréation de profil.

### 5. 💬 Communication & Ticketing
- [`templates/modele-reponse-ticket-utilisateur.md`](templates/modele-reponse-ticket-utilisateur.md) : Gabarits de prise en charge, demande d'informations, notification d'escalade N2 et clôture de ticket.
