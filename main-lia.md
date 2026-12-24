<!--
author: @(Autor.name)
email: @(Autor.mail)
language: @(Projekt.shortlang)
title: @(Projekt.title)
subtitle: @(Projekt.subtitle)
www_cover: @(Projekt.wwwCover)
date: @(Monat[heute.month].MMMM) @(heute.year)
version: @(GetShortGITHash "")
icon: images/@(Projekt.icon)
date: @(Monat[heute.month].MMMM) @(heute.year)
link: css/jhoLia.css
logo: images/@(Projekt.logo)
wilhelm1: https://de.wikipedia.org/wiki
-->


@include "lia-titelseite.md"
@include "muster-firma.md"


@include "personalwesen.md"


## Formelsammlung

@include "//home/jho64/Dokumente/Unterricht/Allgemein/Formelsammlung/formeln-lia.md"

## Glossar
@include "//home/jho64/Dokumente/Unterricht/Allgemein/Glossar/glossar.md"

## Hilfreiche Links
@include "//home/jho64/Dokumente/Unterricht/Allgemein/HilfreicheLinks/wiwi-links.md"

## Mein ceterum censeo

@include "//home/jho64/Dokumente/AllAboutMe/AboutMeText/ceterum-censeo.md"
