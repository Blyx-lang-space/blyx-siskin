## Find a funding gap inside an otherwise positive cash schedule

Returns [closing balance, low-water balance, first deficient period, deficient periods, period-end funding gap]. Flows must be in date order. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `siskin-demo.blyx`.
2. Type `blyx-siskin-demo` and select **Siskin — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
25
-5
0
2
15
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-siskin)
