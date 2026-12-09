# Pedal Librarian — version de test

Pedal Librarian range les presets de tes pédales MIDI comme un plugin : une photo de chaque pédale, la liste de
ses presets avec leurs noms et tes notes, et un clic pour rappeler un preset sur la pédale.

**[⬇ Télécharger la dernière version (zip)](https://github.com/JayLeelou/pedal-librarian-test/releases/latest/download/Pedal-Librarian.zip)**

Toutes les versions : [Releases](https://github.com/JayLeelou/pedal-librarian-test/releases).

## Ce qu'il faut

- macOS 14 (Sonoma) ou plus récent, sur un Mac Apple Silicon ou Intel.
- Aucune pédale nécessaire : sans interface MIDI branchée, l'app n'envoie rien. Tu peux tout explorer sans risque.

## Installer

1. Télécharge le zip et double-clique dessus pour le décompresser.
2. Glisse **Pedal Librarian** dans ton dossier Applications.

## La première ouverture (une seule fois)

C'est une version de test : elle n'est pas signée par Apple, alors macOS la bloque au premier lancement. C'est normal.

1. Double-clique sur Pedal Librarian. macOS dit qu'il ne peut pas l'ouvrir : clique **Terminé** (ou **OK**).
2. Ouvre **Réglages Système › Confidentialité et sécurité**.
3. Descends jusqu'à « Pedal Librarian a été bloquée… » et clique **Ouvrir quand même**. Confirme avec ton mot de passe.

Sur macOS 14 (Sonoma), un clic droit sur l'app › **Ouvrir** › **Ouvrir** suffit aussi.

Plan B : ouvre Terminal, colle cette ligne et fais Entrée.

```
xattr -dr com.apple.quarantine "/Applications/Pedal Librarian.app"
```

## La visite guidée

Au premier lancement, une visite de deux minutes présente l'app, étape par étape. Quelques presets d'exemple sont
ajoutés à la MOOD MKII pour avoir quelque chose à regarder. Pour la revoir : menu **Aide › Visite guidée**.
Au clavier : → ou Entrée pour avancer, ← pour reculer, Échap pour fermer.

## Si tu as des pédales MIDI

Dans la colonne de gauche, choisis la **Sortie** (ton interface MIDI) et le **Canal** de la pédale. « Trouver ma
pédale », dans le menu Sortie, la fait clignoter pour vérifier le branchement. Le **Journal MIDI** (bouton en haut à
droite) montre chaque message envoyé. Écrire dans un emplacement de la pédale demande toujours une confirmation.

## Tes données

Tout reste sur ton Mac, dans `~/Library/Application Support/PedalLibrarian`. Pour repartir à zéro, quitte l'app et
supprime ce dossier.

## Donne ton avis

Ouvre une [issue](https://github.com/JayLeelou/pedal-librarian-test/issues/new) ou réponds à la personne qui t'a
envoyé le lien, même en vrac :

- Qu'est-ce qui n'était pas clair, à la première ouverture et pendant la visite ?
- Qu'est-ce que tu as essayé de faire sans y arriver ?
- Un bogue ? Dis ce que tu faisais, et joins une capture d'écran (⇧⌘4).
- Est-ce que tu t'en servirais avec tes pédales ? Pour quoi faire ?

## À savoir

Ce dépôt contient seulement l'app à tester, pas son code. Les photos des pédales appartiennent à leurs fabricants
(Chase Bliss, Hologram Electronics, Old Blood Noise Endeavors) et servent seulement à reconnaître les pédales dans
l'app. Version de test : merci de ne pas la redistribuer.
