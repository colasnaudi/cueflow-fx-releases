<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/cueflow-fx-logo-dark.svg">
    <img src=".github/cueflow-fx-logo-light.svg" alt="Cueflow FX" width="280">
  </picture>
</p>

<p align="center">
  <strong>Your Akai LPD8 MK2 becomes an effects unit.</strong><br>
  Rolls, echoes, build-ups and drops, locked to the beat, next to your DJ software.
</p>

<p align="center">
  <a href="https://github.com/colasnaudi/cueflow-fx-releases/releases"><b>Download the latest beta</b></a>
  ·
  <a href="https://cueflow.fr/fx">Website</a>
  ·
  <a href="mailto:contact@cueflow.fr">Contact</a>
</p>

---

This repository only hosts the **downloads** of the Cueflow FX app. The app's source code is not public.

Cueflow FX is in **free public beta**: no account, no licence, no time limit.

## Requirements

| | |
| --- | --- |
| **Mac** | macOS 14.2 Sonoma or later, Apple Silicon or Intel (one universal app). |
| **DJ software** | rekordbox or Serato, playing on the Mac. Cueflow FX listens to its master: nothing to set up in the DJ software. |
| **Controller** | An Akai LPD8 MK2 (recommended, factory settings). The computer keyboard and the mouse can play every pad too. |
| **Windows** | Not supported yet. |

## Install

1. Download `CueflowFX-x.y.z.dmg` from the [releases](https://github.com/colasnaudi/cueflow-fx-releases/releases)
   (betas are listed as pre-releases).
2. Open it and drag **Cueflow FX** to your **Applications** folder.
3. Launch Cueflow FX. It is signed and notarised by Apple: it opens at once.
4. Play a track in your DJ software. macOS asks once to allow **system audio recording** for Cueflow FX: allow it.
   The setup assistant walks you through the rest (LPD8 or keyboard, a first sound, the map of the 4 programs).

No DJ software at hand? Click **Mode essai** in the status row: a built-in drum loop plays at a tempo you set, so
you can try every effect from the keyboard or the mouse.

## Updates

When a newer version is out, a **Nouvelle version** pill shows up in the app; a click opens its page here.
Download it and replace the app in Applications: your settings and the audio permission are kept. The check only
reads this page and sends nothing; it can be turned off in the **Aide** menu.

## Feedback

Something wrong, or an idea? **Aide > Envoyer un retour…** in the app prepares a mail to contact@cueflow.fr with
your version, Mac and macOS, and opens the folder of `capture.log` so you can attach it. Nothing is sent without you.

## Check your download

Each release lists the SHA-256 of its `.dmg`. In Terminal:

```bash
shasum -a 256 ~/Downloads/CueflowFX-*.dmg
```

The result must match the one in the release notes.

## Your sound stays yours

Cueflow FX processes the sound of your DJ software on your Mac, live. Nothing is recorded, nothing is uploaded.
With no effect playing, the sound comes out identical to the input, sample for sample. The headphone cue is never
touched.

---

<details>
<summary><b>En français</b></summary>

<br>

**Cueflow FX** transforme ton Akai LPD8 MK2 en effecteur : rolls, échos, montées et descentes, calés sur le temps, à
côté de ton logiciel DJ.

Ce dépôt ne contient que les **téléchargements** de l'app Cueflow FX. Le code source de l'app n'est pas public.

Cueflow FX est en **bêta publique gratuite** : ni compte, ni licence, ni limite de durée.

### Configuration requise

| | |
| --- | --- |
| **Mac** | macOS 14.2 Sonoma ou plus récent, Apple Silicon ou Intel (une seule app universelle). |
| **Logiciel DJ** | rekordbox ou Serato, qui joue sur le Mac. Cueflow FX écoute son master : rien à régler dans le logiciel DJ. |
| **Contrôleur** | Un Akai LPD8 MK2 (conseillé, réglages d'usine). Le clavier et la souris peuvent aussi jouer tous les pads. |
| **Windows** | Pas encore pris en charge. |

### Installation

1. Télécharge `CueflowFX-x.y.z.dmg` depuis les [versions](https://github.com/colasnaudi/cueflow-fx-releases/releases)
   (les bêtas sont des pré-versions).
2. Ouvre-le et glisse **Cueflow FX** dans ton dossier **Applications**.
3. Lance Cueflow FX. Il est signé et notarisé par Apple : il s'ouvre tout de suite.
4. Lance un morceau dans ton logiciel DJ. macOS demande une fois d'autoriser l'**enregistrement audio du système**
   pour Cueflow FX : autorise-le. L'assistant d'installation fait le reste (LPD8 ou clavier, un premier son, la carte
   des 4 programmes).

Pas de logiciel DJ sous la main ? Clique sur **Mode essai** dans la ligne d'état : une boucle de batterie intégrée
joue au tempo que tu choisis, pour essayer tous les effets au clavier ou à la souris.

### Mises à jour

Quand une nouvelle version sort, une pilule **Nouvelle version** apparaît dans l'app ; un clic ouvre sa page ici.
Télécharge-la et remplace l'app dans Applications : tes réglages et l'autorisation audio sont gardés. La vérification
lit seulement cette page et n'envoie rien ; elle se coupe dans le menu **Aide**.

### Retours

Un souci, une idée ? **Aide > Envoyer un retour…** prépare un mail à contact@cueflow.fr avec ta version, ton Mac et
macOS, et ouvre le dossier de `capture.log` pour que tu le joignes. Rien ne part sans toi.

### Vérifier ton téléchargement

Chaque version indique le SHA-256 de son `.dmg`. Dans le Terminal :

```bash
shasum -a 256 ~/Downloads/CueflowFX-*.dmg
```

Le résultat doit être identique à celui des notes de la version.

### Ton son reste à toi

Cueflow FX traite le son de ton logiciel DJ sur ton Mac, en direct. Rien n'est enregistré, rien n'est envoyé. Sans
effet en cours, le son sort identique à l'entrée, échantillon par échantillon. Le casque n'est jamais touché.

</details>

<p align="center"><sub>© 2026 Colas Naudi</sub></p>
