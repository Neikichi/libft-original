# libft — 42 Standard C Library (m0)

> **42KL Core — Module 0**

The foundational 42 project: a hand-rolled re-implementation of essential C standard library functions, plus a set of extra utilities and a bonus linked-list API. This is the earliest version of libft, kept here as a reference alongside the later, extended version.

---

## 📁 Project Structure

```
m0/libft/
├── libft.h          # All function prototypes
├── ft_*.c           # Individual function implementations
└── Makefile
```

---

## 📚 Implemented Functions

### Part 1 — Libc Re-implementations

| Function | Description |
|---|---|
| `ft_isalpha` | Checks if character is alphabetic |
| `ft_isdigit` | Checks if character is a decimal digit |
| `ft_isalnum` | Checks if character is alphanumeric |
| `ft_isascii` | Checks if character is in ASCII range |
| `ft_isprint` | Checks if character is printable |
| `ft_strlen` | Returns the length of a string |
| `ft_memset` | Fills a memory region with a constant byte |
| `ft_bzero` | Zeroes a block of memory |
| `ft_memcpy` | Copies memory (non-overlapping) |
| `ft_memmove` | Copies memory (handles overlapping regions) |
| `ft_strlcpy` | Size-bounded string copy |
| `ft_strlcat` | Size-bounded string concatenation |
| `ft_toupper` | Converts character to uppercase |
| `ft_tolower` | Converts character to lowercase |
| `ft_strchr` | Finds first occurrence of character in string |
| `ft_strrchr` | Finds last occurrence of character in string |
| `ft_strncmp` | Compares up to `n` characters of two strings |
| `ft_memchr` | Scans memory for a byte value |
| `ft_memcmp` | Compares two memory regions |
| `ft_strnstr` | Finds substring within a length-limited string |
| `ft_atoi` | Converts ASCII string to integer |
| `ft_calloc` | Allocates zero-initialised memory |
| `ft_strdup` | Duplicates a string on the heap |

### Part 2 — Additional Functions

| Function | Description |
|---|---|
| `ft_substr` | Extracts a substring from a string |
| `ft_strjoin` | Joins two strings into a new allocation |
| `ft_strtrim` | Trims a set of characters from both ends |
| `ft_split` | Splits a string by delimiter into a `NULL`-terminated array |
| `ft_itoa` | Converts an integer to its string representation |
| `ft_strmapi` | Creates a new string by mapping a function over each character |
| `ft_striteri` | Applies a function to each character in-place (with index) |
| `ft_putchar_fd` | Writes a character to a file descriptor |
| `ft_putstr_fd` | Writes a string to a file descriptor |
| `ft_putendl_fd` | Writes a string followed by a newline to a fd |
| `ft_putnbr_fd` | Writes an integer to a file descriptor |

### Bonus — Linked List

| Function | Description |
|---|---|
| `ft_lstnew` | Allocates and returns a new list node |
| `ft_lstadd_front` | Prepends a node to a list |
| `ft_lstadd_back` | Appends a node to a list |
| `ft_lstsize` | Counts the number of nodes in a list |
| `ft_lstlast` | Returns the last node |
| `ft_lstdelone` | Frees a single node using a provided delete function |
| `ft_lstclear` | Frees all nodes in a list |
| `ft_lstiter` | Applies a function to every node's content |
| `ft_lstmap` | Creates a new list by transforming each node |

---

## 🔧 Data Structures

```c
typedef struct s_list {
    void          *content;
    struct s_list *next;
} t_list;
```

---

## 🛠️ Build

```bash
# Compile libft.a (mandatory)
make

# Compile with bonus linked-list functions
make bonus

# Clean object files
make clean

# Full clean
make fclean

# Rebuild
make re
```

---

## 🚀 Usage

```c
#include "libft.h"

int main(void) {
    char *s = ft_strdup("Hello, 42!");
    ft_putendl_fd(s, 1);
    free(s);
    return 0;
}
```

```bash
gcc -Wall -Wextra -Werror main.c -L. -lft -o program
```

---

## 📝 Notes

- All functions mirror the behaviour of their standard library counterparts unless otherwise specified.
- `ft_split` returns a heap-allocated `NULL`-terminated array; each element and the array itself must be freed.
- This version predates the extended `libft` in `Core/libft/` which adds `ft_printf`, `get_next_line`, and additional helpers.
