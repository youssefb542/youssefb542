# El Mehdi Youssef Baggar

Étudiant ingénieur en dernière année à **EFREI Paris**, spécialité **Cybersécurité & Cloud** (diplôme 2027).

Je recherche un **stage de fin d'études de 6 mois à partir de mars 2027**.

📄 [Télécharger mon CV (PDF)](CV_Baggar_ElMehdi.pdf)

---

## Expérience

**Stage administration systèmes et réseaux** — Canal Informatique (Maroc), déc. 2025 – avr. 2026
Cabinet de conseil informatique : audits des systèmes et réseaux chez des entreprises clientes.
- Audit des comptes, groupes de sécurité et droits d'accès Active Directory ; rédaction des rapports d'audit remis aux clients
- Windows Server et Active Directory : comptes, groupes de sécurité, permissions, contrôle des accès
- Réseau : TCP/IP, DNS, DHCP, diagnostic et résolution d'incidents
- Maintenance, supervision et sauvegardes

## Projets

### Cloud et DevSecOps

**Portelune — chaîne DevSecOps sur Azure** (projet de groupe EFREI, 4 personnes, nov. – déc. 2026)
Coffre de documents en ligne et sa chaîne de livraison sécurisée, du commit à la production : personne ne déploie seul, aucun secret dans le dépôt, preuve de ce qui tourne en production.
Ma partie :
- **Plateforme Azure en Terraform** : Container Apps, Container Registry, Storage, identité managée
- **Identités OIDC sans mot de passe** : une identité en lecture seule pour les pull requests, une identité de déploiement limitée à l'environnement de production
- **Déploiement signé (GitHub Actions)** : signature Cosign sans clé, SBOM CycloneDX attesté, vérification de la signature, déploiement par digest, test après déploiement ; approbateur des mises en production

Pipeline de l'équipe : Gitleaks, Trivy, Conftest / Rego, Checkov, Dependabot, contrôle de dérive.

**PowerView — architecture cloud de supervision énergétique** (projet EFREI — Cloud Architecture)
Conception d'une plateforme sur **AWS** collectant la télémétrie de 1 600 PDU de datacenter pour une filiale d'un groupe financier : collecteur on-premise en DMZ, lien hybride privé, pipeline d'ingestion et de stockage, KPI, portail multi-tenant avec isolation stricte des données, alerting. Points traités : moindre privilège, résidence des données en UE, journaux d'audit infalsifiables, scénarios de panne et design patterns cloud.

### Détection et SOC

**Cyber range — attaque et détection** (projet EFREI, plateforme Airbus CyberRange, 2026)
Poste Windows 10 instrumenté avec **Sysmon**, attaques menées depuis **Kali Linux** et détection avec **Wazuh** : techniques MITRE ATT&CK rejouées et détectées, règles de détection documentées.

### Infrastructure et réseau

**AGROMECA — SI d'entreprise virtualisé et sécurisé** (projet de groupe EFREI)
Déploiement complet sur VMware ESXi : segmentation par zones (IT, identité, serveurs, DMZ, supervision), pfSense/OPNsense, VLAN, VPN, messagerie, supervision.
Ma partie :
- **Active Directory** : domaine, DNS, OU, utilisateurs et groupes, intégration des postes
- **GPO** : stratégies de sécurité et restrictions liées aux OU
- **PKI Microsoft** : Root CA → Subordinate CA, CSR, signature, révocation, certificats TLS des services internes

**Topologie multi-routeurs sous Cisco Packet Tracer** (EFREI / Cisco Networking Academy, sept. 2026)
Six routeurs, commutateurs et cinq serveurs : câblage, interfaces, adressage, routage et dépannage ; analyse en mode Simulation (trames, ARP, tables MAC, next hop).

**Sécurité réseau d'une ONG multi-sites** (projet EFREI — Sécurité des réseaux)
Infrastructure sécurisée sous **pfSense** entre un siège (Paris) et une antenne (Madrid) : VPN site-à-site, VPN d'accès distant pour le personnel, serveur web en HTTPS uniquement, DNS primaire et cache séparés en deux vues. Livrables : plan d'adressage, fichiers de configuration, plan de tests et vidéo de démonstration.

### Sécurité Active Directory et tests d'intrusion

**Infrastructure Active Directory vulnérable — build & break** (projet EFREI)
Déploiement d'un domaine AD (contrôleur de domaine, utilisateurs, groupes à privilèges, GPO) volontairement configuré avec des vulnérabilités réalistes, puis exploitation dans une chaîne d'attaque démontrée en live, de l'énumération à l'élévation de privilèges. Double rôle : administrateur puis attaquant.

**Audit de sécurité Active Directory, pentest et CTF** (projet de groupe EFREI)
Contrôleur de domaine peuplé et fragilisé avec BadBlood, intégration d'un serveur membre, script PowerShell de création d'objets AD. Audit de l'annuaire (PingCastle, BloodHound), cassage de mot de passe par dictionnaire avec **John the Ripper** sur un compte du domaine depuis Kali, recherche de flags, et réflexion sur la gouvernance SSI appliquée à l'AD.

### Autres

**Plateforme de covoiturage** (projet web)
Vue.js, Node.js, MySQL. Authentification, réservations, et sécurité applicative : hachage bcrypt, contrôle d'accès, validation des entrées, sessions.

## Compétences

- **Réseaux** : TCP/IP, subnetting, VLAN, routage, DNS, DHCP, NAT, ACL, VPN, Cisco Packet Tracer, Wireshark
- **Systèmes** : Windows Server, Active Directory, GPO, Linux (Ubuntu, Kali), Bash, SSH
- **Sécurité** : PKI / TLS, segmentation, VPN, SIEM (Splunk, Wazuh), Sysmon, MITRE ATT&CK, audit Active Directory
- **DevSecOps** : GitHub Actions, Terraform, OIDC, Cosign, SBOM CycloneDX, Trivy, Gitleaks, Checkov
- **Pentest (labos)** : Nmap, Metasploit, BloodHound, PingCastle, Hashcat, John the Ripper, attaques Kerberos (Kerberoasting, AS-REP Roasting)
- **Cloud** : Azure (Container Apps, Container Registry, Storage, identités managées), AWS (EC2, VPC, IAM), Microsoft Entra ID (utilisateurs, groupes, RBAC, MFA, SSO)
- **Langages** : Python, Bash, C, Java, JavaScript, SQL

## Langues

Français courant · Anglais professionnel (TOEIC 750) · Arabe langue maternelle

---

Me contacter : via [LinkedIn](https://www.linkedin.com/in/el-mehdi-youssef-baggar-0865b5316)
