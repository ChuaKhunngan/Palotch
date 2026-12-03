<div align="center">

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · Français · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

</div>

<div align="center">
  <img src="docs/readme-assets/icon.png" width="96" height="96" alt="Icône Palotch : une petite télévision bleue avec un triangle de lecture blanc">

  <h1>Palotch</h1>

  <p><strong>Regardez des vidéos ensemble. La lecture reste synchronisée.</strong><br>
  Pair à pair, sans compte. La vidéo elle-même n’est jamais transmise — seulement lecture, pause, saut et vitesse.</p>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.0-0071EE" alt="Version 1.0.0">
    <a href="https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Installer-4285F4?logo=googlechrome&logoColor=white" alt="Installer depuis le Chrome Web Store"></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab"><img src="https://img.shields.io/badge/Modules%20Edge-Installer-0078D7?logo=microsoftedge&logoColor=white" alt="Installer depuis les modules Edge"></a>
  </p>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/banner-en-dark.png">
    <img src="docs/readme-assets/banner-en-light.png" alt="Fenêtre Palotch : créer un salon, code de l’hôte et état de synchronisation des membres" width="800">
  </picture>
</div>

## Points forts

<table align="center">
  <tr>
    <td width="33%">🎬 <strong>Synchronisation de la lecture</strong><br>Lecture, pause, saut et vitesse de l’hôte sont suivis par tous.</td>
    <td width="33%">🔗 <strong>Pair à pair</strong><br>Connexion directe en WebRTC. Le serveur présente seulement les pairs. Aucune vidéo, aucun son ni écran n’est envoyé.</td>
    <td width="33%">😌 <strong>Synchronisation souple</strong><br>Pubs, paywalls ou mise en mémoire tampon ne sont jamais imposés. De retour sur la vidéo principale, vous rattrapez l’hôte automatiquement. Vous pouvez aussi mettre en pause pour vous.</td>
  </tr>
  <tr>
    <td>🚶 <strong>Suivre l’hôte</strong><br>Facultatif : cet onglet ouvre la même page quand l’hôte change. Se désactive si vous quittez la page. Désactivé par défaut.</td>
    <td>🌐 <strong>Presque tous les sites</strong><br>Fonctionne avec les lecteurs HTML5 standard, y compris la plupart des lecteurs intégrés.</td>
    <td>🌙 <strong>Clair / sombre</strong><br>Suit l’apparence du système. L’interface est disponible en 16 langues, selon la langue du navigateur.</td>
  </tr>
</table>

## Comment l’utiliser

Tout le monde installe l’extension depuis le [Chrome Web Store](https://chromewebstore.google.com/detail/angglcpbbhleelhmnoomejmfddpomkgp) ou les [modules Edge](https://microsoftedge.microsoft.com/addons/detail/eioagpofjebnedooipebeejjpdmbkgab), puis clique une fois sur **Activer sur tous les sites** dans la fenêtre. Actualisez toute page vidéo déjà ouverte.

<div align="center">

<table align="center">
  <tr>
    <td align="center" width="33%">
      <strong>1. Créer un salon</strong><br>
      Une personne est l’hôte et appuie sur Créer un salon.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-create-en-dark.png">
        <img src="docs/readme-assets/step-create-en-light.png" alt="Fenêtre au repos : créer un salon, ou saisir un code pour rejoindre" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>2. Envoyez le code à vos amis</strong><br>
      Ils rejoignent avec le code à 6 caractères.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-share-en-dark.png">
        <img src="docs/readme-assets/step-share-en-light.png" alt="Fenêtre de l’hôte avec le code du salon et un bouton copier" width="260">
      </picture>
    </td>
    <td align="center" width="33%">
      <strong>3. Regardez ensemble, en synchro</strong><br>
      Ou passez à la page de l’hôte en un clic.
      <br><br>
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/step-sync-en-dark.png">
        <img src="docs/readme-assets/step-sync-en-light.png" alt="Fenêtre du membre : synchronisé, avec l’option Suivre l’hôte" width="260">
      </picture>
    </td>
  </tr>
</table>

</div>

## Gratuit et Pro

Un salon gratuit accueille jusqu’à **6 personnes** (hôte compris). Un salon Pro en accueille jusqu’à **30** et, si la connexion directe échoue, les commandes transitent par le serveur pour rester synchronisés. Les avantages suivent l’hôte : tout le monde dans un salon créé par un utilisateur Pro en bénéficie.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme-assets/compare-rooms-en-dark.png">
    <img src="docs/readme-assets/compare-rooms-en-light.png" alt="À gauche un salon gratuit 3 / 6 personnes ; à droite un salon Pro 12 / 30" width="720">
  </picture>
</div>

| | Gratuit | Pro (en test) |
| --- | --- | --- |
| Taille du salon (hôte inclus) | 6 personnes | 30 personnes |
| Si la connexion directe échoue | Pas de synchro | Relais auto, synchro maintenue |
| Suivre l’hôte | Oui | Oui |

> [!TIP]
> **Pro est en test — venez l’essayer.** Envoyez deux retours ou suggestions ou plus à [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com) et je vous enverrai un code d’activation manuellement ; activez-le dans Paramètres. Les **30 premiers** obtiennent **Pro à vie**.

## Autorisations

L’installation de l’extension n’affiche pas d’avertissement d’accès à tous les sites. Chaque autorisation ne sert qu’à une tâche :

| Autorisation | Pourquoi c’est nécessaire |
| --- | --- |
| `storage` | Enregistre l’état du salon et les préférences sur l’appareil. Rien n’est envoyé. |
| `offscreen` | Maintient la connexion pair à pair en arrière-plan, uniquement tant que vous êtes dans un salon. |
| `scripting`, `activeTab` | Injecte le script de synchronisation sur les pages que vous avez autorisées, et lit l’adresse de la page actuelle pour que les membres puissent s’y rendre. |
| Accès facultatif aux sites (`*://*/*`) | Demandé seulement après un clic sur **Activer sur tous les sites**. Sert à trouver le lecteur vidéo — y compris les lecteurs intégrés — et à contrôler la lecture. L’extension ne lit ni ne collecte le contenu des pages. Vous pouvez révoquer l’accès à tout moment depuis la fenêtre ou les paramètres d’extensions du navigateur. |

## Confidentialité

Pas de compte, pas de suivi, pas d’analytics. Les membres du salon n’échangent que les commandes de lecture et le titre et l’URL de la page actuelle de l’hôte. Aucune vidéo, aucun son ni écran n’est transmis. Le serveur de signalisation présente seulement les pairs. Voir la [politique de confidentialité](https://github.com/ChuaKhunngan/Palotch/blob/main/PRIVACY.md).

## Bon à savoir

- Fonctionne avec les lecteurs HTML5 standard, y compris la plupart des lecteurs intégrés. Les fenêtres contextuelles et certains lecteurs protégés peuvent ne pas être pris en charge.
- Les connexions pair à pair peuvent échouer derrière certains VPN ou réseaux d’entreprise ou d’opérateur stricts. Les salons gratuits ne relaient pas le trafic via des serveurs ; les salons Pro peuvent utiliser un relais temporaire lorsqu’une connexion directe est indisponible.
- Chacun doit avoir un accès légitime à la vidéo.
- Suivre l’hôte ne déplace que l’onglet du salon, et uniquement vers des pages http(s) autorisées.

## Retours

Une question ou une suggestion ? Écrivez à [kyleotsai2021@gmail.com](mailto:kyleotsai2021@gmail.com).
