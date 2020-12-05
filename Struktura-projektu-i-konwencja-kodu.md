### Pliki
Dajemy nazwy plikom w kebab-case'ie.
Typy plików:
- helper - zgrupowane są statyczne metody, niepasujące do logiki/modelu
- model - interfejsy, klasy abstrakcyjne, enumy, stałe, klasy które nie pracują ze stanem aplikacji i nie są helperami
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
### Komponenty
1. Używamy komponentów funkcyjnych.
2. Nazwy komponentów złożonych z wielu komponentów mają zawierać w sobie słówko Component np. ScheduleComponent dla komponentów prostych nie trzeba tego określać np. Button, Toolbar, RouteButtons, Header
3. Opcje przekazujemy przy pomocy interaface'ów o nazwie [nazwaKomponentu]Options
```typescript

interface ExampleOptions {
  name: string;
}

export default function Example({ name }: ExampleOptions): JSX.Element {
  return (
    <>
      <h1>{name}</h1>
    </>
  );
}

```
