# BIP proposed algorithm 
silent payment outputs packed at the beginning of the *vout*

<v-switch>
  <template #0>
        
```text
[_][_][_][_][_][_][_]
```

  </template>
  <template #1>

```text
[x][x][x][_][_][_][_]
```

  </template>
  <template #2>

```text
[1][2][3][_][_][_][_]
```
  </template>
  <template #3>

```text
[🟩][_][_][_][_][_][_]
```
  </template>
  <template #4>

```text
[🟩][🟩][_][_][_][_][_]
```
  </template>
  <template #5>

```text
[🟩][🟩][🟩][_][_][_][_]
```
  </template>
  <template #6>

```text
[🟩][🟩][🟩][🔴][_][_][_]
```

  </template>
  <template #7>

```text
[🟩][🟩][🟩][🔴][🔴][_][_]
```

  </template>
  <template #8>

```text
[🟩][🟩][🟩][🔴][🔴][🔴][_]
```

  </template>
  <template #9>

```text
[🟩][🟩][🟩][🔴][🔴][🔴][⛔]
```

  </template>
  <template #10>

```text
[🟩][🟩][🟩][🔴][🔴][🔴][⛔]
```

**How many iterations?** ~ $\frac{K^2}{2}$

  </template>
  <template #11>

```text
[x][x][x][x][x][x][_]
```

  </template>
  <template #12>

```text
[x][x][x][x][x][x][_]
```

**How many iterations?** ~ $\frac{N^2}{2}$

  </template>
  <template #13>

```text
[x][_][_][_][_][_][_]
```

**How many iterations?** ~ $\frac{K^2}{2}$

  </template>
</v-switch>

<!--
[click] N = 7
[click] K = 3
[click] K is limited by N
[click] elements are ordered
-->
