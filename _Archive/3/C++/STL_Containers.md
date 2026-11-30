# STL Containers
- [Introduction](#introduction)
- [Generic Interface](#generic-interface)
- [Sequence Containers](#sequence-containers)

## Links <!-- omit from toc -->
- [Classic STL](https://www.youtube.com/watch?v=tXUXl_RzkAk)
- [STL Containers](https://www.youtube.com/watch?v=ZMUKa2kWtTk)

## Introduction
- **Containers:** data structures that store templated elements
  - **Sequence:** element order dictated by user (through insertion)
  - **Associative:** elements (key-value or key-only) stored in a way that allows fast look-up
    - can be ordered (sorted by key) or unordered (hashed)
    - ordered containers implemented as self-balancing binary search trees
  - **Adaptors:** restrict/modify interface of underlying sequence containers
- **Iterators:** generalized way of accessing elements in containers
- **Algorithms:** operates on elements stored in containers using iterator-range `[begin, end)`
- ㅤ
  ```mermaid
  graph LR
      Container["Container"] --> Iterator[Iterator]
      Iterator --> Algorithm[Algorithm]
  ```

## Generic Interface
- **Constructors:**
  | Type             | Syntax                          | Scope                  |
  | ---------------- | ------------------------------- | ---------------------- |
  | Default          | `C container`                   | All                    |
  | Initializer List | `C container{1, 2, 3, 4, 5}`    | Sequence + Associative |
  | (Deep) Copy Ctor | `C container(other)`            | All                    |
  | Move Ctor        | `C container(std::move(other))` | All                    |
  | Range Ctor       | `C container(itr1, itr2)`       | Sequence + Associative |
  | Count List       | `C container(size, val)`        | Dynamic Sequence       |
- **Size:**
  | Type     | Syntax                 | Scope                 |
  | -------- | ---------------------- | --------------------- |
  | Empty    | `container.empty()`    | All                   |
  | Size     | `container.size()`     | except `forward_list` |
  | Capacity | `container.capacity()` | `vector`+ `string`    |
- **Modify Elements:**
  | Type              | Syntax                            | Scope                          |
  | ----------------- | --------------------------------- | ------------------------------ |
  | Clear             | `container.clear()`               | Dynamic Sequence + Associative |
  | Clear Adaptors    | `container = {}`                  | Adaptors                       |
  | Erase (Position)  | `container.erase(itr)`            | Dynamic Sequence + Associative |
  | Erase (Key)       | `container.erase(key)`            | Associative                    |
  | Erase (Value)     | `std::erase(container, val)`      | Dynamic Sequence               |
  | Erase (Predicate) | `std::erase_if(vec, pred_lambda)` | Sequence + Associative         |
- **Assignment & Swap:**
  | Type               | Syntax                              |                                           |
  | ------------------ | ----------------------------------- | ----------------------------------------- |
  | (Deep) Copy Assign | `container = other`                 |                                           |
  | Move Assign        | `container = std::move(other)`      |                                           |
  | Swap               | `std::swap(container1, container2)` | only `array` is `O(n)`, else pointer swap |
- **`==` & `!=` Comparison:**
  - first short-circuits on size comparison
  - then sequence/ordered compare elements one-by-one, unordered checks key-value existence
  - **not supported** only by `priority_queue`, since heap has multiple valid representations for same set of elements
- **`<`, `<=`, `>` & `>=` Comparison:**
  - result determined by first mismatched lane
  - size usually ignored, unless for prefix tiebreaker  
    *example:* `{ 1, 2 }` & `{ 1, 2, 3 }`, since all elements matched, shorter one is smaller
  - **not supported** by unordered containers + `priority_queue`
- **Range-Based Loop:** cleaner & safer syntax for iterating containers  
  **not supported** by adaptors, since they don't define `begin()` & `end()` 
  ```cpp
  for (auto& i : vec) {
      // modify i
  }
  ```

## Sequence Containers
- **Overview:**
  |                       | Array              | Vector               | Deque                   | List                   | Forward List     |
  | --------------------- | ------------------ | -------------------- | ----------------------- | ---------------------- | ---------------- |
  | Header                | `<array>`          | `<vector>`           | `<deque>`               | `<list>`               | `<forward_list>` |
  | Size                  | static             | dynamic              | dynamic                 | dynamic                | dynamic          |
  | Implementation        | static array       | dynamic array        | sequence of arrays      | doubly-LL              | singly-LL        |
  | Access                | random             | random               | random                  | forward & backward     | forward          |
  | Optimized for         |                    | end `O(1)`           | begin & end `O(1)`      | begin & end `O(1)`     | begin `O(1)`     |
  | Memory Reserve        |                    | yes                  | no (not useful)         | no                     | no               |
  | Remory Release        |                    | `shrink_to_fit()`    | `shrink_to_fit()`       | always                 | always           |
  | Iterator Invalidation |                    | yes                  | yes                     | no                     | no               |
  | Strength              | stack, no overhead | 95% solution         | insert/delete begin/end | insert/delete anywhere | no overhead      |
  | Weakness              | fixed size         | `O(n)` insert/delete | `O(n)` insert/delete    | no random access       | no random access |
- **Aggregate Initialization:**
  ```cpp
  std::array<int, 10> arr;          // elements not initialized
  std::array<int, 10> arr{};        // elements default initialized
  std::array<int, 10> arr{1, 2, 3}; // remaining elements default initialized
  ```
- **Special Elements:**
    ```cpp
    T val = vec.front(); // first element
    T val = vec.back();  // last element
    ```
- **Index Access:**
  ```cpp
  T val = vec[i];    // bounds not checked
  T val = vec.at(i); // bounds checked
  ```
- **Insert vs Emplace:**
  - temporary object created then copy/move into container
    ```cpp
    vec.insert(pos_itr, initializer_list); // insert at position
    vec.push_back(initializer_list);       // insert at back
    ```
  - object ctor in container memory, more performant if move ctor inefficient
    ```cpp
    vec.emplace(pos_itr, initializer_list);      // similar to insert
    vec.emplace_back(pos_itr, initializer_list); // similar to push_back
    ```
- **List Special Functions:** optimized for pointer manipulation
  - 
    ```cpp
    lst.sort();             // sort elements
    lst.merge(another_lst); // merge sorted lists
    lst.unique();           // remove consecutive duplicate elements
    lst.reverse();          // reverse order of elements
    lst.splice(another_lst_itr, another_lst, start_itr, end_itr);
                            // move elements in iterator range
    ```
  - `forward_list` only stores pointer to next element, so only next can be modified
    ```cpp
    fwd_lst.erase_after(itr);
    fwd_lst.insert_after(itr, val);
    splice_after(another_lst_itr, another_lst, start_itr, end_itr);
    ```
- **`vector<bool>`:**
  - space-efficient specialization where each element occupies single bit
  - different lanes within same byte (smallest addressable unit) shouldn't be concurrently modified
  - `.flip()` toggles each element (bit)
- **Misc:**
  - prefer `array` over `vector` when size known compile-time or is small (need to fit on stack)
  - `std::string` is just `std::vector<char>` with special operations like `+=`
  - `vector` capacity change leads to new allocation and copying of existing data
  - `deque` comes from **d**ouble-**e**nded **que**ue
  - `deque` doesn't need data relocation when resized, so no memory reservation
  - `forward_list` doesn't know its size, instead use `std::distance(f_list.begin(), f_list.end())`
  - all search `O(n)` but constant factor high for list due to low spatial locality
  - linked-lists are better with large elements to avoid copying (only pointer re-assigned)