# tegoz examples

Worked examples for tegoz: each one shows a small input with a sha1 watch problem and the exact report it produces.

## Example 1

```
$ tegoz sample1.txt
tegoz: digest 1: warn (sha1 watch)
```

Exit status: 1.

## Example 2

```
$ tegoz sample2.txt
tegoz: digest 2: warn (sha1 watch)
```

Exit status: 1.

## Example 3

```
$ tegoz sample3.txt
tegoz: digest 3: ok (sha1 watch)
```

Exit status: 0.

