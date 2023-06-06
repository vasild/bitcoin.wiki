Reasons I prefer

```cpp
// Case1
if (A) {
    B;
}
```

over

```cpp
// Case2
if (A) B;
```

1. _Case1_ is more debugger friendly - it is trivial to set a breakpoint on `B`. In _Case2_ if a breakpoint is set on that line, then the debugger will stop before `A` is evaluated. Yes, it is possible to set a condition on the breakpoint to stop only if `A` is true, but that is more tedious and it means `A` will be evaluated two times which is problematic if `A` has side effects.

2. _Case1_ is more diff friendly in case it has to be expanded:

```diff
// Case1
 if (A) {
+    N;
     B;
 }
```

vs

```diff
// Case2
-if (A) B;
+if (A) {
+    N;
+    B;
+}
```

especially if `A` and `B` are complex expressions - the reviewer has to compare whether each one has been changed.

For example (this is [real code](https://github.com/bitcoin/bitcoin/blob/f4a8269dfc144cc918570bdb870aa5143a11c1fe/src/blockencodings.h#L39)):

```diff
-        if (m_shift < n || m_shift >= std::numeric_limits<uint64_t>::max() || m_shift < std::numeric_limits<I>::min() || m_shift > std::numeric_limits<I>::max()) throw std::ios_base::failure("differential value overflow");
+        if (m_shift < n || m_shift >= std::numeric_limits<uint64_t>::max() || m_shift < std::numeric_limits<I>::min() || m_shift > std::numeric_limits<I>::max()) {
+            foo;
+            throw std::ios_base::failure("differential value overflow");
+        }
```

Was the `if` condition changed?

What about this:

```diff
         if (m_shift < n || m_shift >= std::numeric_limits<uint64_t>::max() || m_shift < std::numeric_limits<I>::min() || m_shift > std::numeric_limits<I>::max()) {
+            foo;
             throw std::ios_base::failure("differential value overflow");
         }
```