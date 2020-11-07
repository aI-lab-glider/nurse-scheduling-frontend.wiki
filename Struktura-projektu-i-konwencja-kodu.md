### Pliki
Dajemy nazwy plikom w kebab-case'ie.
Typy plików:
- helper - zgrupowane są statyczne metody, niepasujące do logiki/modelu
- model - interfejsy, klasy abstrakcyjne, enumy, stałe  
- component - posiada swój lokalny stan. Jeśli stan lokalny wpływa na stan globalny to wywołuje funkcje z logiki, która zmienia 
- logic - funkcje które pracują ze stanem

### Funkcje
Nie definiujemy funkcji jako funkcji strzałkowe.
```javascript
// Bad
const foo = () => console.log('Foo');

// Good
function foo() {
    console.log('Foo');
}

// Also good
functionThatAcceptsCallbackAsParameter(()=> {
    console.log('Callback');
})
```