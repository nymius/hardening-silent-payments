# BIP proposed algorithm 
silent payment outputs are evenly distributed in the *vout*

<v-switch>
  <template #0>
        
```text
[_][_][_][_][_][_][_]
```

  </template>
  <template #1>

```text
[x][_][x][_][x][_][_]
```

  </template>
  <template #2>

```text
[3][_][1][_][2][_][_]
```
  </template>
  <template #3>

```text
[🟩][_][_][_][_][_][_]
```
  </template>
  <template #4>

```text
[🟩][🔴][_][_][_][_][_]
```
  </template>
  <template #5>

```text
[🟩][🔴][🟩][_][_][_][_]
```
  </template>
  <template #6>

```text
[🟩][🔴][🟩][🔴][_][_][_]
```

  </template>
  <template #7>

```text
[🟩][🔴][🟩][🔴][🟩][_][_]
```

  </template>
  <template #8>

```text
[🟩][🔴][🟩][🔴][🟩][🔴][_]
```

  </template>
  <template #9>

```text
[🟩][🔴][🟩][🔴][🟩][🔴][🟩]
```
  </template>
  <template #10>

```text
[🟩][🔴][🟩][🔴][🟩][🔴][⛔]
```

  </template>
  <template #11>

```text
[🟩][🔴][🟩][🔴][🟩][🔴][⛔]
```

**How many iterations?** ~ $\frac{NK}{2}$

  </template>
  <template #12>

```text
[x][x][x][x][_][x][x]
```

**How many iterations?** ~ $\frac{N^2}{2}$

  </template>
  <template #13>

```text
[x][_][x][_][_][_][_]
```

**How many iterations?** ~ $\frac{NK}{2}$

  </template>
</v-switch>

<!--
N = 7
K = 3
K is limited by N
elements are ordered
-->
