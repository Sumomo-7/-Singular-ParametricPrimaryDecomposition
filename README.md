# Parametric Primary Decomposition
This repository provides a `SINGULAR` implementation of algorithms for computing a *comprehensive primary decomposition system* of a parametric polynomial ideal using the primary decomposition over the rational function field and *comprehensive Groebner systems*. 

The project is currently under active development. The implementation may change significantly between versions, and some functionalities may still be experimental. Updates, improvements, and bug fixes will be released as the project evolves.

## Overview

**`paraprimdec(F, Paras, Vars, RingVar, RingAll, ["generic"])`**\
The main function of the library. `paraprimdec` computes a comprehensive primary decomposition system of the parametric polynomial ideal $\langle F \rangle$.

**Given**
- `F`: `ideal` defined in `RingAll`,
- `Paras`: list of paramters,
- `Vars`: list of variables,
- `RingVar`: polynomial ring where only elements of `Vars` are considered as variables while elements of `Paras` are used for transcendental extension,
- `RingAll`: polynomial ring where both elements of `Vars` and `Paras` considered as variables,
- `"generic"`(optional): if specified, computations are performed using generic Groebner bases approach of [K.Nabeshima](https://link.springer.com/article/10.1007/s00200-023-00620-8). if `"generic"` is omitted, all computations are performed over ordinary polynomial ring `RingAll`.
>[!WARNING]Although `"generic"` is optional, the ordinary method(relied on primary decomposition over parametric polynomial ring w.r.t. a block monomial ordering) is still under development and may fail or return results that are correct (for example, a result that is not a primary decomposition). We recommend using `"generic"` for now.

**Find**

**When characteristic of the field is 0:**

`[[[[Q_{11}, P_{11}], ..., [Q_{1r_1}, P_{1r_1}]], E_1, N_1, H_1], ..., [[[Q_{s1}, P_{s1}], ..., [Q_{sr_s}, P_{sr_s}]], E_s, N_s, H_s]]`, where
- `[[Q_{i1}, P_{i1}], ..., [Q_{ir_i}$, P_{ir_i}]]`: a list of pairs of primary ideal $Q_{ij}$ of $\mathbb{Q}[A][X]$ and its asscociated prime, as well as its radical $P_{ij}$,
- `E_i`: ideal of $\mathbb Q[A]$,
- `N_i`: list of polynomials of $\mathbb Q[A]$,
- `H_i`: list of irreducible polynomials of $\mathbb{Q}[A][X]$, \
such that for parameter values $\alpha \in \mathbb{V}(E_i) \setminus \mathbb{V}(\prod_{h \in N_i}h)$, if for ever polynomial $f(A, X)$ of $H_i$, the specialized polynomial $\sigma_\alpha(f) = f(\alpha, X)$ is irreducible on $\mathbb{Q}[X]$, then $\{\sigma_\alpha(Q_{i1}), \ldots, \sigma_\alpha(Q_{ir_i})\}$ is a primary decomposition of the ideal $\langle \sigma_\alpha(F) \rangle$ ($i = 1, \ldots, s$).

**When characteristic of the field is positive:**

>[!NOTE]Over finite fields, the computation does not involve the set `H` that arises in characteristic 0. This is because the irreducibility of the parametric polynomials can be decided algorithmically over finite fields. The relevant algorithm, however, has doubly exponential complexity in the degree of the polynomials, so computations may become impractical for fields of large characteristic.<br>
The current implementation favors mathematical completeness, mainly serving as an algorithmic and constructive proof. Its performance can be limited in practice, especially for fields of large characteristic; improving this is a possible direction for future work. For practical computations over finite fields, we recommend using a small characteristic, such as 3, 5, or 7.

`[[[[Q_{11}, P_{11}], ..., [Q_{1r_1}, P_{1r_1}]], E_1, N_1], ..., [[[Q_{s1}, P_{s1}], ..., [Q_{sr_s}, P_{sr_s}]], E_s, N_s]]`, where
- `[[Q_{i1}, P_{i1}], ..., [Q_{ir_i}$, P_{ir_i}]]`: a list of pairs of primary ideal $Q_{ij}$ of $\mathbb{F}_q[A][X]$ and its asscociated prime, as well as its radical $P_{ij}$,
- `E_i`: ideal of $\mathbb F_q [A]$,
- `N_i`: list of polynomials of $\mathbb F_q [A]$,
such that for parameter values $\alpha \in \mathbb{V}(E_i) \setminus \mathbb{V}(\prod_{h \in N_i}h)$, $\{\sigma_\alpha(Q_{i1}), \ldots, \sigma_\alpha(Q_{ir_i})\}$ is a primary decomposition of the ideal $\langle \sigma_\alpha(F) \rangle$ ($i = 1, \ldots, s$).

## Example

```C++
//Input
LIB "path/to/PARAprimdec.lib";
option(redSB);
option(noredefine);

ring RingVar = (0, a, b), (x, y), dp;
ring RingAll = 0, (x, y, a, b), (dp(2), dp);
ideal F = x2 - a, bxy;
list Paras = a, b;
list Vars = x, y;

paraprimdec(F, Paras, Vars, RingVar, RingAll, "generic");

//Output
[1]:
   [1]:
      [1]:
         [1]:
            _[1]=y
            _[2]=x2-a
         [2]:
            _[1]=y
            _[2]=x2-a
   [2]:
      _[1]=0
   [3]:
      [1]:
         a
      [2]:
         b
   [4]:
      [1]:
         x2-a
[2]:
   [1]:
      [1]:
         [1]:
            _[1]=x
         [2]:
            _[1]=x
      [2]:
         [1]:
            _[1]=y
            _[2]=x2
         [2]:
            _[1]=y
            _[2]=x
   [2]:
      _[1]=a
   [3]:
      [1]:
         b
   [4]:
      empty list
[3]:
   [1]:
      [1]:
         [1]:
            _[1]=x
         [2]:
            _[1]=x
      [2]:
         [1]:
            _[1]=y
            _[2]=x2
         [2]:
            _[1]=y
            _[2]=x
   [2]:
      _[1]=a
   [3]:
      [1]:
         b
   [4]:
      empty list
[4]:
   [1]:
      [1]:
         [1]:
            _[1]=x
         [2]:
            _[1]=x
      [2]:
         [1]:
            _[1]=y
            _[2]=x2
         [2]:
            _[1]=y
            _[2]=x
   [2]:
      _[1]=a
   [3]:
      [1]:
         b
   [4]:
      empty list
[5]:
   [1]:
      [1]:
         [1]:
            _[1]=x2
         [2]:
            _[1]=x
   [2]:
      _[1]=b
      _[2]=a
   [3]:
      [1]:
         1
   [4]:
      empty list
[6]:
   [1]:
      [1]:
         [1]:
            _[1]=x2-a
         [2]:
            _[1]=x2-a
   [2]:
      _[1]=b
   [3]:
      [1]:
         a
   [4]:
      [1]:
         x2-a
```
Take a look at the first branch of the output:
```C++
[1]:
   [1]:
      [1]:
         [1]:
            _[1]=y
            _[2]=x2-a
         [2]:
            _[1]=y
            _[2]=x2-a
   [2]:
      _[1]=0
   [3]:
      [1]:
         a
      [2]:
         b
   [4]:
      [1]:
         x2-a
```
this means that for parameters specialization $(a, b) \in \mathbb{Q}^2$ s.t. $a \neq 0$ nor $b \neq 0$, $\langle y, x^2-a \rangle$ will be the primary decomposition for ideal $\langle F \rangle = \langle x^2 - a, bxy \rangle$ if $x^2-a$ is irreducible in $\mathbb{Q}[X]$. For example, 
- $(a, b) = (3, 1)$, then $\langle y, x^2-3 \rangle$ is the primary decomposition for $\langle x^2 - 3, xy \rangle$, 
- $(a, b) = (4, 1)$, then $\langle y, x^2-4 \rangle$ is **NOT** a primary decomposition for $\langle x^2 - 4, xy \rangle$, since $x^2-4$ is reducible and $\langle y, x^2-4 \rangle = \langle y, x-2 \rangle \cap \langle y, x+2 \rangle$. 

Now we demonstrate the usage of `paraprimdec` over a finite field.

```C++
//Input
LIB "path/to/PARAprimdec.lib";
option(redSB);
option(noredefine);

ring RingVar = (5, a, b), (x, y), dp;
ring RingAll = 5, (x, y, a, b), (dp(2), dp);
ideal F = x2 - a, bxy;
list Paras = a, b;
list Vars = x, y;

paraprimdec(F, Paras, Vars, RingVar, RingAll, "generic");

//Output
[1]:
   [1]:
      [1]:
         [1]:
            _[1]=y
            _[2]=x2-a
         [2]:
            _[1]=y
            _[2]=x2-a
   [2]:
      _[1]=0
   [3]:
      [1]:
         a
      [2]:
         b
      [3]:
         a+1
      [4]:
         a-1
[2]:
   [1]:
      [1]:
         [1]:
            _[1]=x
         [2]:
            _[1]=x
      [2]:
         [1]:
            _[1]=y
            _[2]=x2
         [2]:
            _[1]=y
            _[2]=x
   [2]:
      _[1]=a
   [3]:
      [1]:
         b
[3]:
   [1]:
      [1]:
         [1]:
            _[1]=x2
         [2]:
            _[1]=x
   [2]:
      _[1]=b
      _[2]=a
   [3]:
      empty list
[4]:
   [1]:
      [1]:
         [1]:
            _[1]=x2
         [2]:
            _[1]=x
   [2]:
      _[1]=b
      _[2]=a
   [3]:
      empty list
[5]:
   [1]:
      [1]:
         [1]:
            _[1]=x2-a
         [2]:
            _[1]=x2-a
   [2]:
      _[1]=b
   [3]:
      [1]:
         a
      [2]:
         a+1
      [3]:
         a-1
[6]:
   [1]:
      [1]:
         [1]:
            _[1]=x2
         [2]:
            _[1]=x
   [2]:
      _[1]=b
      _[2]=a
   [3]:
      empty list
[7]:
   [1]:
      [1]:
         [1]:
            _[1]=x+2
         [2]:
            _[1]=x+2
      [2]:
         [1]:
            _[1]=x-2
         [2]:
            _[1]=x-2
   [2]:
      _[1]=b
      _[2]=a+1
   [3]:
      empty list
[8]:
   [1]:
      [1]:
         [1]:
            _[1]=x+1
         [2]:
            _[1]=x+1
      [2]:
         [1]:
            _[1]=x-1
         [2]:
            _[1]=x-1
   [2]:
      _[1]=b
      _[2]=a-1
   [3]:
      empty list
[9]:
   [1]:
      [1]:
         [1]:
            _[1]=y
            _[2]=x-2
         [2]:
            _[1]=y
            _[2]=x-2
      [2]:
         [1]:
            _[1]=y
            _[2]=x+2
         [2]:
            _[1]=y
            _[2]=x+2
   [2]:
      _[1]=a+1
   [3]:
      [1]:
         b
[10]:
   [1]:
      [1]:
         [1]:
            _[1]=x+2
         [2]:
            _[1]=x+2
      [2]:
         [1]:
            _[1]=x-2
         [2]:
            _[1]=x-2
   [2]:
      _[1]=b
      _[2]=a+1
   [3]:
      empty list
[11]:
   [1]:
      [1]:
         [1]:
            _[1]=y
            _[2]=x-1
         [2]:
            _[1]=y
            _[2]=x-1
      [2]:
         [1]:
            _[1]=y
            _[2]=x+1
         [2]:
            _[1]=y
            _[2]=x+1
   [2]:
      _[1]=a-1
   [3]:
      [1]:
         b
[12]:
   [1]:
      [1]:
         [1]:
            _[1]=x+1
         [2]:
            _[1]=x+1
      [2]:
         [1]:
            _[1]=x-1
         [2]:
            _[1]=x-1
   [2]:
      _[1]=b
      _[2]=a-1
   [3]:
      empty list
```

## Installation
This package consists of a SINGULAR library file, `paraprimdec2.lib`.
>[!NOTE]`PARAprimdec.lib` is an earlier implementation that is no longer maintained and replaced by `paraprimdec2.lib`. `PARAprimdec.lib` can still be imported and may work, but its results have not been verified. We recommend using `paraprimdec2.lib` instead.

Download `paraprimdec2.lib` from this repository and load it into SINGULAR by executing
```C++
"path/to/paraprimdec2.lib"; 
```
where `path/to/` should be replaced by the actual location of the file on your system.

After the library has been loaded successfully, procedures provided by the package become available in the current SINGULAR session.