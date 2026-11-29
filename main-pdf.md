---
context-lang: @(Projekt.contextlang)
title: @(Projekt.title)
subtitle: @(Projekt.subtitle)
cover: images/@(Projekt.pdfCover)
date: @(Monat[heute.month].MMMM) @(heute.year)
git: @(GetShortGITHash "")
author: @(Autor.name)
---

@include "personalwesen.md"

# Glossar
@include "//home/jho64/Dokumente/Unterricht/Allgemein/Glossar/glossar.md"

# Hilfreiche Links
@include "//home/jho64/Dokumente/Unterricht/Allgemein/HilfreicheLinks/wiwi-links.md"

# Mein ceterum censeo
@include "//home/jho64/Dokumente/AllAboutMe/AboutMeText/ceterum-censeo.md"

