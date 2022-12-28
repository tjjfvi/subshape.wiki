1. **Why do we use `T extends T` everywhere? Doesn't this case always resolve to true?**

`T extends T` forces the type resolution to use a [distributive conditional type](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html#distributive-conditional-types) for arrays. i.e. it will output `string[] | number[]` instead of `(string | number)[]`.