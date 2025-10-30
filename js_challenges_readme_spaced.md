# JavaScript Mega Challenge – 150 Tasks

_Generated on 2025-09-13T12:21:47.613573Z_


## Beginner (50)


### 1. Add two numbers 1 and 3.

**Code**
```js
const a = 1, b = 3;
console.log(a + b);
```

**Output**
```text
4
```


### 2. Compute the sum of integers from 1 to 5.

**Code**
```js
let sum = 0;
for (let i = 1; i <= 5; i++) sum += i;
console.log(sum);
```

**Output**
```text
15
```


### 3. Check if 5 is even.

**Code**
```js
const n = 5;
console.log(n % 2 === 0);
```

**Output**
```text
false
```


### 4. Reverse the string 'level'.

**Code**
```js
const s = 'level';
console.log(s.split('').reverse().join(''));
```

**Output**
```text
level
```


### 5. Find the larger of 10 and 11.

**Code**
```js
const a = 10, b = 11;
console.log(Math.max(a, b));
```

**Output**
```text
11
```


### 6. Sum the array [1, 2, 3, 4, 5, 6].

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.reduce((a, b) => a + b, 0));
```

**Output**
```text
21
```


### 7. Check if 'hello' is a palindrome.

**Code**
```js
const s = 'hello';
const r = s.split('').reverse().join('');
console.log(s === r);
```

**Output**
```text
false
```


### 8. Count vowels in 'beautiful day'.

**Code**
```js
const s = 'beautiful day';
const count = [...s].filter(c => 'aeiou'.includes(c)).length;
console.log(count);
```

**Output**
```text
6
```


### 9. Compute factorial of 7.

**Code**
```js
let n = 7, f = 1;
for (let i = 2; i <= n; i++) f *= i;
console.log(f);
```

**Output**
```text
5040
```


### 10. Remove duplicates from [10, 11, 11, 12].

**Code**
```js
const arr = [10, 11, 11, 12];
console.log([...new Set(arr)]);
```

**Output**
```text
[10, 11, 12]
```


### 11. Add two numbers 11 and 13.

**Code**
```js
const a = 11, b = 13;
console.log(a + b);
```

**Output**
```text
24
```


### 12. Compute the sum of integers from 1 to 15.

**Code**
```js
let sum = 0;
for (let i = 1; i <= 15; i++) sum += i;
console.log(sum);
```

**Output**
```text
120
```


### 13. Check if 15 is even.

**Code**
```js
const n = 15;
console.log(n % 2 === 0);
```

**Output**
```text
false
```


### 14. Reverse the string 'level'.

**Code**
```js
const s = 'level';
console.log(s.split('').reverse().join(''));
```

**Output**
```text
level
```


### 15. Find the larger of 30 and 31.

**Code**
```js
const a = 30, b = 31;
console.log(Math.max(a, b));
```

**Output**
```text
31
```


### 16. Sum the array [1, 2, 3, 4, 5, 6].

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.reduce((a, b) => a + b, 0));
```

**Output**
```text
21
```


### 17. Check if 'hello' is a palindrome.

**Code**
```js
const s = 'hello';
const r = s.split('').reverse().join('');
console.log(s === r);
```

**Output**
```text
false
```


### 18. Count vowels in 'beautiful day'.

**Code**
```js
const s = 'beautiful day';
const count = [...s].filter(c => 'aeiou'.includes(c)).length;
console.log(count);
```

**Output**
```text
6
```


### 19. Compute factorial of 5.

**Code**
```js
let n = 5, f = 1;
for (let i = 2; i <= n; i++) f *= i;
console.log(f);
```

**Output**
```text
120
```


### 20. Remove duplicates from [20, 21, 21, 22].

**Code**
```js
const arr = [20, 21, 21, 22];
console.log([...new Set(arr)]);
```

**Output**
```text
[20, 21, 22]
```


### 21. Add two numbers 21 and 23.

**Code**
```js
const a = 21, b = 23;
console.log(a + b);
```

**Output**
```text
44
```


### 22. Compute the sum of integers from 1 to 25.

**Code**
```js
let sum = 0;
for (let i = 1; i <= 25; i++) sum += i;
console.log(sum);
```

**Output**
```text
325
```


### 23. Check if 25 is even.

**Code**
```js
const n = 25;
console.log(n % 2 === 0);
```

**Output**
```text
false
```


### 24. Reverse the string 'level'.

**Code**
```js
const s = 'level';
console.log(s.split('').reverse().join(''));
```

**Output**
```text
level
```


### 25. Find the larger of 50 and 51.

**Code**
```js
const a = 50, b = 51;
console.log(Math.max(a, b));
```

**Output**
```text
51
```


### 26. Sum the array [1, 2, 3, 4, 5, 6].

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.reduce((a, b) => a + b, 0));
```

**Output**
```text
21
```


### 27. Check if 'racecar' is a palindrome.

**Code**
```js
const s = 'racecar';
const r = s.split('').reverse().join('');
console.log(s === r);
```

**Output**
```text
true
```


### 28. Count vowels in 'beautiful day'.

**Code**
```js
const s = 'beautiful day';
const count = [...s].filter(c => 'aeiou'.includes(c)).length;
console.log(count);
```

**Output**
```text
6
```


### 29. Compute factorial of 9.

**Code**
```js
let n = 9, f = 1;
for (let i = 2; i <= n; i++) f *= i;
console.log(f);
```

**Output**
```text
362880
```


### 30. Remove duplicates from [30, 31, 31, 32].

**Code**
```js
const arr = [30, 31, 31, 32];
console.log([...new Set(arr)]);
```

**Output**
```text
[30, 31, 32]
```


### 31. Add two numbers 31 and 33.

**Code**
```js
const a = 31, b = 33;
console.log(a + b);
```

**Output**
```text
64
```


### 32. Compute the sum of integers from 1 to 35.

**Code**
```js
let sum = 0;
for (let i = 1; i <= 35; i++) sum += i;
console.log(sum);
```

**Output**
```text
630
```


### 33. Check if 35 is even.

**Code**
```js
const n = 35;
console.log(n % 2 === 0);
```

**Output**
```text
false
```


### 34. Reverse the string 'level'.

**Code**
```js
const s = 'level';
console.log(s.split('').reverse().join(''));
```

**Output**
```text
level
```


### 35. Find the larger of 70 and 71.

**Code**
```js
const a = 70, b = 71;
console.log(Math.max(a, b));
```

**Output**
```text
71
```


### 36. Sum the array [1, 2, 3, 4, 5, 6].

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.reduce((a, b) => a + b, 0));
```

**Output**
```text
21
```


### 37. Check if 'hello' is a palindrome.

**Code**
```js
const s = 'hello';
const r = s.split('').reverse().join('');
console.log(s === r);
```

**Output**
```text
false
```


### 38. Count vowels in 'beautiful day'.

**Code**
```js
const s = 'beautiful day';
const count = [...s].filter(c => 'aeiou'.includes(c)).length;
console.log(count);
```

**Output**
```text
6
```


### 39. Compute factorial of 7.

**Code**
```js
let n = 7, f = 1;
for (let i = 2; i <= n; i++) f *= i;
console.log(f);
```

**Output**
```text
5040
```


### 40. Remove duplicates from [40, 41, 41, 42].

**Code**
```js
const arr = [40, 41, 41, 42];
console.log([...new Set(arr)]);
```

**Output**
```text
[40, 41, 42]
```


### 41. Add two numbers 41 and 43.

**Code**
```js
const a = 41, b = 43;
console.log(a + b);
```

**Output**
```text
84
```


### 42. Compute the sum of integers from 1 to 45.

**Code**
```js
let sum = 0;
for (let i = 1; i <= 45; i++) sum += i;
console.log(sum);
```

**Output**
```text
1035
```


### 43. Check if 45 is even.

**Code**
```js
const n = 45;
console.log(n % 2 === 0);
```

**Output**
```text
false
```


### 44. Reverse the string 'level'.

**Code**
```js
const s = 'level';
console.log(s.split('').reverse().join(''));
```

**Output**
```text
level
```


### 45. Find the larger of 90 and 91.

**Code**
```js
const a = 90, b = 91;
console.log(Math.max(a, b));
```

**Output**
```text
91
```


### 46. Sum the array [1, 2, 3, 4, 5, 6].

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.reduce((a, b) => a + b, 0));
```

**Output**
```text
21
```


### 47. Check if 'hello' is a palindrome.

**Code**
```js
const s = 'hello';
const r = s.split('').reverse().join('');
console.log(s === r);
```

**Output**
```text
false
```


### 48. Count vowels in 'beautiful day'.

**Code**
```js
const s = 'beautiful day';
const count = [...s].filter(c => 'aeiou'.includes(c)).length;
console.log(count);
```

**Output**
```text
6
```


### 49. Compute factorial of 5.

**Code**
```js
let n = 5, f = 1;
for (let i = 2; i <= n; i++) f *= i;
console.log(f);
```

**Output**
```text
120
```


### 50. Remove duplicates from [50, 51, 51, 52].

**Code**
```js
const arr = [50, 51, 51, 52];
console.log([...new Set(arr)]);
```

**Output**
```text
[50, 51, 52]
```


## Intermediate (50)


### 1. Square each element in [1, 2, 3] using map.

**Code**
```js
const arr = [1, 2, 3];
console.log(arr.map(x => x * x));
```

**Output**
```text
[1, 4, 9]
```


### 2. Filter even numbers using filter.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.filter(x => x % 2 === 0));
```

**Output**
```text
[2, 4, 6]
```


### 3. Reduce to product of all numbers.

**Code**
```js
const arr = [1, 2, 3, 4];
console.log(arr.reduce((a, b) => a * b, 1));
```

**Output**
```text
24
```


### 4. Clone an object with spread.

**Code**
```js
const obj = {"name": "Ada", "role": "dev"};
const copy = { ...obj };
console.log(copy);
```

**Output**
```text
{"name": "Ada", "role": "dev"}
```


### 5. Merge arrays of objects by id (override duplicates).

**Code**
```js
const a = [{ id: 1, n: 'a' }, { id: 2, n: 'b' }];
const b = [{ id: 2, n: 'B' }, { id: 3, n: 'c' }];
const map = new Map(a.map(o => [o.id, o]));
for (const o of b) map.set(o.id, o);
console.log([...map.values()]);
```

**Output**
```text
[{"id": 1, "n": "a"}, {"id": 2, "n": "B"}, {"id": 3, "n": "c"}]
```


### 6. Flatten one level of a nested array.

**Code**
```js
const arr = [1, [2, 3], [4, [5]]];
console.log(arr.flat());
```

**Output**
```text
[1, 2, 3, 4, [5]]
```


### 7. Chunk an array into size 3.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6, 7], size = 3;
const out = [];
for (let i = 0; i < arr.length; i += size) out.push(arr.slice(i, i + size));
console.log(out);
```

**Output**
```text
[[1, 2, 3], [4, 5, 6], [7]]
```


### 8. Lowercase a string and remove spaces.

**Code**
```js
const s = 'Hello WORLD';
console.log(s.toLowerCase().replace(/\s+/g, ''));
```

**Output**
```text
helloworld
```


### 9. Build a frequency map with reduce.

**Code**
```js
const arr = [1, 2, 2, 3, 3, 3];
const freq = arr.reduce((m, n) => (m[n] = (m[n] || 0) + 1, m), {});
console.log(freq);
```

**Output**
```text
{"1": 1, "2": 2, "3": 3}
```


### 10. Sort by string length.

**Code**
```js
const arr = ['apple', 'kiwi', 'banana'];
arr.sort((a, b) => a.length - b.length);
console.log(arr);
```

**Output**
```text
["kiwi", "apple", "banana"]
```


### 11. Square each element in [11, 12, 13] using map.

**Code**
```js
const arr = [11, 12, 13];
console.log(arr.map(x => x * x));
```

**Output**
```text
[121, 144, 169]
```


### 12. Filter even numbers using filter.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.filter(x => x % 2 === 0));
```

**Output**
```text
[2, 4, 6]
```


### 13. Reduce to product of all numbers.

**Code**
```js
const arr = [1, 2, 3, 4];
console.log(arr.reduce((a, b) => a * b, 1));
```

**Output**
```text
24
```


### 14. Clone an object with spread.

**Code**
```js
const obj = {"name": "Ada", "role": "dev"};
const copy = { ...obj };
console.log(copy);
```

**Output**
```text
{"name": "Ada", "role": "dev"}
```


### 15. Merge arrays of objects by id (override duplicates).

**Code**
```js
const a = [{ id: 1, n: 'a' }, { id: 2, n: 'b' }];
const b = [{ id: 2, n: 'B' }, { id: 3, n: 'c' }];
const map = new Map(a.map(o => [o.id, o]));
for (const o of b) map.set(o.id, o);
console.log([...map.values()]);
```

**Output**
```text
[{"id": 1, "n": "a"}, {"id": 2, "n": "B"}, {"id": 3, "n": "c"}]
```


### 16. Flatten one level of a nested array.

**Code**
```js
const arr = [1, [2, 3], [4, [5]]];
console.log(arr.flat());
```

**Output**
```text
[1, 2, 3, 4, [5]]
```


### 17. Chunk an array into size 3.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6, 7], size = 3;
const out = [];
for (let i = 0; i < arr.length; i += size) out.push(arr.slice(i, i + size));
console.log(out);
```

**Output**
```text
[[1, 2, 3], [4, 5, 6], [7]]
```


### 18. Lowercase a string and remove spaces.

**Code**
```js
const s = 'Hello WORLD';
console.log(s.toLowerCase().replace(/\s+/g, ''));
```

**Output**
```text
helloworld
```


### 19. Build a frequency map with reduce.

**Code**
```js
const arr = [1, 2, 2, 3, 3, 3];
const freq = arr.reduce((m, n) => (m[n] = (m[n] || 0) + 1, m), {});
console.log(freq);
```

**Output**
```text
{"1": 1, "2": 2, "3": 3}
```


### 20. Sort by string length.

**Code**
```js
const arr = ['apple', 'kiwi', 'banana'];
arr.sort((a, b) => a.length - b.length);
console.log(arr);
```

**Output**
```text
["kiwi", "apple", "banana"]
```


### 21. Square each element in [21, 22, 23] using map.

**Code**
```js
const arr = [21, 22, 23];
console.log(arr.map(x => x * x));
```

**Output**
```text
[441, 484, 529]
```


### 22. Filter even numbers using filter.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.filter(x => x % 2 === 0));
```

**Output**
```text
[2, 4, 6]
```


### 23. Reduce to product of all numbers.

**Code**
```js
const arr = [1, 2, 3, 4];
console.log(arr.reduce((a, b) => a * b, 1));
```

**Output**
```text
24
```


### 24. Clone an object with spread.

**Code**
```js
const obj = {"name": "Ada", "role": "dev"};
const copy = { ...obj };
console.log(copy);
```

**Output**
```text
{"name": "Ada", "role": "dev"}
```


### 25. Merge arrays of objects by id (override duplicates).

**Code**
```js
const a = [{ id: 1, n: 'a' }, { id: 2, n: 'b' }];
const b = [{ id: 2, n: 'B' }, { id: 3, n: 'c' }];
const map = new Map(a.map(o => [o.id, o]));
for (const o of b) map.set(o.id, o);
console.log([...map.values()]);
```

**Output**
```text
[{"id": 1, "n": "a"}, {"id": 2, "n": "B"}, {"id": 3, "n": "c"}]
```


### 26. Flatten one level of a nested array.

**Code**
```js
const arr = [1, [2, 3], [4, [5]]];
console.log(arr.flat());
```

**Output**
```text
[1, 2, 3, 4, [5]]
```


### 27. Chunk an array into size 3.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6, 7], size = 3;
const out = [];
for (let i = 0; i < arr.length; i += size) out.push(arr.slice(i, i + size));
console.log(out);
```

**Output**
```text
[[1, 2, 3], [4, 5, 6], [7]]
```


### 28. Lowercase a string and remove spaces.

**Code**
```js
const s = 'Hello WORLD';
console.log(s.toLowerCase().replace(/\s+/g, ''));
```

**Output**
```text
helloworld
```


### 29. Build a frequency map with reduce.

**Code**
```js
const arr = [1, 2, 2, 3, 3, 3];
const freq = arr.reduce((m, n) => (m[n] = (m[n] || 0) + 1, m), {});
console.log(freq);
```

**Output**
```text
{"1": 1, "2": 2, "3": 3}
```


### 30. Sort by string length.

**Code**
```js
const arr = ['apple', 'kiwi', 'banana'];
arr.sort((a, b) => a.length - b.length);
console.log(arr);
```

**Output**
```text
["kiwi", "apple", "banana"]
```


### 31. Square each element in [31, 32, 33] using map.

**Code**
```js
const arr = [31, 32, 33];
console.log(arr.map(x => x * x));
```

**Output**
```text
[961, 1024, 1089]
```


### 32. Filter even numbers using filter.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.filter(x => x % 2 === 0));
```

**Output**
```text
[2, 4, 6]
```


### 33. Reduce to product of all numbers.

**Code**
```js
const arr = [1, 2, 3, 4];
console.log(arr.reduce((a, b) => a * b, 1));
```

**Output**
```text
24
```


### 34. Clone an object with spread.

**Code**
```js
const obj = {"name": "Ada", "role": "dev"};
const copy = { ...obj };
console.log(copy);
```

**Output**
```text
{"name": "Ada", "role": "dev"}
```


### 35. Merge arrays of objects by id (override duplicates).

**Code**
```js
const a = [{ id: 1, n: 'a' }, { id: 2, n: 'b' }];
const b = [{ id: 2, n: 'B' }, { id: 3, n: 'c' }];
const map = new Map(a.map(o => [o.id, o]));
for (const o of b) map.set(o.id, o);
console.log([...map.values()]);
```

**Output**
```text
[{"id": 1, "n": "a"}, {"id": 2, "n": "B"}, {"id": 3, "n": "c"}]
```


### 36. Flatten one level of a nested array.

**Code**
```js
const arr = [1, [2, 3], [4, [5]]];
console.log(arr.flat());
```

**Output**
```text
[1, 2, 3, 4, [5]]
```


### 37. Chunk an array into size 3.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6, 7], size = 3;
const out = [];
for (let i = 0; i < arr.length; i += size) out.push(arr.slice(i, i + size));
console.log(out);
```

**Output**
```text
[[1, 2, 3], [4, 5, 6], [7]]
```


### 38. Lowercase a string and remove spaces.

**Code**
```js
const s = 'Hello WORLD';
console.log(s.toLowerCase().replace(/\s+/g, ''));
```

**Output**
```text
helloworld
```


### 39. Build a frequency map with reduce.

**Code**
```js
const arr = [1, 2, 2, 3, 3, 3];
const freq = arr.reduce((m, n) => (m[n] = (m[n] || 0) + 1, m), {});
console.log(freq);
```

**Output**
```text
{"1": 1, "2": 2, "3": 3}
```


### 40. Sort by string length.

**Code**
```js
const arr = ['apple', 'kiwi', 'banana'];
arr.sort((a, b) => a.length - b.length);
console.log(arr);
```

**Output**
```text
["kiwi", "apple", "banana"]
```


### 41. Square each element in [41, 42, 43] using map.

**Code**
```js
const arr = [41, 42, 43];
console.log(arr.map(x => x * x));
```

**Output**
```text
[1681, 1764, 1849]
```


### 42. Filter even numbers using filter.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6];
console.log(arr.filter(x => x % 2 === 0));
```

**Output**
```text
[2, 4, 6]
```


### 43. Reduce to product of all numbers.

**Code**
```js
const arr = [1, 2, 3, 4];
console.log(arr.reduce((a, b) => a * b, 1));
```

**Output**
```text
24
```


### 44. Clone an object with spread.

**Code**
```js
const obj = {"name": "Ada", "role": "dev"};
const copy = { ...obj };
console.log(copy);
```

**Output**
```text
{"name": "Ada", "role": "dev"}
```


### 45. Merge arrays of objects by id (override duplicates).

**Code**
```js
const a = [{ id: 1, n: 'a' }, { id: 2, n: 'b' }];
const b = [{ id: 2, n: 'B' }, { id: 3, n: 'c' }];
const map = new Map(a.map(o => [o.id, o]));
for (const o of b) map.set(o.id, o);
console.log([...map.values()]);
```

**Output**
```text
[{"id": 1, "n": "a"}, {"id": 2, "n": "B"}, {"id": 3, "n": "c"}]
```


### 46. Flatten one level of a nested array.

**Code**
```js
const arr = [1, [2, 3], [4, [5]]];
console.log(arr.flat());
```

**Output**
```text
[1, 2, 3, 4, [5]]
```


### 47. Chunk an array into size 3.

**Code**
```js
const arr = [1, 2, 3, 4, 5, 6, 7], size = 3;
const out = [];
for (let i = 0; i < arr.length; i += size) out.push(arr.slice(i, i + size));
console.log(out);
```

**Output**
```text
[[1, 2, 3], [4, 5, 6], [7]]
```


### 48. Lowercase a string and remove spaces.

**Code**
```js
const s = 'Hello WORLD';
console.log(s.toLowerCase().replace(/\s+/g, ''));
```

**Output**
```text
helloworld
```


### 49. Build a frequency map with reduce.

**Code**
```js
const arr = [1, 2, 2, 3, 3, 3];
const freq = arr.reduce((m, n) => (m[n] = (m[n] || 0) + 1, m), {});
console.log(freq);
```

**Output**
```text
{"1": 1, "2": 2, "3": 3}
```


### 50. Sort by string length.

**Code**
```js
const arr = ['apple', 'kiwi', 'banana'];
arr.sort((a, b) => a.length - b.length);
console.log(arr);
```

**Output**
```text
["kiwi", "apple", "banana"]
```


## Advanced (50)


### 1. Create a counter with closures (start at 10, call inc twice).

**Code**
```js
function counter(n = 10) { return () => ++n; }
const inc = counter(10);
console.log(inc());
console.log(inc());
```

**Output**
```text
11
12
```


### 2. Memoize a Fibonacci function and print fib(10).

**Code**
```js
const memo = (fn) => { const m = new Map(); return (n) => m.has(n) ? m.get(n) : (m.set(n, fn(n)), m.get(n)); };
const fib = memo((n) => n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(10));
```

**Output**
```text
55
```


### 3. Generator: yield even numbers under 10.

**Code**
```js
function* evens(max = 10) { for (let i = 0; i < max; i++) if (i % 2 === 0) yield i; }
console.log([...evens(10)]);
```

**Output**
```text
[0, 2, 4, 6, 8]
```


### 4. Class with inheritance and method override.

**Code**
```js
class Animal { sound() { return '...'; } }
class Dog extends Animal { sound() { return 'woof'; } }
console.log(new Dog().sound());
```

**Output**
```text
woof
```


### 5. Promise.all with three resolved promises.

**Code**
```js
Promise.all([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .then(console.log);
```

**Output**
```text
[1, 2, 3]
```


### 6. Race two promises with different timeouts.

**Code**
```js
const delay = (v, ms) => new Promise((r) => setTimeout(() => r(v), ms));
Promise.race([delay('A', 50), delay('B', 10)]).then(console.log);
```

**Output**
```text
B
```


### 7. Proxy to validate age >= 18.

**Code**
```js
const guard = { set(o, k, v) { if (k === 'age' && v < 18) throw Error('too young'); o[k] = v; return true; } };
const user = new Proxy({}, guard);
user.age = 21; console.log(user.age);
```

**Output**
```text
21
```


### 8. WeakMap cache for objects.

**Code**
```js
const cache = new WeakMap();
const heavy = (obj) => { if (cache.has(obj)) return cache.get(obj); const v = Object.keys(obj).length; cache.set(obj, v); return v; };
const key = { a: 1, b: 2, c: 3 };
console.log(heavy(key)); console.log(heavy(key));
```

**Output**
```text
3
3
```


### 9. Async/await retry 2 times on failure (simulated).

**Code**
```js
let tries = 0;
async function task() { tries++; if (tries < 2) throw Error('fail'); return 'ok'; }
async function retry(fn, t = 2) { for (let i = 0; i < t; i++) { try { return await fn(); } catch (e) {} } throw Error('giveup'); }
retry(task, 2).then(console.log).catch(console.error);
```

**Output**
```text
ok
```


### 10. Custom EventEmitter (on/emit/off).

**Code**
```js
class E { constructor() { this.m = new Map(); } on(t, f) { const s = this.m.get(t) || new Set(); s.add(f); this.m.set(t, s); return () => s.delete(f); } emit(t, ...a) { (this.m.get(t) || []).forEach((f) => f(...a)); } }
const e = new E(); const off = e.on('tick', (x) => console.log('t', x)); e.emit('tick', 1); off(); e.emit('tick', 2);
```

**Output**
```text
t 1
```


### 11. Create a counter with closures (start at 10, call inc twice).

**Code**
```js
function counter(n = 10) { return () => ++n; }
const inc = counter(10);
console.log(inc());
console.log(inc());
```

**Output**
```text
11
12
```


### 12. Memoize a Fibonacci function and print fib(10).

**Code**
```js
const memo = (fn) => { const m = new Map(); return (n) => m.has(n) ? m.get(n) : (m.set(n, fn(n)), m.get(n)); };
const fib = memo((n) => n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(10));
```

**Output**
```text
55
```


### 13. Generator: yield even numbers under 10.

**Code**
```js
function* evens(max = 10) { for (let i = 0; i < max; i++) if (i % 2 === 0) yield i; }
console.log([...evens(10)]);
```

**Output**
```text
[0, 2, 4, 6, 8]
```


### 14. Class with inheritance and method override.

**Code**
```js
class Animal { sound() { return '...'; } }
class Dog extends Animal { sound() { return 'woof'; } }
console.log(new Dog().sound());
```

**Output**
```text
woof
```


### 15. Promise.all with three resolved promises.

**Code**
```js
Promise.all([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .then(console.log);
```

**Output**
```text
[1, 2, 3]
```


### 16. Race two promises with different timeouts.

**Code**
```js
const delay = (v, ms) => new Promise((r) => setTimeout(() => r(v), ms));
Promise.race([delay('A', 50), delay('B', 10)]).then(console.log);
```

**Output**
```text
B
```


### 17. Proxy to validate age >= 18.

**Code**
```js
const guard = { set(o, k, v) { if (k === 'age' && v < 18) throw Error('too young'); o[k] = v; return true; } };
const user = new Proxy({}, guard);
user.age = 21; console.log(user.age);
```

**Output**
```text
21
```


### 18. WeakMap cache for objects.

**Code**
```js
const cache = new WeakMap();
const heavy = (obj) => { if (cache.has(obj)) return cache.get(obj); const v = Object.keys(obj).length; cache.set(obj, v); return v; };
const key = { a: 1, b: 2, c: 3 };
console.log(heavy(key)); console.log(heavy(key));
```

**Output**
```text
3
3
```


### 19. Async/await retry 2 times on failure (simulated).

**Code**
```js
let tries = 0;
async function task() { tries++; if (tries < 2) throw Error('fail'); return 'ok'; }
async function retry(fn, t = 2) { for (let i = 0; i < t; i++) { try { return await fn(); } catch (e) {} } throw Error('giveup'); }
retry(task, 2).then(console.log).catch(console.error);
```

**Output**
```text
ok
```


### 20. Custom EventEmitter (on/emit/off).

**Code**
```js
class E { constructor() { this.m = new Map(); } on(t, f) { const s = this.m.get(t) || new Set(); s.add(f); this.m.set(t, s); return () => s.delete(f); } emit(t, ...a) { (this.m.get(t) || []).forEach((f) => f(...a)); } }
const e = new E(); const off = e.on('tick', (x) => console.log('t', x)); e.emit('tick', 1); off(); e.emit('tick', 2);
```

**Output**
```text
t 1
```


### 21. Create a counter with closures (start at 10, call inc twice).

**Code**
```js
function counter(n = 10) { return () => ++n; }
const inc = counter(10);
console.log(inc());
console.log(inc());
```

**Output**
```text
11
12
```


### 22. Memoize a Fibonacci function and print fib(10).

**Code**
```js
const memo = (fn) => { const m = new Map(); return (n) => m.has(n) ? m.get(n) : (m.set(n, fn(n)), m.get(n)); };
const fib = memo((n) => n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(10));
```

**Output**
```text
55
```


### 23. Generator: yield even numbers under 10.

**Code**
```js
function* evens(max = 10) { for (let i = 0; i < max; i++) if (i % 2 === 0) yield i; }
console.log([...evens(10)]);
```

**Output**
```text
[0, 2, 4, 6, 8]
```


### 24. Class with inheritance and method override.

**Code**
```js
class Animal { sound() { return '...'; } }
class Dog extends Animal { sound() { return 'woof'; } }
console.log(new Dog().sound());
```

**Output**
```text
woof
```


### 25. Promise.all with three resolved promises.

**Code**
```js
Promise.all([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .then(console.log);
```

**Output**
```text
[1, 2, 3]
```


### 26. Race two promises with different timeouts.

**Code**
```js
const delay = (v, ms) => new Promise((r) => setTimeout(() => r(v), ms));
Promise.race([delay('A', 50), delay('B', 10)]).then(console.log);
```

**Output**
```text
B
```


### 27. Proxy to validate age >= 18.

**Code**
```js
const guard = { set(o, k, v) { if (k === 'age' && v < 18) throw Error('too young'); o[k] = v; return true; } };
const user = new Proxy({}, guard);
user.age = 21; console.log(user.age);
```

**Output**
```text
21
```


### 28. WeakMap cache for objects.

**Code**
```js
const cache = new WeakMap();
const heavy = (obj) => { if (cache.has(obj)) return cache.get(obj); const v = Object.keys(obj).length; cache.set(obj, v); return v; };
const key = { a: 1, b: 2, c: 3 };
console.log(heavy(key)); console.log(heavy(key));
```

**Output**
```text
3
3
```


### 29. Async/await retry 2 times on failure (simulated).

**Code**
```js
let tries = 0;
async function task() { tries++; if (tries < 2) throw Error('fail'); return 'ok'; }
async function retry(fn, t = 2) { for (let i = 0; i < t; i++) { try { return await fn(); } catch (e) {} } throw Error('giveup'); }
retry(task, 2).then(console.log).catch(console.error);
```

**Output**
```text
ok
```


### 30. Custom EventEmitter (on/emit/off).

**Code**
```js
class E { constructor() { this.m = new Map(); } on(t, f) { const s = this.m.get(t) || new Set(); s.add(f); this.m.set(t, s); return () => s.delete(f); } emit(t, ...a) { (this.m.get(t) || []).forEach((f) => f(...a)); } }
const e = new E(); const off = e.on('tick', (x) => console.log('t', x)); e.emit('tick', 1); off(); e.emit('tick', 2);
```

**Output**
```text
t 1
```


### 31. Create a counter with closures (start at 10, call inc twice).

**Code**
```js
function counter(n = 10) { return () => ++n; }
const inc = counter(10);
console.log(inc());
console.log(inc());
```

**Output**
```text
11
12
```


### 32. Memoize a Fibonacci function and print fib(10).

**Code**
```js
const memo = (fn) => { const m = new Map(); return (n) => m.has(n) ? m.get(n) : (m.set(n, fn(n)), m.get(n)); };
const fib = memo((n) => n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(10));
```

**Output**
```text
55
```


### 33. Generator: yield even numbers under 10.

**Code**
```js
function* evens(max = 10) { for (let i = 0; i < max; i++) if (i % 2 === 0) yield i; }
console.log([...evens(10)]);
```

**Output**
```text
[0, 2, 4, 6, 8]
```


### 34. Class with inheritance and method override.

**Code**
```js
class Animal { sound() { return '...'; } }
class Dog extends Animal { sound() { return 'woof'; } }
console.log(new Dog().sound());
```

**Output**
```text
woof
```


### 35. Promise.all with three resolved promises.

**Code**
```js
Promise.all([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .then(console.log);
```

**Output**
```text
[1, 2, 3]
```


### 36. Race two promises with different timeouts.

**Code**
```js
const delay = (v, ms) => new Promise((r) => setTimeout(() => r(v), ms));
Promise.race([delay('A', 50), delay('B', 10)]).then(console.log);
```

**Output**
```text
B
```


### 37. Proxy to validate age >= 18.

**Code**
```js
const guard = { set(o, k, v) { if (k === 'age' && v < 18) throw Error('too young'); o[k] = v; return true; } };
const user = new Proxy({}, guard);
user.age = 21; console.log(user.age);
```

**Output**
```text
21
```


### 38. WeakMap cache for objects.

**Code**
```js
const cache = new WeakMap();
const heavy = (obj) => { if (cache.has(obj)) return cache.get(obj); const v = Object.keys(obj).length; cache.set(obj, v); return v; };
const key = { a: 1, b: 2, c: 3 };
console.log(heavy(key)); console.log(heavy(key));
```

**Output**
```text
3
3
```


### 39. Async/await retry 2 times on failure (simulated).

**Code**
```js
let tries = 0;
async function task() { tries++; if (tries < 2) throw Error('fail'); return 'ok'; }
async function retry(fn, t = 2) { for (let i = 0; i < t; i++) { try { return await fn(); } catch (e) {} } throw Error('giveup'); }
retry(task, 2).then(console.log).catch(console.error);
```

**Output**
```text
ok
```


### 40. Custom EventEmitter (on/emit/off).

**Code**
```js
class E { constructor() { this.m = new Map(); } on(t, f) { const s = this.m.get(t) || new Set(); s.add(f); this.m.set(t, s); return () => s.delete(f); } emit(t, ...a) { (this.m.get(t) || []).forEach((f) => f(...a)); } }
const e = new E(); const off = e.on('tick', (x) => console.log('t', x)); e.emit('tick', 1); off(); e.emit('tick', 2);
```

**Output**
```text
t 1
```


### 41. Create a counter with closures (start at 10, call inc twice).

**Code**
```js
function counter(n = 10) { return () => ++n; }
const inc = counter(10);
console.log(inc());
console.log(inc());
```

**Output**
```text
11
12
```


### 42. Memoize a Fibonacci function and print fib(10).

**Code**
```js
const memo = (fn) => { const m = new Map(); return (n) => m.has(n) ? m.get(n) : (m.set(n, fn(n)), m.get(n)); };
const fib = memo((n) => n < 2 ? n : fib(n - 1) + fib(n - 2));
console.log(fib(10));
```

**Output**
```text
55
```


### 43. Generator: yield even numbers under 10.

**Code**
```js
function* evens(max = 10) { for (let i = 0; i < max; i++) if (i % 2 === 0) yield i; }
console.log([...evens(10)]);
```

**Output**
```text
[0, 2, 4, 6, 8]
```


### 44. Class with inheritance and method override.

**Code**
```js
class Animal { sound() { return '...'; } }
class Dog extends Animal { sound() { return 'woof'; } }
console.log(new Dog().sound());
```

**Output**
```text
woof
```


### 45. Promise.all with three resolved promises.

**Code**
```js
Promise.all([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .then(console.log);
```

**Output**
```text
[1, 2, 3]
```


### 46. Race two promises with different timeouts.

**Code**
```js
const delay = (v, ms) => new Promise((r) => setTimeout(() => r(v), ms));
Promise.race([delay('A', 50), delay('B', 10)]).then(console.log);
```

**Output**
```text
B
```


### 47. Proxy to validate age >= 18.

**Code**
```js
const guard = { set(o, k, v) { if (k === 'age' && v < 18) throw Error('too young'); o[k] = v; return true; } };
const user = new Proxy({}, guard);
user.age = 21; console.log(user.age);
```

**Output**
```text
21
```


### 48. WeakMap cache for objects.

**Code**
```js
const cache = new WeakMap();
const heavy = (obj) => { if (cache.has(obj)) return cache.get(obj); const v = Object.keys(obj).length; cache.set(obj, v); return v; };
const key = { a: 1, b: 2, c: 3 };
console.log(heavy(key)); console.log(heavy(key));
```

**Output**
```text
3
3
```


### 49. Async/await retry 2 times on failure (simulated).

**Code**
```js
let tries = 0;
async function task() { tries++; if (tries < 2) throw Error('fail'); return 'ok'; }
async function retry(fn, t = 2) { for (let i = 0; i < t; i++) { try { return await fn(); } catch (e) {} } throw Error('giveup'); }
retry(task, 2).then(console.log).catch(console.error);
```

**Output**
```text
ok
```


### 50. Custom EventEmitter (on/emit/off).

**Code**
```js
class E { constructor() { this.m = new Map(); } on(t, f) { const s = this.m.get(t) || new Set(); s.add(f); this.m.set(t, s); return () => s.delete(f); } emit(t, ...a) { (this.m.get(t) || []).forEach((f) => f(...a)); } }
const e = new E(); const off = e.on('tick', (x) => console.log('t', x)); e.emit('tick', 1); off(); e.emit('tick', 2);
```

**Output**
```text
t 1
```
