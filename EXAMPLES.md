# wenet examples

Worked examples for wenet: each one shows a small input with a salt score problem and the exact report it produces.

## Example 1

```
$ wenet sample1.txt
wenet: digest 1: warn (salt score)
```

Exit status: 1.

## Example 2

```
$ wenet sample2.txt
wenet: digest 2: warn (salt score)
```

Exit status: 1.

## Example 3

```
$ wenet sample3.txt
wenet: digest 3: ok (salt score)
```

Exit status: 0.

