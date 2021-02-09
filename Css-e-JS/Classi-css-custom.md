# Classi CSS custom: .mid-

Per quanto possibile sono state usate le classi disbonibili su Bootstrap Italia.

In alcuni casi si è resa necessaria la creazioni di alcune classi ad-hoc. Per rendere visibile questa differenza, le classi dedicate al progetto sono state nominate cn un prefisso `.mid-`, seguito dal nome: `.mid-caption .mid-search` ecc.

I file sono tutti in formato `.scss`e si trovano nella directory `source/stylesheets/custom/`

È stato usato il formato [BEM](http://getbem.com/) con le seguenti convenzioni:

- **Block**: il nome può contenere singoli dash `.mid-card-caption`
- **Element**: doppio __underscore per separare il blocco dagli elementi: `.mid-card-caption__label`
- **Modifier**: doppio --dash: `.mid-card-caption__label--success`
