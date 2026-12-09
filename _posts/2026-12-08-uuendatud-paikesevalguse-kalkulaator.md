---
layout: post
title: "Nüüd on päikesevalguse kalkulaator serverivaba"
date: 2026-12-08
categories:
  - "eesti-keeles"
tags:
  - "eesti"
  - "r"
  - "rakendus"
  - "shiny"
image: "/assets/images/apps/paike2.png"
---

2018\. aastal arutati meedias kellakeeramisest loobumist. Sellega kaasnes küsimus: kas Eesti peaks jääma püsivalt suve- või talveajale?

Tahtsin ka oma sõna sekka öelda, seega tegin R-i ja Shinyga lihtsa kalkulaatori. Sellega saab arvutada, kas püsiv suve- või talveaeg annaks sulle aasta jooksul rohkem valget aega. Tutvustav postitus asub [siin](https://annegrete.ee/blog/2018/11/lopetame-kellakeeramise-kas-sa-voidad-sellest/).

Kasutamine on lihtne: vali 12 linna hulgast endale lähim, sisesta oma tavapärane ärkamis- ja magamaminekuaeg ning vaata tulemusi. Arvutused põhinevad 2018. aasta päikesetõusu- ja päikeseloojanguaegadel.

Kalkulaatori abil sain kinnitust, et mina toetan suveajale jäämist. Tartus 7.30 ärgates ja 23.30 magama minnes võidaksin püsivale suveajale jäädes aastas 21 tundi valget aega. Püsivale talveajale jäädes kaotaksin aga 209 tundi.

Suvel kolisin rakenduse oma serverist shinyapps.io-sse. Nüüd tegin järgmise uuenduse: rakendus töötab tänu shinylive-paketile täielikult brauseris. Eraldi R-serverit pole enam vaja — arvutused tehakse külastaja seadmes.

Rakenduse andmemaht on väike ja andmed on avalikud, mistõttu sobib siin kasutada brauseripõhist lahendust. Brauseris töötamiseks laaditakse andmed kasutaja seadmesse, kus neid saab ka vaadata ja alla laadida. Tundlikke alusandmeid sisaldava rakenduse jaoks selline lahendus ei sobiks, isegi kui neid andmeid rakenduse kasutajaliideses ei kuvata.

Et rakendus laadiks ja töötaks kiiremini, lihtsustasin ka andmeid ja koodi:

- salvestasin ettevalmistatud andmed kompaktsesse RDS-faili;
- jagasin andmed linnade kaupa juba rakenduse käivitamisel;
- asendasin kuupäevaga seotud kellaajad arvudega, mis näitavad minuteid südaööst;
- koondasin korduva joonistamiskoodi ühte funktsiooni ja panin rakenduse joonistama ainult parajasti valitud graafikut;
- vähendasin pakettide arvu, kasutades rohkem baas-R-i võimalusi — alles jäi ainult Shiny.

Seejärel eksportisin rakenduse shinylive-paketiga. Kuna minu koduleht kasutab juba GitHub Pagesi, piisas eksporditud failide lisamisest kodulehe repositooriumi.

Esimene laadimine on endiselt veidi aeglane, kuid rakenduse vähest kasutust arvestades on see piisavalt hea. Tänu ChatGPT abile läks kogu protsess kiiresti ja sujuvalt.

Uuendatud kalkulaatorit saad proovida siin all või [avada eraldi lehel](https://annegrete.ee/paike/).

<iframe src="https://annegrete.ee/paike/" title="Päikesevalguse kalkulaator" width="100%" height="850" loading="lazy" style="border: 0;"></iframe>
