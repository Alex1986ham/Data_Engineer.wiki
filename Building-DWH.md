1. Es werden Daten aus unterschiedlichen Quellen in einem 3NF DWH zusammengefasst.
2. Anschließend werden Abfragen für unterschiedliche Use-Cases generiert. Diese Abfragen beinhalten Fakten- und Dimensionstabellen.
3. Anschließend werden mehrerer diese Abfragen, bzw. Views oder Tabellen zu einem OLAP-Cube aggregiert.

OLAP Roll-Up: Sum up the sales of each city by Country
OLAP Drill-Down: Decompse the sales of each city into smaller districts.
OLAP-Dice: Same dimensions but computing a sub-cube by restricting, some of the of the dimensions ([FEB,MAR]) and [Avantar,Batman].
OLAP-Slice: Reducing N dimensions to N-1 dimensions by restricting one dimension to a single value.