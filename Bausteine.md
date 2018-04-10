# Bausteine

## createSelector
Die Funktion `createSelector` nimmt bis zu acht (#Selector)[_Selector_]-Funktionen als Argument sowie eine _Projector_-Funktion zur Extrahierung und Aggregierung des benötigten Stücks des _state_.

```typescript
function createSelector<State, S1, Result>(
  s1: Selector<State, S1>,
  projector: (S1: S1) => Result
): MemoizedSelector<State, Result>;
```

## createFeatureSelector
Die Funktion `createFeatureSelector` gibt eine Funktion (#createSelector)[`createSelector`] zurück, die
den übergebenen Namen des _feature state_ auflöst und den _feature state_ zurückgibt.

```typescript
createFeatureSelector<T>(
  featureName: string
): MemoizedSelector<object, T> {
  return createSelector(
    (state: any) => state[featureName],
    (featureState: any) => featureState
  );
}
```

## Selector
`Selector` ist ein Interface zur Beschreibung einer Funktion, die einen
State als Argument entgegennimmt und ein Stück dieses States zurückgibt.

```typescript
export interface Selector<T, V> {
  (state: T): V;
}
```
