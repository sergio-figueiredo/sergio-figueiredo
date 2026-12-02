<div align="center">

<img src="imagens/logo.png" alt="Esposas Literárias" width="120">

# Esposas Literárias

### O clube de leitura que saiu do grupo de WhatsApp e ganhou casa própria

Uma plataforma completa para um clube com mais de 500 leitoras:<br>
uma API na borda da Cloudflare e três clientes nativos, o site, o iPhone e o Android.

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

**Português** · [English](README.en.md) · [esposasliterarias.com](https://esposasliterarias.com) · [@esposas_literarias](https://www.instagram.com/esposas_literarias/)

<br>

<img src="imagens/vitrine.webp" alt="Cinco telas do app no iPhone: as Leituras, um perfil, a Home, a Encantaria e a Home no modo escuro" width="100%">

</div>

<br>

<div align="center">

| **+500** | **3** | **+200** | **95** | **80** | **+4 mil** |
| :---: | :---: | :---: | :---: | :---: | :---: |
| sócias | clientes nativos | rotas na API | tabelas | peças de design | provas automáticas |

</div>

---

## A história

Em abril de 2025, quatro amigas se conheceram num grupo de mensagens sobre
livros. Em outubro, resolveram abrir a conversa para o mundo. Hoje o clube passa
de **500 sócias**, que falam todos os dias sobre a leitura do mês, trocam
resenhas, fazem maratonas e disputam sorteios.

Só que tudo isso vivia no WhatsApp e numa planilha. Quatro administradoras
cuidavam à mão de quase quinhentas fichas: quem entrava mandava mensagem no
privado, quem se mudava avisava no grupo, e o livro do mês saía de uma enquete
que fechava sozinha e não guardava histórico.

**Esta plataforma é a saída disso.** As leitoras ganharam um lugar para ler
juntas, e as quatro administradoras ganharam de volta o tempo que a planilha
consumia.

---

## O que ela faz

<table>
<tr>
<td width="50%" valign="top">

### Para as sócias

- **Leituras do clube**, com cronograma de capítulos, nota em estrelas e chamas
  e resenhas com spoiler escondido
- **Estante pessoal**, com metas de leitura, coleções e busca no catálogo
- **Agenda e calendário**, com lembretes no celular
- **Votação** do livro do mês
- **Perfil social**: seguir, selos, molduras e fundos
- **Bookcoins**, leilões e a **Encantaria**, a lojinha de molduras e fundos
- **Apoio ao clube** nos planos Prata e Ouro, mensal ou anual
- **Notificações** no iPhone e no Android, e um widget na tela inicial

</td>
<td width="50%" valign="top">

### Para a equipe

- **Membros**: todas as fichas, com busca, casas, grupos, apoio e Bookcoins
- **Calendário**: leituras, encontros, lives e sprints
- **Votações**, com quem vota e o resultado
- **Destaques e avisos**, para todas ou para um público
- **Leilão** e **Encantaria**, sem precisar publicar nada
- **Moderação**, com decisão e nota em cada denúncia
- **Reembolsos e contestações** das três formas de pagamento, num lugar só
- **Os números** do clube, e uma **auditoria** de cada ação

</td>
</tr>
</table>

---

## As decisões que fazem a diferença

**Nativo de verdade, e não um site embrulhado.** O primeiro plano era colocar o
site dentro de uma WebView, com uma base de código só e semanas em vez de meses.
Quatro dias depois, esse plano foi abandonado, e as duas apps nativas ficaram
prontas em dois dias e meio. Biometria, Keychain e Keystore não se alcançam de
dentro de uma página, e a sessão de 180 dias das apps só é segura com o token no
cofre do sistema.

**O servidor decide, os clientes desenham.** Uma regra escrita em três clientes
vira três regras que divergem. Por isso todas as travas vivem na API, e as apps
mostram a frase que ela devolve.

**Cada conteúdo para o seu público, e as leituras abertas a todas.** Votações,
eventos, destaques e avisos podem ser para todas ou só para uma casa, um grupo
ou um plano: quem não faz parte simplesmente não vê, e a equipe vê tudo. As
leituras são o contrário, de propósito: ficam à vista de toda a comunidade, para
qualquer pessoa, sobretudo quem acabou de chegar, acompanhar as resenhas, pôr o
livro na estante e seguir o cronograma. O grupo da leitura só decide quem
participa das decisões e das recompensas dela.

**Três formas de apoiar, um só registro.** No site, o apoio passa pelo Stripe;
nos apps, pela compra da própria App Store e da Google Play. A API confirma as
três e guarda um registro único de quem apoia.

**Escrever num lugar, ler perto.** As gravações vão sempre à base principal, e
as leituras saem da réplica mais próxima de quem pede. Uma marca da última
gravação garante que ninguém deixe de ver o que acabou de salvar.

**O iPhone manda no desenho.** Quando as plataformas discordam sobre uma cor,
uma fonte ou uma tela, o iPhone tem razão por definição, e o Android e o site se
alinham. Ter um lado que decide impede que a diferença fique esperando alguém
notar.

---

## A arquitetura

<p align="center">
  <img src="imagens/arquitetura.png" alt="A arquitetura: os três clientes, o Worker, o D1 com primário e réplicas, o R2, o Stripe, as lojas, o push e o e-mail" width="100%">
</p>

| Camada | O que faz |
| --- | --- |
| **Cloudflare Workers** | A API, com mais de 200 rotas, sem servidor para manter |
| **D1** (SQLite) | Um primário para as gravações e réplicas de leitura em cada região, sincronizadas pela Sessions API |
| **R2** | Capas, cartazes, fotos e vídeos, servidos pela própria API |
| **Stripe, App Store e Google Play** | As assinaturas, cada uma pela sua porta, com um registro único |
| **APNs e Firebase Cloud Messaging** | O push no iPhone e no Android, em lotes agendados |
| **Amazon SES** | O código de seis números que substitui a senha |
| **SwiftUI** · **Jetpack Compose** | O iPhone (47 telas) e o Android (49 telas) |
| **HTML, CSS e JavaScript** | O site, sem etapa de build, com os mesmos menus das apps |

As três plataformas têm as **mesmas camadas com os mesmos nomes** (`UI`,
`DesignSystem`, `Domain`, `Data`), e verificações automáticas comparam uma com
a outra, nome a nome.

<details>
<summary><b>O mapa da base de dados</b>, por domínio</summary>
<br>
<p align="center"><img src="imagens/mapa-da-base.png" alt="O mapa da base de dados" width="100%"></p>
</details>

---

## As telas

As mesmas capturas que estão na App Store e na Google Play. Foram tiradas de uma
base criada só para isso: as sócias são fictícias, os livros estão em domínio
público, e as capas, molduras e fundos foram desenhados pelo próprio projeto.

<p align="center">
  <img src="imagens/iphone-01-home.webp" alt="A Home, com o Quadro de aviso e o calendário do mês" width="160">
  <img src="imagens/iphone-02-leituras.webp" alt="As Leituras do clube" width="160">
  <img src="imagens/iphone-03-resenhas.webp" alt="As resenhas de um livro" width="160">
  <img src="imagens/iphone-04-perfil.webp" alt="Um perfil com moldura e fundo da Encantaria" width="160">
  <img src="imagens/iphone-05-personalizar.webp" alt="Personalizar o perfil" width="160">
</p>
<p align="center">
  <img src="imagens/iphone-06-encantaria.webp" alt="A Encantaria, a loja de molduras e fundos" width="160">
  <img src="imagens/iphone-07-estante.webp" alt="A estante pessoal" width="160">
  <img src="imagens/iphone-08-membros.webp" alt="Membros e o que o clube anda lendo" width="160">
  <img src="imagens/iphone-09-votacao.webp" alt="A votação do livro do mês" width="160">
  <img src="imagens/iphone-10-home-escuro.webp" alt="A Home no modo escuro" width="160">
</p>

<details>
<summary><b>No Android</b>, as mesmas telas com a cara do Material Design</summary>
<br>
<p align="center">
  <img src="imagens/android-01-home.webp" alt="Android: a Home" width="180">
  <img src="imagens/android-02-leituras.webp" alt="Android: as Leituras" width="180">
  <img src="imagens/android-03-resenhas.webp" alt="Android: as resenhas" width="180">
  <img src="imagens/android-04-perfil.webp" alt="Android: o perfil" width="180">
</p>
<p align="center">
  <img src="imagens/android-05-personalizar.webp" alt="Android: Personalizar" width="180">
  <img src="imagens/android-06-encantaria.webp" alt="Android: a Encantaria" width="180">
  <img src="imagens/android-07-membros.webp" alt="Android: Membros" width="180">
  <img src="imagens/android-08-home-escuro.webp" alt="Android: a Home no escuro" width="180">
</p>
</details>

---

## O sistema de design

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/capa-escuro.webp">
  <img src="imagens/capa-claro.webp" alt="Esposas Literárias, o sistema de design" width="960">
</picture>

**A mesma cara nas três plataformas:** o creme e o marrom do papel antigo, um
dourado que é a marca, Playfair Display nos títulos e Lora no texto corrido. As
cores nascem no código do iPhone, e uma verificação automática garante que o
Android e o site usam exatamente as mesmas.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/cores-escuro.webp">
  <img src="imagens/cores-claro.webp" alt="As cores do clube, no modo claro e no escuro" width="880">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/tipos-escuro.webp">
  <img src="imagens/tipos-claro.webp" alt="A escala de tipos" width="880">
</picture>

<table>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-BotaoLargo-escuro.webp">
  <img src="imagens/peca-BotaoLargo-claro.webp" alt="Botão largo" width="420">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-CampoEscrito-escuro.webp">
  <img src="imagens/peca-CampoEscrito-claro.webp" alt="Campo de texto" width="420">
</picture></td>
</tr>
<tr>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-CaixaDeErro-escuro.webp">
  <img src="imagens/peca-CaixaDeErro-claro.webp" alt="Caixa de erro" width="420">
</picture></td>
<td><picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagens/peca-Cartao-escuro.webp">
  <img src="imagens/peca-Cartao-claro.webp" alt="Cartão" width="420">
</picture></td>
</tr>
</table>

São **80 componentes**, cada um com o mesmo nome no iPhone, no Android e no site.

---

<div align="center">

<sub>Feito para quatro amigas que queriam ler juntas e acabaram reunindo mais de 500.</sub>

</div>
