---
title: Distances des déplacements
summary: Paste trips from Excel, get road and air kilometres back. Built for the Terres du Son festival's carbon footprint.
year: 2026
kind: pro-bono
stack: [Astro, TypeScript, Netlify]
url: https://distances-terresduson.netlify.app
repo: https://github.com/ArnaudRinquin/distance-calculator
cover: ../../assets/projects/distances-deplacements/cover.jpg
order: 4
---

[Terres du Son](https://www.terresduson.com) is a music festival near Tours that takes its ecological footprint seriously. Their sustainability team measures the carbon footprint of the festival's travel, and that starts with kilometres.

Last year I made them a simple calculator: postcode in, distance as the crow flies to Monts, the festival's town, with a coefficient per distance band.

This year it goes further. Paste trip rows straight from Excel. Departure and arrival can be an address, a town or a venue, in France or abroad. For each row you get road km and air km, one-way per person, round trip per person and round trip for everyone.

Geocoding guesses. So there's a check step: for each row, see which place each address matched, and pick another one if it's wrong.

![Checking a row: "Palais des Congrès, Nantes" fell back to the town centre](../../assets/projects/distances-deplacements/check.jpg)

Then copy the results back into Excel, or download the full file.

Only free, open services: IGN Géoplateforme, Photon and OpenStreetMap, OSRM for roads. No account, and the table never leaves the browser.
