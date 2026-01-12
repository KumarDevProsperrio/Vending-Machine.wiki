<I> : Interface
<C> : Class

<I> User (name, email, password)
       |- <C> Customer
       |- <C> Admin

<I> DataBase (create(), read(), update(), delete())
           |- <C> MySql
           |- ...others based on requirement

<I> Items
        |- <C> Drinks
        |- <C> Snacks

<C> Vending Machine (totalAmnt, capacity, ...)

<C> Drinks (capacity, price)
<C> Customer 
<C> Admin


          