# C++
- [Container Utilities](#container-utilities)
- [Ordered Associative Containers](#ordered-associative-containers)
- [Unordered Associative Containers](#unordered-associative-containers)
- [Container Adaptors](#container-adaptors)
- [Iterators](#iterators)
- [Algorithms](#algorithms)
- [Doubts](#doubts)

## Links <!-- omit from toc -->
- [Modern C++ (UBonn, 2018)](https://www.youtube.com/playlist?list=PLgnQpQtFTOGR50iIOtO36nK6aNPtVq98C)

## To Do <!-- omit from toc -->
- [C++ Features (by version)](https://github.com/AnthonyCalandra/modern-cpp-features)
- Algorithms (`<algorithm>`, `<numeric>`):
  - Non-modifying: `std::find`, `std::count`, `std::for_each`, `std::all_of/any_of/none_of`
  - Modifying: `std::transform`, `std::copy`, `std::fill`, `std::replace`, `std::remove`
  - Sorting & searching: `std::sort`, `std::binary_search`, `std::lower_bound/upper_bound`
  - Min/Max: `std::min`, `std::max`, `std::minmax_element`
  - Numeric: `std::accumulate`, `std::reduce`, `std::inner_product`

## Container Utilities
- pair, tuple
- old notes below
- **pair:** store two heterogeneous objects as a single unit
  ```cpp
  #include <utility>
  std::pair<T1, T2> pr;                 // std::pair<int, string> pr(1, "hello");

  pr       = make_pair(val1, val2);     // create pair
  pr.first = val3;                      // modify first element, second
  ```
- **tuple:** generalization of `pair`
  ```cpp
  #include <tuple>
  std::tuple<T1, T2, T3, ...> tp;        // std::tuple<int, string, float> pr(1, "hello", 2.5);

  tp       = make_tuple(val1, ...);     // create tuple
  T1 val1  = get<i>(tp);                // extract ith element
  T2 val2  = get<T2>(tp);               // extract element based on type, compile-time error if multiple members of that type
  ```
  `std::tie` to pack or unpack tuple
  ```cpp
  // pack (instead of make_tuple)
  std::tuple<int, int, int> tp = std::tie(first, second, third);

  // unpack (instead of multiple get<i>)
  std::tie(first, second, third) = tp;
  ```

## Ordered Associative Containers
- **Declaration:**
  ```cpp
  template <class Key,
            class T,
            class Compare = std::less<Key>,
            class Allocator = std::allocator<std::pair<const Key, T>>>
  class map;
  ```
- **Overview:**
  |          | header  | value associated | identical keys |
  | -------- | ------- | ---------------- | -------------- |
  | set      | `<set>` | no               | no             |
  | multiset | `<set>` | no               | yes            |
  | map      | `<map>` | yes              | no             |
  | multimap | `<map>` | yes              | yes            |
- **Insert:**
  ```cpp
  <pos_itr, bool> = set.insert(val);   // insert value if not exists (check bool)
  pos_itr = set.insert(hint_itr, val); // pass hint for `O(1)` insertion
  ```
  - for multi-* duplicates permitted, so only iterator returned 
- **Find:**
  ```cpp
  pos_itr = st.find(key); // find element, (pos_itr == st.end()) if not present
  if (mp.count(key) > 0)  // number of matching keys (0/1 for set & map)
  ```
- **Misc:**
  - `[]` operator creates new element (with default-constructed value) if key already not present
    ```cpp
    for (auto &key : container)
      mp[key]++; // key count
    ```
  - `.erase(key)` will erase all element with `key` in multi-*, instead use `.erase(itr)`
  - create associative containers using sequence
    ```cpp
    std::set<int> st(vec.begin(), vec.end());
    ```

## Unordered Associative Containers
- **Declaration:**
  ```cpp
  template <class Key,
            class Hash = std::hash<Key>,
            class KeyEqual = std::equal_to<Key>,
            class Allocator = std::allocator<Key>>
  class unordered_map;
  ```
- properties overview similar to ordered associative containers
- **Bucket Interface:**
  ```cpp
  size_t bc = ust.bucket_count(); // total number of buckets
  float lf = ust.loadfactor();    // average elements per bucket
  size_t bct = ust.bucket(val);   // bucket number of value
  ```

## Container Adaptors
- **Overview:**
  |                |           |                                                               |
  | -------------- | --------- | ------------------------------------------------------------- |
  | stack          | `<stack>` | deque wrapper with push/pop from only one side (LIFO)         |
  | queue          | `<queue>` | deque wrapper with push on one side & pop on other (FIFO)     |
  | priority queue | `<queue>` | (sorted) vector wrapper with `O(1)` top-element lookup (heap) |
- **Interface:**
  |                                | stack               | queue               | priority queue                    |
  | ------------------------------ | ------------------- | ------------------- | --------------------------------- |
  | copy ctor (existing container) | `stack<T> stk(dq)`  | `queue<T> qu(dq)`   | `priority_queue<T> pq(pred, vec)` |
  | push new element               | `push(val)`         | `push(val)`         | `push(val)` (into sorted vec)     |
  | peek top element               | `top()`             | `front()`           | `top()`                           |
  | pop top element                | `pop()`             | `pop()`             | `pop()`                           |
  | misc                           | `empty()`, `size()` | `empty()`, `size()` | `empty()`, `size()`               |
- **Misc:**
  - `pop()` doesn't return element, so store `top()`/`front()` first
  - `stack` & `queue` use deque since growing is faster  
    `priority_queue` uses sorted vector since insertion faster with contiguous memory
  - use `std::less<T>` (largest at top) or `std::greater<T>` as predicate

## Iterators
- **Types:**
  | type           | properties                                           | example                         |
  | -------------- | ---------------------------------------------------- | ------------------------------- |
  | output         | write-only, forward traversal, single pass           | output stream                   |
  | input          | read-only, forward traversal, single pass            | input stream                    |
  | forward        | read/write, forward traversal, multi-pass            | `forward_list`, `unordered_set` |
  | bi-directional | forward & backward traversal                         | `list`, `set`                   |
  | random-access  | arbitrary position `O(1)` jumps, pointer arithematic | `vector`, `array`               |
  - `unordered_set` elements in same bucket stored as `forward_list`
- **Hierarchy of Requirements:** lower category supports all operations of ones above it (output is optional)  
  *example:* bi-directional supports read & multi-pass (forward's properties)  
  ![](./Media/Iterators_Hierarchy.png)
- **Iterator Range:** represented by pair of iterators `[start, end)`
  - `last` is non-dereferencable, "one-past-the-end" (PTE) position
  - use empty (sentinel) nodes as PTE for node-based containers
- **Interfaces:**
  - `begin()` & `end()` iterators common to all containers
  - `rbegin()`, `rend()` reverse iterators for bi-directional containers
  - ![](./Media/Iterators.png)
- **Iterator Invalidation:**  
  ![](./Media/Iterator_Invalidation.png)
- **Misc:**
  - `adv_itr = std::next(itr, val)` advance iterator specific number of positions
  - algorithms requiring `O(1)` access (like `std::sort`) need random-access iterator
  - `auto dist = std::distance(itr1, itr2)` returns number of hops, but return type `std::ptrdiff_t` (signed int)
  - output iterators have no concept of end, so no `==` or `!=` operators

## Algorithms
- **Types:**
  - **Non-Modifying:** searching, counting, min, max
  - **Modifying:** change value of elements
  - **Removing:** removing elements from sequence (usually by moving removed elements to end)
  - **Mutating:** change order of elements, reverse, rotate, shuffle, permute
  - **Sorting:**
  - **Sorted-Range:**
  - **Numeric:**
- `lower_bound()` `O(log n)` with random-access iterators, else `O(n)`

## Doubts
- C-style arrays decay to pointer when passed to function
- when to use curly brace initializer & when to use parantheses?
  ```cpp
  std::string str("hello world");
  std::array<uint32_t, 3> arr{1, 2, 3};
  ```
- all containers table with `O()` for common operations & when to use
  - in Algorithms?
- `-march=native` enables instruction & micro-architecture features supported by current CPU  
  `-mtune=native` optimizes instruction scheduling, cache behaviour & branch prediction for current CPU
- **Why Little Endian:**
  - x86/x86-64 & modern ARM uses little endian
  - addition starts with LSB, so CPU can fetch it first without knowing full width
  - address remains same regardless of whether its loaded as 8bit, 16bit or 32bit
  - odd-even from first byte
- pre-increment & post-increment overloading
- **False Sharing:** threads modify independent variables that happen to reside on same cache line  
  either pad dummy buffer between active variables or use alignment for active variables
- all operator overloading syntaxes
  ```cpp
  myType &operator++() {}   // pre increment
  myType operator++(int) {} // post increment
  ```
- bitset
- **NaN:**
  - special value used to represent results that are un-defined or in-valid  
    *example:* `0.0 / 0.0`, `inf - inf`, `sqrt(-1)`
  - NaN is not equal to anything, comparison always returns false (including itself)  
    *example:* `nan == nan`, `nan == 5`, `nan < 5`, `nan > 5` returns false
  - calculations involving NaN become NaN  
    *example:* `NaN + 10 --> NaN`, `NaN * 0 --> NaN`