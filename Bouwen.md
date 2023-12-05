## Custom properties 
> Hieronder heb ik alvast een begin gemaakt aan de custom properties 

### Kleuren 🎨 
In de css hieronder heb ik de kleuren van de style guide toegevoegd als custom properties 
```css 

:root{
    /* Colors */ 
    --background-color: #272932 ;
    --background-color2: #383A47; 
    --primairy-color : #947EB0  ; 
    --secondary-color : #519879 ;
    --accent-color : #FB8B24; 

body{
    background-color: var(--background-color);
    color: var(--text-color);
    font-family: var(--regular-font);
}

```
### Fonts / Tekst 🔠 
In de css hieronder heb ik de fonts toegevoegd van de style guide als custom properties.
``` css
/* Font */ 
    --bold-font: 'HaltonBold', sans-serif;
    --semiBold-font:  'Light', sans-serif; 
    --regular-font: 'HaltonRegular', sans-serif; 
    --light-font : 'HaltonLight', sans-serif; 

    --text-color : #ECF8F8;

```

### Loading in Fonts 🔋 

Naast het toevoegen van custom properties heb ik ook een speciale font ('Halton') gedownload en klaar gemaakt voor gebruik. Zie hieronder de CSS die ik heb gebruikt. 

``` css

/* Load in fonts */ 
@font-face {
    font-family: 'HaltonBold';
    src: url('/font/Halton/Halton-bold.ttf');
}
@font-face {
    font-family: 'HaltonSemiBold';
    src: url('/font/Halton/Halton-semi-bold.ttf');
}
@font-face {
    font-family: 'HaltonRegular';
    src: url('/font/Halton/Halton-regular.ttf');
}
@font-face {
    font-family: 'HaltonLight';
    src: url('/font/Halton/Halton-light.ttf');
}

``` 