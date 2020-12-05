# Pierwsza propozycja do przeglądnięcia
1. Szukamy czy jest odpowiedni komponent MaterialUI spełniający nasze zadanie
2. Sprawdzamy czy komponent z MaterialUI:
 * jest podobny do tego co mamy zaimplementować (jak w Figmie) 
 * udostępnia on dodatkowe funkcjonalności, których nie mają wbudowane komponenty Reacta (np. walidację inputu email).
 
3a. Jeśli któryś z warunków z punktu 2 jest spełniony wybieramy komponent z Materiala.    
4a. Komponenty Materiala stylujemy w tym samym folderze co komponent, w pliku o nazwie [nazwaKomponentuZMateriala]-style.ts 
3b. Jeśli żaden z warunków nie jest spełniony to piszemy swój komponent nie używając materiala np. jak dla Buttona: 
```
export default function Button(options: ButtonOptions): JSX.Element {
    return <button {...rest} ref={ref} className={`btn btn-${variant}`} />;
  }
);
```
4b. Tworzymy styl do komponentu w pliku scss o nazwie _{nazwaKomponentu}.scss. 
5. Jeśli komponent jest często używany w aplikacji to umieszczamy go w osobnym folderze w common-components.  