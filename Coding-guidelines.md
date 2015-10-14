## In General

Make it easier to review

* Keep method [cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity) below 5.
* Keep methods short, below 20 lines

## Naming

* Use meaningful method and variable names
* Keep referring to media types as mimetype, so that people woring on core understand what it means

## PHP

### short-circuit evaluation

PHP uses a [short-circuit evaluation](https://en.wikipedia.org/wiki/Short-circuit_evaluation) technique when looking at conditions

```
if (conditionA && conditionB)
```

If conditionA is false, conditionB will never be tested.

### Cache

When searching in a storage's cache, you can't limit the scope to a specific path, the cache will look in the entire storage.

## Javascript

Be very careful when working on the slideshow as the code and the CSS is being injected in the Files app and there could be side effects. Use the proper namespace and encapsulation.

## Translations

### Concatenated string cannot be processed by the l10n tools

#### Wrong

```
t('gallery',"This is my very long" +
" string, that I want to split");
```

#### Correct

```
t('gallery',"This is my very long string, that I want to split");
```