# Haskell Quick Summary (Week 1 to 3)

## 1. Types & Errors
* **Type Safety:** Haskell is strict. Comparing different types gives a **Type Error** (Example: `False == 'c'`).
* **Booleans:** `False == True` gives `False`.

## 2. List Functions
* **`takeWhile' p xs`**: Takes items from the start **while** condition `p` is true. Stops at the first false item.
* **`dropWhile' p xs`**: Removes items from the start **while** condition `p` is true. Keeps the rest after the first false item.

## 3. Type Classes
* **`Eq`**: For equality (`==`, `/=`).
* **`Ord`**: For sorting and comparing (`<`, `>`, `compare`). Needs `Eq`.
* **`Show`**: Converts data to text (`show`).
* **`Bounded` & `Enum`**: For limits (`minBound`, `maxBound`) and sequences (`succ`, `[minBound .. maxBound]`).

## 4. `deriving` and Instances
* Using `deriving (Eq, Ord)` sorts things automatically by their order from left to right.
* You can write your own `instance` to change how sorting or comparing works.

## 5. Next Function (`next`)
To make a function that goes to the next item and loops back at the end, you need 3 rules:
* `Eq`: To check if it is the `maxBound`.
* `Bounded`: To know the start and end.
* `Enum`: To move to the next item using `succ`.
