---
title: "Libft"
date: 2026-11-12
draft: false
tags: ["42", "static library"]
categories: ["personal-projects"]
---

<figure style="width: 75%;">
    <img src="/libft/ok-lets-go.gif" alt="Okay, let's go !" />
    <figcaption>POV: You showing your libft to your corrector (he's not impressed)</figcaption>
</figure>

It's been more than a year since my first day as a 42 student.\
**A lot** has happened since then, but since I finally have more free time, I think it would be nice to talk about the projects I've completed there.

Disclaimer: I got accepted after attending *September's C piscine in 2025*, which means I was part of the very last students to be on the old `"v2-v3"` curriculum. So while the `libft`, `ft_printf` and `get_next_line` projects stayed the same, `push_swap` was updated, and everything after is different on the current `"42Next"` curriculum until `ft_transcendence`.\
But for now, it doesn't matter the slightest.

---
## Project description
<img src="/libft/c-book.jpg" alt="C language book" style="width: 75%" />

`LibFT` (short for **Library Forty-Two** if you wondered) is the very first mandatory project of the curriculum.\
The goal is simple, *you have to make... a static library.*

This project must be entirely written in `C`, \
About half of the mandatory functions are recreations of standard `libc` functions (strcmp, atoi, memset, calloc, …), the other half are “made up” (but useful) functions. The bonus part consists of once again “made up” linked-lists functions.

With the entire mandatory and bonus functions, we have to write 43 of them. Not 42.\
They kinda missed an opportunity right there, but whatever...

### Functions to code
<details>
<summary><strong>Click to expand the full 43-function breakdown</strong></summary>

| Function Name | Mandatory / Bonus | Original Header | Man Page | Key Knowledge |
| :--- | :--- | :--- | :--- | :--- |
| `ft_isalpha` | Mandatory | `<ctype.h>` | `isalpha(3)` | ASCII table layout & basic bitwise/range checks |
| `ft_isdigit` | Mandatory | `<ctype.h>` | `isdigit(3)` | Character encoding vs. actual integer values |
| `ft_isalnum` | Mandatory | `<ctype.h>` | `isalnum(3)` | Function composition & code reuse |
| `ft_isascii` | Mandatory | `<ctype.h>` | `isascii(3)` | Standard 7-bit ASCII boundaries (`0` to `127`) |
| `ft_isprint` | Mandatory | `<ctype.h>` | `isprint(3)` | Control characters vs. printable range (`32` to `126`) |
| `ft_strlen` | Mandatory | `<string.h>` | `strlen(3)` | Null-terminated strings (`\0`) & `size_t` unsigned arithmetic |
| `ft_memset` | Mandatory | `<string.h>` | `memset(3)` | Raw memory manipulation via `void *` & `unsigned char *` casting |
| `ft_bzero` | Mandatory | `<strings.h>` | `bzero(3)` | Zeroing out memory blocks safely (deprecated in POSIX, still useful) |
| `ft_memcpy` | Mandatory | `<string.h>` | `memcpy(3)` | Byte-by-byte memory copying & Undefined Behavior on overlapping buffers |
| `ft_memmove` | Mandatory | `<string.h>` | `memmove(3)` | Handling overlapping memory regions by copying backwards when needed |
| `ft_strlcpy` | Mandatory | `<string.h>` | `strlcpy(3)` | Safe string copying (BSD extension) & preventing buffer overflows |
| `ft_strlcat` | Mandatory | `<string.h>` | `strlcat(3)` | Safe string concatenation & understanding return values for truncation detection |
| `ft_toupper` | Mandatory | `<ctype.h>` | `toupper(3)` | ASCII case offset (`32` / bit manipulation) |
| `ft_tolower` | Mandatory | `<ctype.h>` | `tolower(3)` | ASCII case offset & preserving non-alphabetic characters |
| `ft_strchr` | Mandatory | `<string.h>` | `strchr(3)` | Pointer arithmetic & handling searches for the `\0` terminator itself |
| `ft_strrchr` | Mandatory | `<string.h>` | `strrchr(3)` | Reverse string traversal using pointers |
| `ft_strncmp` | Mandatory | `<string.h>` | `strncmp(3)` | Lexicographical comparison & `unsigned char` casting for extended ASCII |
| `ft_memchr` | Mandatory | `<string.h>` | `memchr(3)` | Scanning raw byte buffers regardless of null bytes |
| `ft_memcmp` | Mandatory | `<string.h>` | `memcmp(3)` | Raw memory comparison vs. string comparison |
| `ft_strnstr` | Mandatory | `<string.h>` | `strnstr(3)` | Bounded substring search (needle in a haystack) |
| `ft_atoi` | Mandatory | `<stdlib.h>` | `atoi(3)` | String parsing, whitespace handling, sign tracking, and integer overflow behavior |
| `ft_calloc` | Mandatory | `<stdlib.h>` | `calloc(3)` | Heap allocation (`malloc`), zero-initialization, and multiplication overflow protection (`nmemb * size`) |
| `ft_strdup` | Mandatory | `<string.h>` | `strdup(3)` | Combining `strlen`, `malloc`, and `memcpy` to duplicate data on the heap |
| `ft_substr` | Mandatory | *Custom (42)* | *N/A* | Dynamic substring extraction, bounds clamping, and defensive heap allocation |
| `ft_strjoin` | Mandatory | *Custom (42)* | *N/A* | Allocating exact buffer sizes (`len1 + len2 + 1`) & concatenating on the heap |
| `ft_strtrim` | Mandatory | *Custom (42)* | *N/A* | Dual-pointer trimming from both ends using lookup sets |
| `ft_split` | Mandatory | *Custom (42)* | *N/A* | Tokenization, 2D array allocation (`char **`), and clean rollback (`free`) on mid-way `malloc` failure |
| `ft_itoa` | Mandatory | *Custom (42)* | *N/A* | Base-10 digit counting, handling `INT_MIN` (`-2147483648`) without overflow |
| `ft_strmapi` | Mandatory | *Custom (42)* | *N/A* | Function pointers in C (`char (*f)(unsigned int, char)`) & functional mapping |
| `ft_striteri` | Mandatory | *Custom (42)* | *N/A* | In-place mutation via function pointers (`void (*f)(unsigned int, char*)`) |
| `ft_putchar_fd` | Mandatory | *Custom (42)* | *N/A* | Low-level `write()` syscall & Unix file descriptors (`0`, `1`, `2`) |
| `ft_putstr_fd` | Mandatory | *Custom (42)* | *N/A* | Writing byte buffers to arbitrary file descriptors |
| `ft_putendl_fd` | Mandatory | *Custom (42)* | *N/A* | Stream output formatting with newline termination |
| `ft_putnbr_fd` | Mandatory | *Custom (42)* | *N/A* | Recursive/iterative integer printing directly to a file descriptor without `printf` |
| `ft_lstnew` | Bonus | *Custom (42)* | *N/A* | Struct allocation (`t_list`) & initializing `void *content` nodes |
| `ft_lstadd_front` | Bonus | *Custom (42)* | *N/A* | Double pointers (`t_list **`) & updating the head of a singly linked list in `O(1)` |
| `ft_lstsize` | Bonus | *Custom (42)* | *N/A* | Linear traversal (`O(n)`) of pointer-linked structures |
| `ft_lstlast` | Bonus | *Custom (42)* | *N/A* | Pointer chasing until `node->next == NULL` |
| `ft_lstadd_back` | Bonus | *Custom (42)* | *N/A* | Appending nodes & handling the edge case of an initially empty list (`*lst == NULL`) |
| `ft_lstdelone` | Bonus | *Custom (42)* | *N/A* | Custom destructor callbacks (`void (*del)(void *)`) to prevent memory leaks |
| `ft_lstclear` | Bonus | *Custom (42)* | *N/A* | Safely freeing an entire linked list without dereferencing freed pointers |
| `ft_lstiter` | Bonus | *Custom (42)* | *N/A* | Iterating over generic `void *` payloads with function pointers |
| `ft_lstmap` | Bonus | *Custom (42)* | *N/A* | Deep-copying a linked list while transforming payloads, plus full cleanup on allocation failure |

</details>

---
## What I've learned 
<img src="/libft/lain-c-lang.jpg" alt="C class in Serial Expericents Lain" style="width: 75%" />

To be clear, I was pretty experienced at programming already and C was the first language I've learned. So not much about the language itself...\
However, it was a good refresher for pointers, memory allocation and such.

The biggest thing I've learned during this project has to be Makefiles, or at least how to write a decent one.\
I won't give any tips for that, but the [official make documentation](https://www.gnu.org/software/make/manual/make.html) can help a lot.

For C programming, aside from the original function's `man` page, 90% of the time the [GeeksforGeeks](https://www.geeksforgeeks.org/) articles were more than enough to learn anything I needed.\
PDF files from universities also usually come up on search engines, they're very usefull for more complex topics. Of course, there is also AI nowadays.\
Like many 42 students, I think the biggest thing I've learned was *how to learn anything*, or at least find everything I need to do so.

---
## Less interesting stuff
<img src="/libft/vibe-code.gif" alt="Vibe coding" style="width: 50%;" />

Here's some information that could be useful for new 42 students.
<details>
<summary><strong>Some tips for this project</strong></summary>

- I would recommend to **read the norm PDF** before writing any code
- After that, a good first step is the `Makefile`
- While you *can* already use `VSCode` or `CLion`, try not relying too much on plugins yet
- You'll see that you can sometimes use existing functions to simplify others
- You'll also learn why it can in some cases be unoptimal to do so
- Know your code, especially the harder parts
- Before setting your project as finished, clone it into `~/.goifre` to make sure it is up to date (and **normed**)
- **Talk to people!**
</details>

<details>
<summary><strong>About the whole “This project doesn’t make any sense” bullshit</strong></summary>

You may wonder what is the point of recreating *the easy stuff* from libC anyway.\
Well, while I’m not writing this post to talk about the direction 42 is taking, in my opinion one of the big drawbacks these days is that *not much is explained to students anymore*.

1. This project should **not** be too difficult because it’s the first one since the *C piscine*.
2. This project **cannot** really be in Python. I won't argue about why, that's just how it is.
3. Students should **not** try too hard on this project at first. This is important.

I hate to break it to you, but if you’re a brand new 42 student, you’re (probably) still pretty bad at writing code and that's why you're in a school.\
No matter how much effort you put in your “perfect” libft, it will look like some kind of a war crime to your eyes in a few months anyway.\
Also, 42Next students seem to forget that on v2-v3, we also had to learn another language after C (but it was `C++` instead of Python).

Back in the old “no curriculum” days, the whole point of your libft is that it **grew with you**, after validation you were **expected** to go back to it and add usefull stuff continuously.\
Basically as long as you don’t try to be a smartass and obfuscate code in the libft, it’s a good idea to add functions you’ll need for other projects.

- You have just validated `ft_printf` ? Good job! **Add it to your libft**.
- The `miniLibX` is a pain to use and needs a function to make your life easier? **Add it to your libft**.
- You’re a real nerd so you have completed `libasm` or `ft_malloc`? **Your libft must be pretty awesome**!

Your programs deserve a great toolbox after all.
</details>

<details>
<summary><strong>A note on testing 42 projects</strong></summary>

You will learn soon enough that the best way to learn at 42 is to ask more experienced students to try to **break your project**, and spoiler: **they will**.

 Most of the time, they’ll happily do it. Because it’s always fun to destroy in 2 minutes tops all your weeks of work (don’t take it personally, everybody went through it).\
 But mostly because as you should know, *42’s whole concept is based on peer-learning*.\
Of course, that should not be a reason to skip the second best way to test your projects:

**Write your ___OWN___ tester**.

Like your libft, best case scenario your tester will get better as you go through the curriculum. You don’t have to write a tester per project, just add new test cases as you go.\
To be honest, I would not recommend empiric tests in a main.c file, as it’s messy and inefficient. Making a tester is also a great way to learn a new programming language!

And please, don’t use those shitty-ass testers on Github that everybody uses. I’m serious. Make *your* shitty-ass tester, at least you’ll know why it’s shitty.

Some of the worst cases of “I don’t even know why I coded that” were the result of people trying to get all the OKs of the `Francinette` (no offense).\
 Oh and on the same note **don’t let other students bully you** because the Francinette (again, no offense) isn’t all green. Only assholes not skilled enough to test projects themselves do that, and 99% of the time they don’t even know why it breaks.\
The vast majority of students are nice, but sadly even at 42 there is always a minority that will try anything to feel superior to everyone else...

Don't hesitate to go talk to the Bocal if someone is unfair or anything like that.
</details>

<details>
<summary><strong>A note on AI</strong></summary>

Ok so, I think generative AI is a great tool.

I know that not many people at 42 would openly agree (even though a *lot* of them abuse AI for their projects nowadays).\
Frankly, I can't blame them, as current students we can't help but think our future really does look pretty bleak in comparaison to what it used to be for previous generations.\
But if even *Linus "[Fuck you Nvidia](https://youtu.be/OF_5EKNX0Eg)" Torvalds* and *John "[Q_rsqrt()](https://en.wikipedia.org/wiki/Fast_inverse_square_root#Overview_of_the_code)" Carmack* aren't against it, I think it's not going anywhere and it can really be useful.

**HOWEVER** these guys ***really*** know their stuff, more than me, probably more than you.

I'm not saying you should not using AI, but use it to get better. Vibe-coding is the best way to develop a long lasting case of [Dunning-Kruger](https://en.wikipedia.org/wiki/Dunning%E2%80%93Kruger_effect). You don't want that.

Using AI for directions when you start a new project and don't know where to begin and what to look up is great.\
Using it for vibe-coding as a learner is borderline stupid.
</details>
