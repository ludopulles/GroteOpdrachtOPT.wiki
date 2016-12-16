# Mogelijke Neighborhoods
## Swap neighborhood
1. pak een willekeurige node uit de oplossing
2. Kijk naar frequentie:
3. * indien niet 1, dan is het 2 of 3 (we negeren 4, 5 is er niet). Pak in dit geval een willekeurige andere node op dezelfde dag.
   * indien 1, pak een willekeurige andere node, die frequentie 1 heeft als het niet op dezelfde dag is (en anders maakt het niet uit)
4. Wissel deze om.

grootte: ~n^2, waar n het aantal nodes.

## Move neighborhood
1. Pak een willekeurige node 
2. Haal hem uit de huidige route.
3. Indien frequentie niet 1, plaats hem ergens willekeurig terug op dezelfde dag.
4. Indien 1, plaats hem ergens willekeurig
5. De optie om hem uberhaubt niet ergens te plaatsen mag ook (dus gewoon verwijderen)
6. Optie om een node die je niet hebt toe te voegen kan ook.

Alternatief op 3.: High-freq moving: verplaatst alle 2/3 nodes naar een andere geldige staat

grootte: ~n^2

# Toevoegen nodes met hogere frequentie:
1. kies willekeurig een van de toegestane patronen
2. pak willekeurige routes
3.. indien het doel uberhaubt toevoegen is, dan misschien de beste pakken.

voor toevoegen: we moeten wel zorgen dat we ruimte hebben, dus misschien in de basisoplossing de tijds & capaciteit van de routes beperken, zodat we de vrijheid houden om dingen toe te voegen. Wat ook kan is in willekeurige route stoppen, en als over capaciteit / tijd gewoon een of meer nodes weghalen zodat we weer in tijd zitten.