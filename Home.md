Überlegungen zum Datenmodell von OPUS 4 und seine Implementation. 

Momentan befindet sich die Umsetzung des Datenmodells im **Framework** bzw. mit dem Umstieg auf Laminas und die neue Datenbankanbindung mit Doctrine verschiebt sich die Definition des Datenmodells nach **opus4-common**. Das Framework bzw. in Zukunft **opus4-db** ist dann nur noch für die Implementation der Datenbankanbindung mit MySQL zuständig. Der allgemeine Code für das Datenmodell wird vermutlich später hierher verschoben. Daher werden Informationen zum Datenmodell schon mal hier gesammelt.

