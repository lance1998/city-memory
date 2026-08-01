## 2024-07-13 - [O(N*M) loop lookup anti-pattern]
**Learning:** In the codebase, it is a common performance anti-pattern to use `DB.memories.find(...)` inside iteration loops such as `this.markers.forEach` or `fragments.forEach`. This results in an O(N*M) time complexity, where N is the number of loops and M is the size of the database.
**Action:** When working on optimization, convert these loop lookups by pre-calculating a lookup Map like `const memoryMap = new Map(DB.memories.map(m => [m.id, m]));` before the loop. This changes the time complexity to O(N+M) and is especially crucial for frequently called functions like scroll, zoom or render functions.
## 2024-07-28 - [Nested Iteration over Database arrays inside DOM Layer Iteration]
**Learning:** Found an extremely costly O(N*M*K) operation inside `js/p1-enhance.js`'s `collect()` function where iterating over map layers (using `app.markerLayer.eachLayer`) nested an array lookup (`DB.memories.find`) AND a nested iteration over an array of arrays (`DB.chinaCities.forEach` -> `landmarks.forEach`). This significantly degraded performance especially when the number of map layers increased.
**Action:** When working on Leaflet/Map layer iteration methods like `eachLayer`, avoid placing database lookups inside the loop. Instead, hoist the lookups into pre-calculated hash maps (`memMap`, `landmarkMap`) beforehand to change the complexity from O(L * (M + C * LM)) to a much faster linear O(M + C * LM + L).

## 2024-08-01 - [O(N*M) loop lookup in getMemById anti-pattern]
**Learning:** Found an O(N*M) nested loop lookup inside `getMemById` in `js/p2-enhance.js` and `js/p3-album.js`. This function was frequently called inside Leaflet map layer loops like `eachLayer`.
**Action:** Caching the dictionary structure inside `getMemById` reduces the overhead of repeatedly looping over `DB.memories` and `DB.chinaCities`.
