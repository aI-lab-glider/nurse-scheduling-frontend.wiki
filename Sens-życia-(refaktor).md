1. Reguła na sprawdzenie nieobowiązkowych klamr (https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-curly-brace-presence.md)
2. Usunięcie `component` z nazw komponentów (`ShcedulePageComponent` -> `SchedulePage`)
3. Zmienić interakcję ze stanem: to że teraz używamy typ ActionModel<TPayload> nie jest najlepsze, bo za każdym razem musimy pisać ten `as`. O wiele lepiej będzie zrobić to na zasadzie kodów i typów:
```ts
export type Payload = NewSchedulePaload | ErrorsPayload;

interface NewSchedulePaload {
   type: "New schedule",
   payload: ....
}

interface ErrorsPayload {
    type: "Errors", 
    payload: .....
}
```
4. Przenieść trzy componenty do jednego, bo przyjmują podobne propsy i nigdy nie będą używane jako osobne: `NameTable`, `SummaryTable`, `ShiftTable`
5. Zmienić `Options` na `Props`?
6. Dodać `page` zamiast `component` do komponentów które są stronami
7. Zmienić lokalizację `WorkerDrawerComponent`
