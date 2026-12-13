# Georgia Cities Guide: rules for every automated run

Site = index.html + cities.json. Never change index.html unless a task says so.

## City schema (cities.json, same keys as existing entries)
id (slug), n[ka,en,ru], lon, lat, e (emoji), r[ka,en,ru] region, loc[], h[] history (1-2 sentences),
s[] sights [[ka,en,ru],...], f[] dishes, w[] where to eat [[name,[ka,en,ru note]]], p[] people/traditions,
how[ka,en,ru] how to get there (from Tbilisi and nearest big city, transport type), when[ka,en,ru] best time to visit,
photos[] {url, credit, license, page}, sources[] (URLs).

## Hard rules
1. Every fact must come from a source you actually opened (Wikipedia, official tourism/government sites). Put the URL in sources[]. If you cannot verify a fact, leave it out.
2. Restaurants (w): only places confirmed on at least one reliable page (official site, maps listing, reputable guide). Never invent. If unsure use w:[].
3. Photos: ONLY from commons.wikimedia.org with license CC0, public domain, CC BY or CC BY-SA. url = direct upload.wikimedia.org link, credit = author, license = license name, page = Commons file page. 3-5 photos per city (landscape, landmark, food, culture). No other sites.
4. All text in Georgian, English and Russian. Keep sentences short and neutral. No ads, no opinions like "best".
5. Coordinates must be accurate (check Wikipedia).
6. Validate JSON before finishing.

## Map links
Sights s[] items may have a 4th element: a precise Google Maps search text (e.g. "Martvili Canyon Georgia"). Where to eat w[] items may have a 3rd element with the same purpose. The site builds the map link itself; give the 4th/3rd element when the plain name is ambiguous.
## Completeness
Every city needs: how, when, 3-5 photos, sources. Missing ones are backfilled one city per run.
