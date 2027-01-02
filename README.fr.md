# Shōjin

Shōjin (精進) est une appli gratuite d'analyse de matchs pour Street Fighter 6 sur PC. Elle lit tes matchs pendant que tu joues et te dit, après chaque set, où sont partis tes PV.

**[Télécharger la dernière version pour Windows](https://github.com/getshojin/shojin/releases/latest)** · [English](README.md)

Shōjin est une bêta. Des erreurs sur les chiffres sont possibles, et je veux savoir quand un chiffre te paraît faux.

![La carte d'un set fini : le score, ce qui a coûté le plus de PV, et où sont partis les PV](img/set-fr.webp)

## Ce que fait Shōjin

- Il lit la mémoire de Street Fighter 6 depuis un programme à part, en lecture seule, pendant que tu joues en classé, en casual ou au Battle Hub.
- Après chaque set, il dit où sont partis tes PV, cause par cause, comparé à ton habitude sur le même personnage.
- Après une session, il dit ce qui t'a coûté le plus, puis ce qui sort de ton habitude. Si rien n'en sort, il le dit.
- Il montre, cause par cause, les PV que tu perds et ceux que tu infliges, tes relevées et tes punitions, avec des exemples que tu retrouves dans le match.
- Il garde tes notes par matchup et te les montre pendant le set.

![La session en bref : la plus grosse perte en PV, les sets, les matchs, le MR et les rounds](img/session-fr.webp)

## Ce qu'il ne fait pas

- Il n'écrit rien dans le jeu, n'injecte aucun code et n'envoie aucune touche. Il n'a aucun effet sur ton adversaire.
- Il ne montre rien d'un set en cours, à part le score et ta note : rien qui puisse ressembler à de l'aide pendant un match.
- Il ne propose pas de combos pour l'instant : il préfère ne rien dire plutôt que de dire une chose qu'il ne peut pas prouver.
- Il ne marche que sur PC, avec la version Steam.

## Le risque pour ton compte

Shōjin est un programme tiers qui lit la mémoire du jeu. Les conditions de Capcom interdisent d'analyser le jeu ou d'en faire l'ingénierie inverse, et Capcom a déclaré considérer tous les mods comme de la triche. Aucun ban pour une lecture mémoire seule n'est documenté à ce jour, mais le risque n'est pas nul, et c'est toi qui le prends : ton compte Capcom pourrait être sanctionné.

L'installeur montre cet avertissement en entier, et Shōjin te redemande de l'accepter à sa première ouverture.

## Installer

1. Télécharge `Shojin-Setup-<version>.exe` depuis la [dernière version](https://github.com/getshojin/shojin/releases/latest).
2. Ton navigateur peut dire que le fichier n'est pas souvent téléchargé : garde-le. Windows affiche ensuite « Windows a protégé votre ordinateur » : clique sur « Informations complémentaires », puis sur « Exécuter quand même ». L'installeur n'est pas encore signé, c'est pour ça que Windows demande. Si Windows 11 dit que le Contrôle intelligent des applications (Smart App Control) l'a bloqué, il n'y a pas de « Exécuter quand même » : cette protection refuse les applis non signées qu'elle ne connaît pas encore, sans exception possible pour une seule. Elle ne se coupe que pour tout le PC (Sécurité Windows, Contrôle des applications et du navigateur), et Shōjin ne te demande pas de le faire.
3. Lis l'avertissement sur le risque pour ton compte, puis accepte-le. Shōjin le redemande à sa première ouverture, et tu tapes OUI.
4. Tape ton pseudo CFN exactement comme dans le jeu. Tu pourras le changer plus tard dans Réglages, l'engrenage en haut à droite.
5. Ouvre Shōjin avant de jouer. Il ne se lance jamais avec Windows. Ensuite, joue comme d'habitude.

Après ça, Shōjin se met à jour tout seul quand tu l'ouvres.

## Bon à savoir

- Seuls les matchs en ligne sont gardés : classé, casual, Battle Hub et salle privée. Le training, l'arcade et les combats contre l'ordi ne le sont pas.
- Un set en cours ne montre que son score. Le reste apparaît quelques secondes après le dernier match d'un set classé. En casual, au Battle Hub ou en salle privée, où rien ne dit qu'un set est fini, il apparaît environ une minute après la sortie du combat.
- Il n'y a pas de verdict au début. Shōjin apprend ton habitude avec un personnage sur tes 40 premiers matchs, et en attendant il montre ce qui t'a coûté le plus, sans le juger.
- Après une mise à jour du jeu, fais dix secondes de training avant ton premier match et Shōjin retrouve ses repères tout seul. Les punitions restent cachées pour les matchs joués sur la nouvelle version jusqu'à une mise à jour de Shōjin.
- Un match prend environ 5 Mo sur ton disque. Ils sont gardés pour que les anciens matchs soient relus quand Shōjin s'améliore. La désinstallation demande s'il faut les supprimer.
- Si une analyse te paraît fausse, clique sur « Ce n'est pas ce qui s'est passé » juste en dessous. Si quelque chose ne marche pas, « Télécharger le fichier de diagnostic » dans Réglages (l'engrenage en haut à droite) crée un fichier sans aucun pseudo, à déposer sur le [Discord de Shōjin](https://discord.gg/dGdggW74YZ).

## Ce qui sort de ton PC

Tes matchs et tout ce que Shōjin en retient restent sur ton PC. Shōjin ne se connecte que pour deux choses : télécharger ses propres mises à jour et, seulement si tu les actives, envoyer des statistiques d'usage. Elles contiennent les versions de Shōjin, de Windows et du jeu, le pays et la langue de tes réglages, si la capture a marché, ton nombre de matchs par tranche, quelles pages tu ouvres et quelques clics, le personnage et la ligue que tu joues, et les erreurs de Shōjin. Jamais ton pseudo CFN, jamais rien sur tes adversaires, jamais tes scores, ton MR ou tes notes. L'appli montre la liste exacte avant que tu les actives, et une copie de chaque ligne envoyée.

## Qui fait Shōjin

Je suis Babs ([@BabsNamek](https://x.com/BabsNamek) sur X). Je joue à SF6 depuis 2 ans, c'est mon premier jeu de combat. Je joue principalement Sagat, en low master actuellement.

J'ai joué à d'autres jeux qui avaient tous de nombreux sites et apps d'aide et de suivi des performances, et je n'ai pas trouvé ça sur SF6.

Je fais Shōjin seul avec Claude Code depuis mai 2026. Je suis ingénieur et je travaille dans la finance actuellement.

J'attends de vous des retours sur l'utilisation de Shōjin : ce que vous avez trouvé pratique, et ce qui n'est pas clair ou qui présente des frictions à l'utilisation. Je peux aussi ajouter ou retirer des fonctionnalités. Mon but est de créer le meilleur outil possible pour donner plus de visibilité aux joueurs de SF6 sur leur gameplay.

Pour me joindre : le [Discord de Shōjin](https://discord.gg/dGdggW74YZ), ou sur X, [@BabsNamek](https://x.com/BabsNamek).

## Pourquoi le code n'est pas ouvert ?

Shōjin est parti d'une curiosité : voir si je pouvais lire les données du jeu. Le code reste fermé, surtout parce qu'il lit la mémoire de SF6 et pourrait servir à fabriquer des outils de triche. Il est gratuit, et je n'ai aucun projet de le vendre pour l'instant.

---

Shōjin n'est ni affilié à Capcom ni approuvé par Capcom. Street Fighter est une marque de Capcom.
