<div align="center">

<img src="imagens/logo.png" alt="Esposas Literárias" width="120">

# Esposas Literárias

### The book club that outgrew a WhatsApp group and got a home of its own

A complete platform for a club with more than 500 readers:<br>
an API on Cloudflare's edge and three native clients, the website, the iPhone app and the Android app.

<img alt="Cloudflare Workers" src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white">
<img alt="D1" src="https://img.shields.io/badge/D1-F38020?style=for-the-badge&logo=cloudflare&logoColor=white">
<img alt="R2" src="https://img.shields.io/badge/R2-F38020?style=for-the-badge&logo=cloudflare&logoColor=white">
<img alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-F05138?style=for-the-badge&logo=swift&logoColor=white">
<img alt="StoreKit 2" src="https://img.shields.io/badge/StoreKit%202-0D96F6?style=for-the-badge&logo=appstore&logoColor=white">
<img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
<img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
<img alt="Play Billing" src="https://img.shields.io/badge/Play%20Billing-414141?style=for-the-badge&logo=googleplay&logoColor=white">
<img alt="Stripe" src="https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white">
<img alt="Firebase" src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white">
<img alt="Amazon SES" src="https://img.shields.io/badge/Amazon%20SES-FF9900?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yIDVoMjB2MTRIMlY1em0yIDJ2LjVsOCA1IDgtNVY3SDR6bTE2IDIuOC04IDUtOC01VjE3aDE2VjkuOHoiLz48L3N2Zz4%3D&logoColor=white">

[Português](README.md) · **English** · [esposasliterarias.com](https://esposasliterarias.com) · [@esposas_literarias](https://www.instagram.com/esposas_literarias/)

<br>

<img src="imagens/vitrine.webp" alt="Five iPhone screens: the readings, a profile, Home, the shop and Home in dark mode" width="100%">

</div>

<br>

<div align="center">

| **500+** | **3** | **200+** | **95** | **80** | **4,000+** |
| :---: | :---: | :---: | :---: | :---: | :---: |
| members | native clients | API routes | tables | design components | automated tests |

</div>

---

## The story

In April 2025, four friends met in a group chat about books. By October, they
had opened the conversation to the world. Today the club has more than **500
members**, who talk every day about the book of the month, swap reviews, run
read-a-thons and enter giveaways.

But all of it lived on WhatsApp and in a spreadsheet. Four admins looked after
almost five hundred member records by hand: newcomers sent private messages,
people who moved told the group, and the book of the month came out of a poll
that closed by itself and kept no history.

**This platform is the way out.** The readers got a place to read together, and
the four admins got back the time the spreadsheet used to eat.

---

## What it does

<table>
<tr>
<td width="50%" valign="top">

### For members

- **Club readings**, with a chapter schedule, star and flame ratings, and
  reviews with hidden spoilers
- **Personal bookshelf**, with reading goals, collections and catalog search
- **Agenda and calendar**, with reminders on the phone
- **Voting** on the book of the month
- **Social profile**: following, badges, frames and backgrounds
- **Bookcoins**, auctions and **Encantaria**, the shop for frames and backgrounds
- **Supporting the club** on the Silver and Gold plans, monthly or yearly
- **Notifications** on iPhone and Android, and a home-screen widget

</td>
<td width="50%" valign="top">

### For the team

- **Members**: every record, with search, houses, groups, support and Bookcoins
- **Calendar**: readings, meetings, lives and sprints
- **Polls**, with who votes and the result
- **Highlights and notices**, for everyone or for an audience
- **Auction** and **Encantaria**, with nothing to deploy
- **Moderation**, with a decision and a note on every report
- **Refunds and disputes** from all three payment channels, in one place
- **The club's numbers**, and an **audit log** of every action

</td>
</tr>
</table>

---

## The decisions that matter

**Truly native, not a wrapped website.** The first plan was to put the website
inside a WebView: one codebase, weeks instead of months. Four days later that
plan was dropped, and both native apps were ready in two and a half days.
Biometrics, Keychain and Keystore are out of reach from a web page, and the
apps' 180-day session is only safe with the token in the system's vault.

**The server decides, the clients draw.** A rule written in three clients
becomes three rules drifting apart. So every guard lives in the API, and the
apps show the sentence it sends back.

**Every piece of content for its audience, and readings open to all.** Polls,
events, highlights and notices can be for everyone or for one house, group or
plan: whoever is outside the audience simply doesn't see it, and the team sees
everything. Readings are the opposite, on purpose: they stay visible to the whole
community, so anyone, especially newcomers, can follow the reviews, add the book
to their shelf and keep up with the schedule. A reading's group only decides who
takes part in its decisions and rewards.

**Three ways to support, one record.** On the web, support goes through Stripe;
in the apps, through the App Store's and Google Play's own purchase flows. The
API confirms all three and keeps a single record of who supports.

**Write in one place, read close by.** Writes always go to the primary
database, and reads come from the replica closest to the person asking. A
bookmark of the last write makes sure nobody misses what they just saved.

**The iPhone leads the design.** When the platforms disagree on a color, a font
or a screen, the iPhone is right by definition, and Android and the website
follow. Having one side that decides keeps differences from waiting for someone
to notice them.

---

## Architecture

<p align="center">
  <img src="imagens/arquitetura.png" alt="The architecture: three clients, the Worker, D1 with a primary and replicas, R2, Stripe, the stores, push and e-mail" width="100%">
</p>

| Layer | What it does |
| --- | --- |
| **Cloudflare Workers** | The API, with more than 200 routes and no server to maintain |
| **D1** (SQLite) | A primary for writes and read replicas in every region, kept in sync through the Sessions API |
| **R2** | Covers, posters, photos and videos, served by the API itself |
| **Stripe, App Store and Google Play** | Subscriptions, each through its own channel, with a single record |
| **APNs and Firebase Cloud Messaging** | Push on iPhone and Android, in scheduled batches |
| **Amazon SES** | The six-digit code that replaces the password |
| **SwiftUI** · **Jetpack Compose** | The iPhone app (47 screens) and the Android app (49 screens) |
| **HTML, CSS and JavaScript** | The website, with no build step and the same menus as the apps |

All three platforms share **the same layers with the same names** (`UI`,
`DesignSystem`, `Domain`, `Data`), and automated checks compare them with each
other, name by name.

<details>
<summary><b>The database map</b>, by domain</summary>
<br>
<p align="center"><img src="imagens/mapa-da-base.png" alt="The database map" width="100%"></p>
</details>

---

## The screens

The same screenshots that are on the App Store and Google Play. They were taken
from a database built only for that: the members are fictional, the books are in
the public domain, and the covers, frames and backgrounds were drawn by the
project itself.

<p align="center">
  <img src="imagens/iphone-01-home.webp" alt="Home, with the notice board and the month calendar" width="160">
  <img src="imagens/iphone-02-leituras.webp" alt="The club readings" width="160">
  <img src="imagens/iphone-03-resenhas.webp" alt="Reviews of a book" width="160">
  <img src="imagens/iphone-04-perfil.webp" alt="A profile with a frame and a background from the shop" width="160">
  <img src="imagens/iphone-05-personalizar.webp" alt="Customizing the profile" width="160">
</p>
<p align="center">
  <img src="imagens/iphone-06-encantaria.webp" alt="Encantaria, the shop for frames and backgrounds" width="160">
  <img src="imagens/iphone-07-estante.webp" alt="The personal bookshelf" width="160">
  <img src="imagens/iphone-08-membros.webp" alt="Members and what the club is reading" width="160">
  <img src="imagens/iphone-09-votacao.webp" alt="The book-of-the-month vote" width="160">
  <img src="imagens/iphone-10-home-escuro.webp" alt="Home in dark mode" width="160">
</p>

<details>
<summary><b>On Android</b>, the same screens with a Material Design look</summary>
<br>
<p align="center">
  <img src="imagens/android-01-home.webp" alt="Android: Home" width="180">
  <img src="imagens/android-02-leituras.webp" alt="Android: readings" width="180">
  <img src="imagens/android-03-resenhas.webp" alt="Android: reviews" width="180">
  <img src="imagens/android-04-perfil.webp" alt="Android: a profile" width="180">
</p>
<p align="center">
  <img src="imagens/android-05-personalizar.webp" alt="Android: customizing" width="180">
  <img src="imagens/android-06-encantaria.webp" alt="Android: the shop" width="180">
  <img src="imagens/android-07-membros.webp" alt="Android: members" width="180">
  <img src="imagens/android-08-home-escuro.webp" alt="Android: Home in dark mode" width="180">
</p>
</details>

---

## The design system

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/capa-escuro.webp">
  <img src="imagens/capa-claro.webp" alt="Esposas Literárias, the design system" width="960">
</picture>

**One look across three platforms:** the cream and brown of old paper, a gold
that is the brand, Playfair Display for titles and Lora for reading. The colors
are born in the iPhone code, and an automated check makes sure Android and the
website use exactly the same ones.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/cores-escuro.webp">
  <img src="imagens/cores-claro.webp" alt="The club colors, in light and dark mode" width="880">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/tipos-escuro.webp">
  <img src="imagens/tipos-claro.webp" alt="The type scale" width="880">
</picture>

<table>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-BotaoLargo-escuro.webp">
  <img src="imagens/peca-BotaoLargo-claro.webp" alt="Wide button" width="420">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-CampoEscrito-escuro.webp">
  <img src="imagens/peca-CampoEscrito-claro.webp" alt="Text field" width="420">
</picture></td>
</tr>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-CaixaDeErro-escuro.webp">
  <img src="imagens/peca-CaixaDeErro-claro.webp" alt="Error box" width="420">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-Cartao-escuro.webp">
  <img src="imagens/peca-Cartao-claro.webp" alt="Card" width="420">
</picture></td>
</tr>
</table>

There are **80 components**, each with the same name on iPhone, Android and the web.

---

<div align="center">

<sub>Made for four friends who wanted to read together, and ended up bringing more than 500 people along.</sub>

</div>
