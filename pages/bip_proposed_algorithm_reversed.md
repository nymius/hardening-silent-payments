# BIP proposed algorithm
silent payment outputs packed at the end of the *vout*

<v-switch>
  <template #0>
        
```text
[_][_][_][_][_][_][_]
```

  </template>
  <template #1>

```text
[_][_][_][_][x][x][x]
```

  </template>
  <template #2>

```text
[_][_][_][_][3][2][1]
```
  </template>
  <template #3>

```text
[🔴][🔴][🔴][🔴][🔴][🔴][🟩]
```
  </template>
  <template #4>

```text
[🔴][🔴][🔴][🔴][🔴][🟩][🟩]
```

  </template>
  <template #5>

```text
[🔴][🔴][🔴][🔴][🟩][🟩][🟩]
```

  </template>
  <template #6>

```text
[🔴][🔴][🔴][🔴][🟩][🟩][⛔]
```

  </template>
  <template #7>

```text
[🔴][🔴][🔴][🔴][🟩][🟩][⛔]
```

**How much iterations?** ~ $K \cdot N$

  </template>
  <template #8>

```text
[_][x][x][x][x][x][x]
```

**How much iterations?** ~ $N^2$


  </template>
  <template #9>

```text
[_][_][_][_][_][_][x]
```

**How much iterations?** ~ $K \cdot N$

  </template>
</v-switch>

<!--
[click] N = 7
[click] K = 3
[click] K is limited by N
[click] ElementsOrderedInReverse
[click] InterestingElementsPackedAtTheEnd
-->
