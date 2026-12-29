---
layout: page
title: Datenschutz
permalink: /datenschutz/
description: Auf apps.zinit.ch werden keine Daten erfasst.
---

Stand: 29. Dezember 2026

## Kurz gesagt

**Wir erfassen auf dieser Website keine Daten.** Es gibt keine Cookies, keine Analyse- oder
Tracking-Dienste, keine Werbung, keine Formulare und keine Konten.

## Hosting

Die Website liegt bei GitHub Pages, einem Dienst der GitHub, Inc. (USA). Beim Aufruf einer Seite
speichert GitHub aus Sicherheitsgründen die IP-Adresse. Wir haben auf diese Angaben keinen Zugriff
und werten nichts aus.

## Wenn du uns schreibst

Schreibst du uns eine E-Mail, verwenden wir deine Adresse und deine Angaben nur, um dir zu antworten.

## Apps

Für die Apps gelten eigene Datenschutzerklärungen:
{% assign apps = site.apps | sort: "order" %}
{% for a in apps %}{% if a.privacy_url %}
- [{{ a.name }}]({{ a.privacy_url | relative_url }})
{%- endif %}{% endfor %}

## Kontakt

Verantwortlich für diese Website ist zinit. Fragen zum Datenschutz beantworten wir unter
<{{ site.contact_email }}>.
