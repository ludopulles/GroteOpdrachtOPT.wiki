# Mogelijke Neighborhoods
## Swap neighborhood
1. pak een willekeurige node uit de oplossing
2. Kijk naar frequentie:
3. * indien niet 1, dan is het 2 of 3 (we negeren 4, 5 is er niet). Pak in dit geval een willekeurige andere node op dezelfde dag.
   * indien 1, pak een willekeurige andere node, die frequentie 1 heeft als het niet op dezelfde dag is (en anders maakt het niet uit)
4. Wissel deze om.

grootte: ~n^2, waar n het aantal nodes.