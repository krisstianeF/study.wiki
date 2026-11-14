```python
# comment
```
```python
"""Docstring (multi-line)"""
```

- [Basics](#basics)
- [Data Types](#data-types)
- [Numbers](#numbers)
- [Strings](#strings)
- [Lists](#lists)
- [Tuples](#tuples)
- [Sets](#sets)
- [Dictionaries](#dictionaries)
- [Operators](#operators)
- [Control Flow](#control-flow)
- [Comprehensions](#comprehensions)
- [Functions](#functions)
- [Scope](#scope)
- [OOP](#oop)
- [Dunder Methods](#dunder-methods)
- [Exceptions](#exceptions)
- [Files \& I/O](#files--io)
- [Iterators \& Generators](#iterators--generators)
- [Decorators](#decorators)
- [Built-in Functions](#built-in-functions)
- [Standard Library](#standard-library)
  - [`collections`](#collections)
  - [`itertools`](#itertools)
  - [`functools`](#functools)
  - [Other modules](#other-modules)
- [Type Hints](#type-hints)
- [String Formatting](#string-formatting)
- [Common Gotchas](#common-gotchas)
- [PEP 8](#pep-8)
  - [Tools](#tools)


## Basics

| Concept | Rule |
|---|---|
| Block | 4-space indentation (no braces) |
| Statement end | newline (`;` optional) |
| Identifier | `[A-Za-z_][A-Za-z0-9_]*`, case-sensitive |
| Module run check | `if __name__ == "__main__":` |
| Input | `input()` → always `str` |
| Output | `print(*objs, sep=" ", end="\n")` |


## Data Types

| Type | Mutable | Ordered | Example | Notes |
|---|---|---|---|---|
| `int` | ❌ | — | `42`, `0b101`, `0o17`, `0xFF` | arbitrary precision |
| `float` | ❌ | — | `3.14`, `1e-3` | IEEE-754 |
| `complex` | ❌ | — | `3+4j` | `.real`, `.imag` |
| `bool` | ❌ | — | `True` / `False` | subclass of `int` |
| `str` | ❌ | ✅ | `"hi"`, `'hi'`, `"""hi"""` | Unicode |
| `bytes` | ❌ | ✅ | `b"hi"` | immutable raw bytes |
| `bytearray` | ✅ | ✅ | `bytearray(b"hi")` | mutable bytes |
| `list` | ✅ | ✅ | `[1, 2, 3]` | |
| `tuple` | ❌ | ✅ | `(1, 2)`, `1,` | single needs comma |
| `range` | ❌ | ✅ | `range(5)` | lazy |
| `set` | ✅ | ❌ | `{1, 2}` | unique, hashable |
| `frozenset` | ❌ | ❌ | `frozenset({1})` | hashable |
| `dict` | ✅ | ✅ (3.7+) | `{"a": 1}` | keys hashable |
| `NoneType` | ❌ | — | `None` | singleton |


## Numbers

| Operator / Function | Meaning | Example |
|---|---|---|
| `+ - *` | add / sub / mul | |
| `/` | true division → float | `7 / 2` → `3.5` |
| `//` | floor division | `7 // 2` → `3` |
| `%` | modulo | `7 % 2` → `1` |
| `**` | power | `2 ** 10` |
| `divmod(a, b)` | `(a // b, a % b)` | |
| `abs(x)` | absolute | |
| `round(x, n)` | round to `n` decimals | |
| `int()` | integer |  |
| `float()` | float |  |
| `complex()` | complex | `complex("1+2j")` |
| `bool()` | bollean | True / False |


## Strings

| Method / Op | Result |
|---|---|
| `s[i]`, `s[i:j]`, `s[::-1]` | index / slice / reverse |
| `s.lower()` / `s.upper()` | case |
| `s.strip()` / `lstrip()` / `rstrip()` | trim |
| `s.split(sep=None)` | → list |
| `sep.join(iterable)` | list → str |
| `s.replace(old, new[, n])` | replace |
| `s.find(sub)` / `s.rfind(sub)` | index or `-1` |
| `s.index(sub)` | like `find`, raises `ValueError` |
| `s.startswith(p)` / `s.endswith(p)` | bool |
| `s.count(sub)` | occurrences |
| `s.isdigit()` / `isalpha()` / `isspace()` / `isalnum()` | checks |
| `s.capitalize()` / `s.title()` | case |
| `s.zfill(n)` / `s.center(n)` / `ljust` / `rjust` | padding |
| `len(s)`, `sub in s` | length / membership |

> Strings are **immutable** — all methods return new objects.


## Lists

| Method | Purpose |
|---|---|
| `a.append(x)` | add to end |
| `a.extend(it)` | add many |
| `a.insert(i, x)` | insert at index |
| `a.remove(x)` | remove first match (raises) |
| `a.pop([i])` | remove & return (default last) |
| `a.index(x)` | first index |
| `a.count(x)` | occurrences |
| `a.sort(key=..., reverse=...)` | in place |
| `a.reverse()` | in place |
| `a.copy()` / `list(a)` / `a[:]` | shallow copy |
| `a.clear()` | empty |
| `sorted(a)` / `reversed(a)` | return new |
| `a[i:j:k]` | slice |


## Tuples

| Feature | Notes |
|---|---|
| Single element | `(1,)` — comma needed |
| Unpacking | `a, b = t` |
| Star unpack | `a, *rest = (1,2,3)` → `a=1, rest=[2,3]` |
| Immutable | no mutation methods |
| Usable as dict key | if all elements hashable |
| Named | `collections.namedtuple` or `typing.NamedTuple` |


## Sets

| Operation | Operator | Method |
|---|---|---|
| Union | `a \| b` | `a.union(b)` |
| Intersection | `a & b` | `a.intersection(b)` |
| Difference | `a - b` | `a.difference(b)` |
| Symmetric diff | `a ^ b` | `a.symmetric_difference(b)` |
| Subset | `a <= b` | `a.issubset(b)` |
| Superset | `a >= b` | `a.issuperset(b)` |

| Method | Purpose |
|---|---|
| `s.add(x)` | insert |
| `s.discard(x)` | remove if present |
| `s.remove(x)` | remove, `KeyError` if missing |
| `s.pop()` | arbitrary item |
| `s.clear()` | empty |


## Dictionaries

| Method | Purpose |
|---|---|
| `d[k]` | access (raises `KeyError`) |
| `d.get(k[, default])` | access safely |
| `d[k] = v` | set |
| `del d[k]` | delete |
| `d.keys()` / `values()` / `items()` | views |
| `d.update(other)` | merge in place |
| `d.pop(k[, default])` | remove & return |
| `d.popitem()` | remove last inserted |
| `d.setdefault(k, default)` | get or insert |
| `d.clear()` | empty |
| `k in d` | membership |
| `{**d1, **d2}` / `d1 \| d2` (3.9+) | merge |
| `dict.fromkeys(it, v)` | build from keys |


## Operators

| Group | Operators |
|---|---|
| Arithmetic | `+ - * / // % **` |
| Comparison | `== != < > <= >=` |
| Logical | `and or not` (short-circuit) |
| Bitwise | `& \| ^ ~ << >>` |
| Identity | `is`, `is not` |
| Membership | `in`, `not in` |
| Assignment | `= += -= *= /= //= %= **= &= \|= ^= >>= <<=` |
| Walrus (3.8+) | `:=` |
| Ternary | `x if cond else y` |


## Control Flow

| Construct | Syntax |
|---|---|
| `if/elif/else` | |
| `while cond:` | loop |
| `for x in iterable:` | loop |
| `break` | exit loop |
| `continue` | next iteration |
| `else` on loop | runs if no `break` |
| `pass` | no-op placeholder |
| `match/case` (3.10+) | pattern matching |
| `assert cond, msg` | raises `AssertionError` |


## Comprehensions

| Form | Syntax |
|---|---|
| List | `[expr for x in it if cond]` |
| Set | `{expr for x in it}` |
| Dict | `{k: v for x in it}` |
| Generator | `(expr for x in it)` — lazy |
| Nested | `[[y for y in row] for row in m]` |


## Functions

| Feature | Syntax |
|---|---|
| Definition | `def f(a, b=1, *args, c=2, **kw):` |
| Return | `return x` / `return` → `None` |
| Positional-only (3.8+) | `def f(a, /, b):` |
| Keyword-only | `def f(a, *, b):` |
| `*args` | tuple of extra positional args |
| `**kwargs` | dict of extra keyword args |
| Lambda | `lambda x, y: x + y` |
| Docstring | `"""..."""` first line |
| Annotation | `def f(x: int) -> str:` |


## Scope

| Keyword | Effect |
|---|---|
| (none) | read local → enclosing → global → builtin (**LEGB**) |
| `global x` | bind module-level `x` |
| `nonlocal x` | bind enclosing-function `x` |
| `del x` | unbind local |


## OOP

| Concept | Syntax |
|---|---|
| Class | `class Name(Base):` |
| Constructor | `def __init__(self, ...):` |
| Instance attr | `self.x = ...` |
| Class attr | `x = ...` at class body |
| Inheritance | `class Child(Base):` |
| `super()` | `super().__init__(...)` |
| Instance method | `def m(self):` |
| Class method | `@classmethod` + `cls` |
| Static method | `@staticmethod` |
| Property | `@property` → attribute access |
| Setter | `@x.setter` |
| Dataclass | `@dataclass` → auto `__init__`, `__repr__`, `__eq__` |
| Slots | `__slots__ = (...)` (memory/speed) |
| `__mro__` | method resolution order |


## Dunder Methods

| Method | Triggered by |
|---|---|
| `__init__` | construction |
| `__str__` / `__repr__` | `str(x)` / `repr(x)` |
| `__len__` | `len(x)` |
| `__getitem__` / `__setitem__` / `__delitem__` | `x[i]`, `x[i]=v`, `del x[i]` |
| `__iter__` / `__next__` | `for`, `next()` |
| `__contains__` | `in` |
| `__eq__`, `__lt__`, `__gt__`, … | comparisons |
| `__hash__` | `hash(x)` |
| `__call__` | `x()` |
| `__enter__` / `__exit__` | `with` |
| `__add__`, `__radd__`, `__iadd__`, … | arithmetic |
| `__bool__` | `bool(x)` |
| `__eq__` + `__hash__` | dict / set keys |


## Exceptions

| Statement | Purpose |
|---|---|
| `try / except T as e` | catch |
| `except (T1, T2)` | catch many |
| `except Exception` | catch most |
| `else` | runs if no exception |
| `finally` | always runs |
| `raise X("msg")` | raise |
| `raise X from e` | chain |
| `assert cond` | `AssertionError` |

| Exception | When |
|---|---|
| `ValueError` | right type, wrong value |
| `TypeError` | wrong type |
| `KeyError` | missing dict key |
| `IndexError` | list out of range |
| `AttributeError` | missing attr |
| `NameError` | undefined name |
| `ImportError` / `ModuleNotFoundError` | import fails |
| `ZeroDivisionError` | `/ 0` |
| `FileNotFoundError` | file missing |
| `StopIteration` | iterator exhausted |
| `RecursionError` | stack overflow |
| `KeyboardInterrupt` | Ctrl+C |


## Files & I/O

| Mode | Meaning |
|---|---|
| `r` | read (default) |
| `w` | write (truncate) |
| `a` | append |
| `x` | create, error if exists |
| `b` | binary |
| `t` | text (default) |
| `+` | read & write |

| `pathlib.Path` | Purpose |
|---|---|
| `Path("a") / "b.txt"` | join |
| `p.exists()` / `is_file()` / `is_dir()` | check |
| `p.read_text()` / `p.write_text(s)` | text I/O |
| `p.read_bytes()` / `p.write_bytes(b)` | bytes I/O |
| `Path(".").glob("*.py")` | iterate matches |
| `p.parent`, `p.name`, `p.stem`, `p.suffix` | parts |


## Iterators & Generators

| Concept | Rule |
|---|---|
| Iterator | `__iter__` + `__next__` |
| Iterable | has `__iter__` |
| Generator func | uses `yield` |
| Generator expr | `(x for x in it)` |
| `next(it[, default])` | advance |
| `iter(x)` | get iterator |
| `yield from it` | delegate |


## Decorators

| Item | Notes |
|---|---|
| `@deco` | `func = deco(func)` |
| Must `return` wrapper | |
| Preserve metadata | `@functools.wraps(fn)` |
| Accept args | wrapper takes `*args, **kwargs` |
| Decorator with params | `def deco(n): def inner(fn): ...; return inner` |
| Built-ins | `@property`, `@classmethod`, `@staticmethod`, `@functools.lru_cache` |


## Built-in Functions

| Function | Purpose |
|---|---|
| `len(x)` | length |
| `range(a, b, step)` | sequence |
| `enumerate(it, start=0)` | `(i, v)` pairs |
| `zip(*its)` | combine |
| `map(f, it)` / `filter(f, it)` | transform / filter |
| `sorted(it, key=..., reverse=...)` | new sorted list |
| `reversed(it)` | reversed iterator |
| `sum`, `min`, `max`, `abs` | aggregates |
| `any(it)` / `all(it)` | bools |
| `type(x)` / `isinstance(x, T)` / `issubclass(C, B)` | type checks |
| `id(x)` / `hash(x)` | identity / hash |
| `repr(x)` / `str(x)` | repr / str |
| `getattr` / `setattr` / `hasattr` / `delattr` | dynamic attrs |
| `callable(x)` | callable check |
| `chr(n)` / `ord(c)` | char ↔ code |
| `bin` / `oct` / `hex` | base conversion |
| `format(x, spec)` | formatting |
| `iter(x)` / `next(it)` | iterator protocol |
| `eval(s)` / `exec(s)` | run code (⚠ unsafe) |
| `open(...)`, `help(...)`, `dir(...)`, `vars(...)` | misc |


## Standard Library

### `collections`

| Object | Use |
|---|---|
| `Counter` | count occurrences |
| `defaultdict(factory)` | dict with defaults |
| `OrderedDict` | insertion-ordered dict |
| `deque` | fast push/pop on both ends |
| `namedtuple` | tuple subclass with fields |
| `ChainMap` | layered dicts |

### `itertools`

| Function | Use |
|---|---|
| `chain(*its)` | concatenate |
| `product(a, b)` | cartesian product |
| `permutations(it, r)` / `combinations(it, r)` | combinatorics |
| `groupby(it, key)` | group consecutive |
| `count(start, step)` / `cycle(it)` / `repeat(x, n)` | infinite / repeat |
| `islice(it, n)` | lazy slice |
| `accumulate(it)` | running totals |

### `functools`

| Function | Use |
|---|---|
| `lru_cache` | memoize |
| `partial(fn, ...)` | partial application |
| `reduce(fn, it)` | fold |
| `wraps(fn)` | preserve metadata in decorators |
| `total_ordering` | fill comparison methods |

### Other modules

| Module | Highlights |
|---|---|
| `math` | `sqrt`, `pi`, `e`, `floor`, `ceil`, `log`, `sin`, `isclose` |
| `random` | `random`, `randint`, `choice`, `shuffle`, `sample`, `seed` |
| `statistics` | `mean`, `median`, `mode`, `stdev` |
| `datetime` | `date`, `datetime`, `timedelta`, `strftime`, `strptime` |
| `time` | `time()`, `sleep`, `perf_counter()` |
| `os` / `sys` | `path`, `environ`, `argv`, `exit` |
| `pathlib` | `Path` (preferred for files) |
| `json` | `loads`, `dumps`, `load`, `dump` |
| `csv` | `reader`, `writer`, `DictReader` |
| `re` | `match`, `search`, `findall`, `sub`, `compile` |
| `subprocess` | `run`, `check_output`, `Popen` |
| `argparse` | CLI args |
| `logging` | logging |
| `decimal` / `fractions` | exact numbers |


## Type Hints

| Hint | Meaning |
|---|---|
| `int`, `str`, `float`, `bool` | builtins |
| `list[int]` / `list[str]` (3.9+) | generic list |
| `dict[str, int]` | generic dict |
| `tuple[int, str]` | fixed tuple |
| `tuple[int, ...]` | variable tuple |
| `set[int]` / `frozenset[int]` | sets |
| `Optional[T]` / `T \| None` (3.10+) | nullable |
| `Union[A, B]` / `A \| B` | either |
| `Callable[[int, int], int]` | function |
| `Iterable[T]`, `Iterator[T]`, `Sequence[T]` | protocols |
| `Any`, `NoReturn`, `Literal[...]` | special |
| `TypeVar("T")` | generics |

> Hints are **not enforced** at runtime — use `mypy` / `pyright`.


## String Formatting

| Spec | Effect |
|---|---|
| `f"{x}"` | str |
| `f"{x!r}"` | repr |
| `f"{x=}"` | `x=value` (3.8+) |
| `{x:.2f}` | 2 decimals |
| `{x:>10}`, `{x:<10}`, `{x:^10}` | align |
| `{n:04d}` | zero-pad |
| `{n:x}`, `{n:o}`, `{n:b}` | hex / oct / bin |
| `{x:,}` | thousands separator |
| `{x:%}` | percent |
| `"{0} {1}".format(...)` | older style |
| `"%s %d" % (...)` | legacy |

```python
name, n = "Ann", 3.14159

f"{name} has {n:.2f}"           # "Ann has 3.14"
f"{n:>10.2f}"                   # right-align width 10
f"{n:<10}"                      # left-align
f"{n:^10}"                      # centered
f"{42:04d}"                     # "0042"
f"{255:x} {255:o} {255:b}"      # hex / oct / bin
f"{name!r}"                     # repr
f"{n=}"                         # "n=3.14159" (3.8+)

"{0} {1}".format("a", "b")
"%s = %d" % ("x", 5)
```


## Common Gotchas

| Pitfall | Fix |
|---|---|
| Mutable default | `def f(a=None): a = a or []` |
| `is` vs `==` | `is` only for `None`, `True`, `False` |
| Copy vs reference | `b = a.copy()` / `copy.deepcopy(a)` |
| Late binding in loops | `lambda i=i: i` |
| Float precision | `math.isclose` / `Decimal` |
| Empty truthiness | `[]`, `{}`, `""`, `0`, `None` → `False` |
| Immutable str | build new, don't index-assign |
| Dict key must be hashable | use tuple / frozenset |
| `except:` bare | catch `Exception` at least |
| Mutating while iterating | iterate over a copy |


## PEP 8

| Item | Convention |
|---|---|
| Variables / functions | `snake_case` |
| Classes | `PascalCase` |
| Constants | `UPPER_CASE` |
| Private | `_prefix` |
| Indentation | 4 spaces |
| Line length | ≤ 79–88 |
| Imports | stdlib → 3rd-party → local |
| Docstrings | `"""Summary."""` |
| Blank lines | 2 between top-level defs |

### Tools

| Tool | Purpose |
|---|---|
| `black` | formatter |
| `ruff` / `flake8` | linter |
| `mypy` / `pyright` | type checker |
| `pytest` | testing |
| `python -m venv .venv` | virtual environment |
| `pip install -r requirements.txt` | install deps |

```python
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
.venv\Scripts\activate           # Windows

pip install requests
pip freeze > requirements.txt
pip install -r requirements.txt
```

