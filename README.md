<a id='readme-top'></a>

<div align='center'>
  <a href='https://github.com/weltraa/jinn'>
    <img src='jinn@weltraa/icon.png' alt='Jinn logo' width='128' height='128'>
  </a>

  <h3>Jinn</h3>

  <p>
    A magic-lamp-style minimize and restore window animation for the Cinnamon
    desktop.
    <br />
    <br />
    <a href='https://github.com/weltraa/jinn/issues/new?labels=bug'>
      Report Bug
    </a>
    &middot;
    <a href='https://github.com/weltraa/jinn/issues/new?labels=enhancement'>
      Request Feature
    </a>
  </p>
</div>

> [!NOTE]
> This project was developed with a rapid prototyping approach to fulfill a
> personal customization need. Claude Opus 5.5 played a substantial role in
> its implementation and development.

<div align='center'>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

</div>

## About

<!-- TODO: add a demo GIF here. -->

Jinn replaces Cinnamon's minimize and restore animations with a genie
effect modeled on macOS:

1. **Bend:** the edge of the window closest to the panel sweeps toward the
   window's panel button while its sides curve into a funnel.
2. **Drain:** the funnel freezes in place and the rest of the window pours
   through it until it disappears into the button.

Restoring plays the same animation in reverse. The funnel ends at the edge of
the monitor, so the window slides under the panel instead of stopping in front
of it. Panels on any edge of the screen work, and windows without a panel
button dive into the bottom of their monitor.

<p align='right'>(<a href='#readme-top'>back to top</a>)</p>

### Built With

<div align='center'>

[![JavaScript][JavaScript]][JavaScript-url]
[![Cinnamon][Cinnamon]][Cinnamon-url]
[![Claude][Claude]][Claude-url]

</div>

<p align='right'>(<a href='#readme-top'>back to top</a>)</p>

## Getting Started

Jinn is a regular Cinnamon extension: copy its folder into your extensions
directory and enable it.

### Prerequisites

* Cinnamon 6.6 or newer, in an X11 session.
* Desktop effects turned on in **System Settings → Effects**. Without them,
  windows minimize without any animation.
* No other extension that animates minimizing windows. Only one can handle
  it at a time.

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/weltraa/jinn.git
   ```
2. Copy the extension into your Cinnamon extensions folder
   ```sh
   cp -r jinn/jinn@weltraa ~/.local/share/cinnamon/extensions/
   ```
3. Open **System Settings → Extensions**, select
   **Jinn** and click **+** to enable it.

See the [open issues](https://github.com/weltraa/jinn/issues) for a full list
of proposed features (and known issues).

<p align='right'>(<a href='#readme-top'>back to top</a>)</p>

## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align='right'>(<a href='#readme-top'>back to top</a>)</p>

[contributors-shield]:
  https://img.shields.io/github/contributors/weltraa/jinn?style=for-the-badge
[contributors-url]: https://github.com/weltraa/jinn/graphs/contributors
[forks-shield]:
  https://img.shields.io/github/forks/weltraa/jinn?style=for-the-badge
[forks-url]: https://github.com/weltraa/jinn/network/members
[stars-shield]:
  https://img.shields.io/github/stars/weltraa/jinn?style=for-the-badge
[stars-url]: https://github.com/weltraa/jinn/stargazers
[issues-shield]:
  https://img.shields.io/github/issues/weltraa/jinn?style=for-the-badge
[issues-url]: https://github.com/weltraa/jinn/issues
[license-shield]:
  https://img.shields.io/github/license/weltraa/jinn?style=for-the-badge
[license-url]: https://github.com/weltraa/jinn/blob/HEAD/LICENSE
[JavaScript]:
  https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[JavaScript-url]: https://developer.mozilla.org/docs/Web/JavaScript
[Cinnamon]:
  https://img.shields.io/badge/Cinnamon-86BE43?style=for-the-badge&logo=linuxmint&logoColor=white
[Cinnamon-url]: https://github.com/linuxmint/cinnamon
[Claude]:
  https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white
[Claude-url]: https://claude.ai
