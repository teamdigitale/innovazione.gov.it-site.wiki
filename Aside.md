L'aside viene mostrata in due versioni diverse, una per desktop ed una per mobile.

Mentre per la parte desktop l'aside è in `position: sticky` nella colonna sinistra, l'aside per mobile si posiziona come un *accordion* in `position: sticky` sopra il corpo dell'articolo, e rimane fissa in alto quando scrolliamo.


Nonostante la doppia implementazione, esiste un solo partial per questo componente, dove differenziamo *mobile* da *desktop*.

Questo componente viene inserito in diversi contesti, per esempio nell'indice delle categorie come negli articoli. Questo rende necessario che nel partial ci sia un po' di logica per gestire le diverse pagine dove inseriremo questo componente.

