# Notes
- les hooks permerttent d'executer du code a un moment precis du cycle de vie du composant (created, mounted ...)
- les slots permetent de passer des données depuis l'html
    - il y a les slots non nomé, nomé et slot avec porté v-slot="nom" || #nom

v-bind:src ||  :src
v-on:click ||  @click
v-slot:nom || #nom

- pour les transition
    - `.nomclass-enter-from || .v-enter-from`,`.nomclass-leave-to`,`.nomclass-enter-active`,`.nomclass-leave-active`,`nomclass-move`
- `enter-active-class=""` & `leave-active-class=""` affecte des class particuiere lorsqu'on l'element devient visible et lorsqu'il devinent invisible s'utilise generalement avec des style externe [animated style](https://animate.style/)

- La classe `.router-link-active` peut permetre de modifier le style du lien actif
- Il existe trois tyle de navigation guard
    - global (`beforeEach`)
    - par route (`beforeEnter` defini directement au niveau des attributs de la route)
    - par composant (ce definis directement dans la composant au travers des attributs tel que `beforeRouterEnter`,`beforeRouterUpdate` )  
A noter que les naviguation guard prenent en general 2 a 3 parametre   
`to` : la route ou on veut aller  
`from` : la route de laquel on vient  
`next` : la fonction de validation de transition entre les routes

``` html
<router-view v-slot="{Component}">
    <transition name="tr" mode="out-in">
        <component :is="Component"></component>
    </transition>
</router-view>
```

- composante fonctionnel 
    - const Composant = (`props`, `context`) => { ... }
``` 
context.attrs     // Attributs non déclarés comme props
context.slots     // Slots (par défaut et nommés)
context.emit      // Pour émettre des événements
```
Dans les composante fonctionnel, `$` et `this` ne sont plus accesible on ne fait plus `render` juste `return`

-   ``` js
    //commposant standard (avec template)
    const Art = {
    template: `<div>
        <header><slot name='titre'></slot></header>
        <main><slot></slot></main>
        <footer><slot name='bas'></slot></footer>
        </div>`
    };
    ```
    ---
- ``` js
    //commposant standard (sans template)
    const Titre = {
    props: ['niveau'],
    render(){
            const tag = `h${this.niveau}`;
            return h(tag,this.$slots.default())
        }
    }
    ``` 
    ---  
- ``` js
    //commposant fonctionnel
    const {h} = Vue;
    const Bouton = (props,context)=>{
        return h('button','click me')
    }
    ```