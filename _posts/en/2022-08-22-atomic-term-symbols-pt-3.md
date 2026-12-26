---
layout: post
title:  "Atomic Term Symbols, Part 3: Examples, Shortcuts, and Hund's Rules"
categories: physical-chemistry
lang: en
published: true
---

# Introduction

This is Part 3 of an in-depth explanation of atomic term symbols. It is based on *Quantum Chemistry* by Levine and supplements chapter 8 of *Physical Chemistry: A Molecular Approach* by McQuarrie. A good understanding of preceding chapters, notably chapters 6 and 7, is required.

The notation used in this article is based on the latter textbook.

In [Part 1](/physical-chemistry/atomic-term-symbols-pt-1/) and [Part 2](/physical-chemistry/atomic-term-symbols-pt-2/), we went over the theoretical background of multi-electron atoms and term symbols. In this article, we are going to go over tips and tricks regarding term symbols, as well as Hund's Rules.

# Example: Carbon $1s^22s^22p^2$
$1s^22s^22p^2$ carbon consists of 6 electrons, which is a lot compared to our previous examples. The following are some of the microstates of $1s^22s^22p^2$.

![Some microstates of carbon 1s2 2s2 2p2](/assets/img/atomic-term-symbols/microstates_1.svg)

For all microstates, the four electrons of $1s$ and $2s$ subshells are the same. In addition, for these four electrons, the $M_L = m_{l1} + m_{l2} + \cdots = 0$ and $M_S = m_{s1} + m_{s2} + \cdots = 0$ as they cancel each other out.

![m_l and m_s of the filled 1s and 2s subshells cancel out](/assets/img/atomic-term-symbols/microstates_cancel_1.svg)

This is true for any filled subshells, like the $3d$ subshell below.

![m_l and m_s of a filled 3d subshell cancel out, giving M_L = 0 and M_S = 0](/assets/img/atomic-term-symbols/microstates_cancel_2.svg)

Therefore,

> Completely filled subshells do not contribute to the overall $M_L$ and $M_S$. Therefore, they can be ignored when determining term symbols.

As for the remaining two electrons of the $2p$ subshell, they can occupy any of the six spin orbitals in a way that obeys the Pauli exclusion principle, as shown below.

![All 15 microstates of 2p2](/assets/img/atomic-term-symbols/microstates_all.svg)

This results in 15 microstates. Mathematically speaking, assigning 2 equivalent electrons to 6 spin orbitals is the same as choosing 2 spin orbitals (without repetition or order) out of a total of 6. In general, $N$ equivalent electrons and $G$ spin orbitals results in the following number of microstates.

$$\frac{G!}{N!(G-N)!}$$

The number of microstates is equal to the number of actual states, as shown in part 2. Similar to approach 2 of part 2, we organize these microstates into a table, according to their $M_L$ and $M_S$. For each term symbol, we cancel one microstate from each of the possible $M_L$ and $M_S$ for that term symbol. We finish when there are no microstates remaining (thus no states remaining as well).

![The 15 microstates of 2p2 arranged by M_L and M_S](/assets/img/atomic-term-symbols/table_1.svg)

Before we deal with term symbols, notice how this table is symmetric vertically and horizontally. The entries of $M_L$ and $M_S$, of $-M_L$ and $M_S$, of $M_L$ and $-M_S$, and finally of $-M_L$ and $-M_S$ only differ in the sign of $m_l$ and $m_s$ of each electron. 

![Symmetry of the microstate table, with one quadrant highlighted](/assets/img/atomic-term-symbols/table_symmetry.svg)

Therefore,

> When setting up a table of microstates:
>
> 1. Fill in the entries for one quadrant (ex. $M_L \leq 0$ and $M_S \leq 0$)
> 2. Fill the remaining quadrants by exploiting the vertical and horizontal symmetry of the table.
> 3. Finish by counting all the entries and checking if the total number of microstates is correct.

Note that the process of drawing electron configurations and then filling in the table of microstates is somewhat redundant; save time by just starting with the table of microstates.

![The nine microstates assigned to 3P](/assets/img/atomic-term-symbols/table_2.svg)

The first term symbol that arises from this table is $^3P$, as the largest value of $M_S = +1$ (which implies $S = 1$) and simultaneously, the largest possible value of $M_L = +1$ (which implies $L = 1$). We cross out one entry from each $M_L$ and $M_S$ possible for $^3P$.

![The five microstates assigned to 1D, after crossing out 3P](/assets/img/atomic-term-symbols/table_4.svg)

The next term symbol is $^1D$, as $M_S = 0$ (which implies $S = 0$) and the largest value of $M_L = +2$ (which implies $L = 2$).

![The last microstate, assigned to 1S](/assets/img/atomic-term-symbols/table_6.svg)

The last term symbol is $^1S$, where $M_S = 0$ and $M_L = 0$ thus $S = 0$ and $L = 0$.

These are the term symbols:

![3P with 9 states, 1D with 5 states, 1S with 1 state](/assets/img/atomic-term-symbols/term_symbols_1.svg)

We have yet to fully specify these term symbols, notably the value of $J$. Recall how $J$ can have the values $\left\|L - S\right\|,\,\cdots,\,L + S$.

For $^3P$ ($L = 1$ and $S = 1$), $J_{\text{min}} = 0$ and $J_{\text{max}} = 2$. Therefore, $J = 2,\, 1,\, 0$ and the term symbols are $^3P_2$, $^3P_1$, and $^3P_0$.

For $^1D$ ($L = 2$ and $S = 0$), $J_{\text{min}} = 2$ and $J_{\text{max}} = 2$. Therefore, $J = 2$ and the term symbol is $^1D_2$.

For $^1S$ ($L = 0$ and $S = 0$), $J_{\text{min}} = 0$ and $J_{\text{max}} = 0$. Therefore, $J = 0$ and the term symbol is $^1S_0$.

Therefore, the term symbols for $1s^22s^22p^2$ carbon, or $np^2$ in general, are as follows.

![3P0, 3P1, 3P2, 1D2, and 1S0 with 1, 3, 5, 5, and 1 states](/assets/img/atomic-term-symbols/term_symbols_2.svg)

# Table of Possible Term Symbols

With the above procedure, a table of the term symbols for various electron configurations can be prepared.

| Electron configuration         | Term symbols (excluding $J$)                                                                                                            |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| $s^1$                          | $^2S$                                                                                                                                   |
| $p^1$; $p^5$                   | $^2P$                                                                                                                                   |
| $p^2$; $p^4$                   | $^3P$, $^1D$, $^1S$                                                                                                                     |
| $p^3$                          | $^4S$, $^2D$, $^2P$                                                                                                                     |
| $d^1$; $d^9$                   | $^2D$                                                                                                                                   |
| $d^2$; $d^8$                   | $^3F$, $^3P$, $^1G$, $^1D$, $^1S$                                                                                                       |
| $d^3$; $d^7$                   | $^4F$, $^4P$, $^2H$, $^2G$, $^2F$, $^2D(\text{two})$, $^2P$                                                                             |
| $d^4$; $d^6$                   | $^5D$, $^3H$, $^3G$, $^3F(\text{two})$, $^3D$, $^3P(\text{two})$, $^1I$, $^1G(\text{two})$, $^1F$, $^1D(\text{two})$, $^1S(\text{two})$ |
| $d^5$                          | $^6S$, $^4G$, $^4F$, $^4D$, $^4P$, $^2I$, $^2H$, $^2G(\text{two})$, $^2F(\text{two})$, $^2D(\text{three})$, $^2P$, $^2S$                |
| $s^2$; $\,p^6$; $\,d^{10}$; $\,\cdots$ | $^1S$                                                                                                                                   |

There are three things to note about this table.

First, some electron configurations produce two or more of the same term symbol. This is the exception where two or more energy states of the same electron configuration can have the same $L$, $M_L$, $S$, and $M_S$. For these cases, electron configuration alone is not a suitable substitute for energy when describing energy states (and levels).

Second, electron configurations consisting of only filled subshells are always $^1S$, as all $m_l$ and $m_s$ cancel out between all electrons, resulting in $M_L = 0$ and $M_S = 0$. In fact, like $M_L$ and $M_S$, $M_J$ always equals zero. Thus, $J = 0$ and their term symbol is indeed always $^1S_0$.

The last and most important point is about electron holes, which are the absence of electrons. Electron configurations with some electron holes (lack of electrons) have the same term symbols as those with the same number of electrons in the same subshell. In other words, adding $n$ electrons to an empty subshell is the same (with respect to angular momentum) as removing $n$ electrons from a full subshell. Holes act like electrons; they contribute to the overall angular momenta in the same way.

![Two electrons in 2p give the same term symbols as two holes in 2p](/assets/img/atomic-term-symbols/holes.svg)

Therefore, not only is it acceptable to replace electron holes with electrons to calculate $L$ and $S$, it is often easier to do so.

# Example 2: Excited $1s^22s^22p^43p^2$ Neon

Let us apply three useful points that we have learned until now on an excited neon configuration of $1s^22s^22p^43p^2$.

1. Completely filled subshells do not contribute to the overall $M_L$ and $M_S$, and thus can be ignored when determining term symbols.
2. Replace electron holes with electrons when calculating $L$ and $S$.
3. (From part 2) The addition of two angular momenta characterized by quantum numbers $j_1$ and $j_2$ results in a total angular momentum whose quantum number $J$ has the possible values $ J=\left\|j_1 - j_2\right\|,\,\cdots,\,j_1 + j_2$ 

From the $1s^22s^22p^43p^2$ configuration, we can ignore completely filled subshells and only deal with $2p^43p^2$ - all thanks to point 1.

With point 2, the $2p^43p^2$ configuration can be replaced with the $2p^23p^2$ configuration by replacing electron holes in the $2p$ subshell with electrons.

We are left with the $2p^23p^2$ configuration. This configuration consists of the $2p^2$ configuration and the $3p^2$ configuration. For an $np^2$ configuration (equivalent electrons), the term symbols are (without $J$) $^3P$, $^1D$, and $^1S$ (as we have calculated for ground state carbon). Between $2p^2$ and $3p^2$ subshells (which are non-equivalent electrons), the $L$ and $S$ of the term symbols (denoted $l_i$ and $s_i$ below) can be "added" according to point 3 to produce new term symbols characterizing $2p^23p^2$ as a whole.

A. Adding $^3P$ and $^3P$

| Term Symbol | &nbsp; &nbsp; $l_i$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_i$ &nbsp; &nbsp; |
|:-----------:|:-----:|:-----:|
|    $^3P$    |   1   |   1   |
|    $^3P$    |   1   |   1   |

| &nbsp; $l_1$ &nbsp; | &nbsp; $l_2$ &nbsp; | &nbsp; $L_{\text{min}}$ &nbsp; | &nbsp; $L_{\text{max}}$ &nbsp; |   &nbsp; $L$   &nbsp; |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   1   |   1   |     0     |     2     | 0, 1, 2 |

| &nbsp; $s_1$ &nbsp; | &nbsp; $s_2$ &nbsp; | &nbsp; $S_{\text{min}}$ &nbsp; | &nbsp; $S_{\text{max}}$ &nbsp; |  &nbsp;  $S$  &nbsp;  |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   1   |   1   |     0     |     2     | 0, 1, 2 |

⇒ $^5D$, $^5P$, $^5S$, $^3D$, $^3P$, $^3S$, $^1D$, $^1P$, and $^1S$

B. Adding $^3P$ and $^1D$ 

| Term Symbol | &nbsp; &nbsp; $l_i$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_i$ &nbsp; &nbsp; |
|:-----------:|:-----:|:-----:|
|    $^3P$    |   1   |   1   |
|    $^1D$    |   2   |   0   |

| &nbsp; &nbsp; $l_1$ &nbsp; &nbsp; | &nbsp; &nbsp; $l_2$ &nbsp; &nbsp; | &nbsp; &nbsp; $L_{\text{min}}$ &nbsp; &nbsp; | &nbsp; &nbsp; $L_{\text{max}}$ &nbsp; &nbsp; | &nbsp; &nbsp; &nbsp; &nbsp;  $L$ &nbsp; &nbsp; &nbsp; &nbsp;   |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   1   |   2   |     1     |     3     | 1, 2, 3 |

| &nbsp; $s_1$ &nbsp; | &nbsp; $s_2$ &nbsp; | &nbsp; $S_{\text{min}}$ &nbsp; | &nbsp; $S_{\text{max}}$ &nbsp; | &nbsp; &nbsp; &nbsp; $S$ &nbsp; &nbsp; &nbsp;   |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   1   |   0   |     1     |     1     |    1    |

⇒ $^3F$, $^3D$, and $^3P$

C. Adding $^1D$ and $^3P$

Same as B. Adding $^3P$ and $^1D$.

⇒ $^3F$, $^3D$, and $^3P$

D. Adding $^3P$ and $^1S$

| Term Symbol | &nbsp; &nbsp; $l_i$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_i$ &nbsp; &nbsp; |
|:-----------:|:-----:|:-----:|
|    $^3P$    |   1   |   1   |
|    $^1S$    |   0   |   0   |

| &nbsp; &nbsp; $l_1$ &nbsp; &nbsp; | &nbsp; &nbsp; $l_2$ &nbsp; &nbsp; | &nbsp; &nbsp; &nbsp; $L_{\text{min}}$ &nbsp; &nbsp; &nbsp; | &nbsp; &nbsp; &nbsp; $L_{\text{max}}$ &nbsp; &nbsp; &nbsp; | &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  $L$ &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   1   |   0   |     1     |     1     |    1    |

| &nbsp; &nbsp; $s_1$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_2$ &nbsp; &nbsp; | &nbsp; &nbsp; &nbsp; $S_{\text{min}}$ &nbsp; &nbsp; &nbsp; | &nbsp; &nbsp; &nbsp; $S_{\text{max}}$ &nbsp; &nbsp; &nbsp; |  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  $S$ &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   1   |   0   |     1     |     1     |    1    |

⇒ $^3P$

E. Adding $^1S$ and $^3P$

Same as D. Adding $^3P$ and $^1S$.

⇒ $^3P$

F. Adding $^1D$ and $^1D$

| Term Symbol | &nbsp; &nbsp; $l_i$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_i$ &nbsp; &nbsp; |
|:-----------:|:-----:|:-----:|
|    $^1D$    |   2   |   0   |
|    $^1D$    |   2   |   0   |

| &nbsp; &nbsp; $l_1$ &nbsp; &nbsp; | &nbsp; &nbsp; $l_2$ &nbsp; &nbsp; | &nbsp; &nbsp; $L_{\text{min}}$ &nbsp; &nbsp; | &nbsp; &nbsp; $L_{\text{max}}$ &nbsp; &nbsp;  |  &nbsp; $L$ &nbsp; |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   2   |   2   |     0     |     4     | 0, 1, 2, 3, 4 |

| &nbsp; $s_1$ &nbsp; | &nbsp; $s_2$ &nbsp; | &nbsp; $S_{\text{min}}$ &nbsp; | &nbsp; $S_{\text{max}}$ &nbsp; | &nbsp;  &nbsp; &nbsp; $S$  &nbsp; &nbsp; &nbsp;  |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   0   |   0   |     0     |     0     |    0    |

⇒ $^1G$, $^1F$, $^1D$, $^1P$, and $^1S$

G. Adding $^1D$ and $^1S$ 

| Term Symbol | &nbsp; &nbsp; $l_i$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_i$ &nbsp; &nbsp; |
|:-----------:|:-----:|:-----:|
|    $^1D$    |   2   |   0   |
|    $^1S$    |   0   |   0   |

| &nbsp; $l_1$ &nbsp; | &nbsp; $l_2$ &nbsp; | &nbsp; $L_{\text{min}}$ &nbsp; | &nbsp; $L_{\text{max}}$ &nbsp; |   &nbsp; &nbsp; &nbsp; $L$ &nbsp; &nbsp; &nbsp;   |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   2   |   0   |     2     |     2     |    2    |

| &nbsp; $s_1$ &nbsp; | &nbsp; $s_2$ &nbsp; | &nbsp; $S_{\text{min}}$ &nbsp; | &nbsp; $S_{\text{max}}$ &nbsp; | &nbsp;  &nbsp; &nbsp; $S$  &nbsp; &nbsp; &nbsp;  |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   0   |   0   |     0     |     0     |    0    |

⇒ $^1D$

H. Adding $^1S$ and $^1D$

Same as G. Adding $^1D$ and $^1S$.

⇒ $^1D$

I. Adding $^1S$ and $^1S$

| Term Symbol | &nbsp; &nbsp; $l_i$ &nbsp; &nbsp; | &nbsp; &nbsp; $s_i$ &nbsp; &nbsp; |
|:-----------:|:-----:|:-----:|
|    $^1S$    |   0   |   0   |
|    $^1S$    |   0   |   0   |

| &nbsp; $l_1$ &nbsp; | &nbsp; $l_2$ &nbsp; | &nbsp; $L_{\text{min}}$ &nbsp; | &nbsp; $L_{\text{max}}$ &nbsp; |   &nbsp; &nbsp; &nbsp; $L$ &nbsp; &nbsp; &nbsp;   |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   0   |   0   |     0     |     0     |    0    |

| &nbsp; $s_1$ &nbsp; | &nbsp; $s_2$ &nbsp; | &nbsp; $S_{\text{min}}$ &nbsp; | &nbsp; $S_{\text{max}}$ &nbsp; | &nbsp;  &nbsp; &nbsp; $S$  &nbsp; &nbsp; &nbsp;  |
|:-----:|:-----:|:---------:|:---------:|:-------:|
|   0   |   0   |     0     |     0     |    0    |

⇒ $^1S$

As a result, the term symbols for $1s^22s^22p^43p^2$ are:

$^5D$, $^5P$, $^5S$, $^3F$ (two), $^3D$ (three), $^3P$ (five), $^3S$, $^1G$, $^1F$, $^1D$ (four), $^1P$ (two), and $^1S$ (three).

If you count the number of states of each of these term symbols, it adds up to $225 = 15\times 15$, which checks out as it is equal to the number of microstates for $1s^22s^22p^43p^2$.

# Hund's Rules and Ground State

Until now, we were occupied with finding out *all* possible term symbols from an electron configuration. An important question to ask is "what is the *most stable* term symbol among all term symbols?" In other words, "what is the ground state of an atom?"[^1]

Three empirical rules by spectroscopist Friedrich Hund allow us to obtain the ground state term symbol.

1. The term symbol with the largest value of $S$ is the most stable.
2. For term symbols with the same value of $S$, the term symbol with the largest value of $L$ is the most stable.
3. For term symbols with the same value of $S$ and $L$, $J$ is used to determine the most stable term symbol.

    1. For a subshell less than half-filled, the term symbol with the *smallest* $J$ is the most stable.
    2. For a subshell more than half-filled, the term symbol with the *largest* $J$ is the most stable.

As an example, the term symbols of ground configuration $1s^22s^22p^2$ carbon are $^1S_0$, $^3P_2$, $^3P_1$, $^3P_0$, and $^1D_2$. The term symbols with the largest $S$ are $^3P_2$, $^3P_1$, and $^3P_0$. 

![3P0, 3P1, and 3P2 have the largest S](/assets/img/atomic-term-symbols/term_symbols_C_1.svg)

Among those term symbols, all three have the same $L$.

![3P0, 3P1, and 3P2 have the same L](/assets/img/atomic-term-symbols/term_symbols_C_2.svg)

Therefore, we move on to the third rule and use $J$ to determine the ground state term symbol. Because the $2p$ subshell is less than half-filled, we choose the term symbol with the smallest value of $J$. 

![3P0 has the smallest J, as the subshell is less than half-filled](/assets/img/atomic-term-symbols/term_symbols_C_3.svg)

As a result, $^3P_0$ is the ground state term symbol for carbon.

![3P0 is the ground state term symbol of carbon](/assets/img/atomic-term-symbols/term_symbols_C_4.svg)

These term symbols can be shown with an energy diagram similar to that at the end of Part 2.

![Energy diagram of the carbon term symbols, with 3P0 lowest](/assets/img/atomic-term-symbols/energy_diagram_2.svg)

When obtaining the ground state term symbol, it is not necessary to obtain *all* term symbols. There is an easier way that involves finding the microstate that is related to the ground state term symbol. We first start with the microstates with the largest value of $M_S$, in order to maximize $S$. This is the general chemistry version of Hund's Rules, and is deeply related to the quantum mechanical, spectroscopic version of Hund's Rules as well.

![The three microstates with M_S = +1, giving S = 1](/assets/img/atomic-term-symbols/microstates_C_1.svg)

Of those microstates, we choose the microstate with the largest value of $M_L$, in order to maximize $L$.

![The microstate with the largest M_L = +1, giving L = 1](/assets/img/atomic-term-symbols/microstates_C_2.svg)

As $S = 1$ and $L = 1$, the term symbol without $J$ is $^3P$. Calculating the remaining $J$ and choosing the right value according to Hund's Rules leaves us with the same ground state term symbol: $^3P_0$.

![S = 1 and L = 1 give 3P, and the smallest J gives 3P0](/assets/img/atomic-term-symbols/microstates_C_3.svg)

A more complicated example would be manganese, with a ground state electron configuration of $\left[\text{Ar}\right]3d^54s^2$. In total, there are 252 microstates for this configuration, which results in 16 term symbols. Finding all of them first would be slow and error-prone. With the method above, the ground state term symbol takes only a few steps.

We start with the microstate with the largest value of $M_S$.

![Five parallel spins in 3d for manganese, giving S = 5/2 and L = 0](/assets/img/atomic-term-symbols/microstate_Mn.svg)

Incidentally, there is only one microstate left, which leaves us with $M_L = 0$. Therefore, $L=0$ and the term symbol (without $J$) is $^6S$. 

As the $3d$ subshell is exactly half-filled, it presents a dilemma with determining $J$ using Hund's Rules. However, the only possible value of $J$ is $\frac{5}{2}$, so the ground state term symbol is $^6S_{5/2}$. 

Hund's Rules work very well for ground state electron configurations, but may fail for other excited configurations. In addition, Hund's Rules cannot be reliably used to determine the energy order between the term symbols. In essence, **use Hund's Rules only for the ground state of an atom.**

# Conclusion

When obtaining *all* term symbols of an electron configuration:

1. Ignore all filled subshells.
2. For each subshell, if the subshell is more than half-filled, replace electron holes with electrons. This works for $L$ and $S$, but use the original subshell for Hund's third rule.
2. Calculate $l_i$ and $s_i$ for subshells with equivalent electrons by setting up a table of microstates or by using the table of term symbols above.
3. Calculate the total $L$ and $S$ by adding the $l_i$ and $s_i$ of all subshells (non-equivalent electrons)
4. Calculate $J$ for each combination of $L$ and $S$

When obtaining the *ground state* term symbol with all term symbols already known - Hund's Rules:

1. The term symbol with the largest value of $S$ is the most stable.
2. For term symbols with the same value of $S$, the term symbol with the largest value of $L$ is the most stable.
3. For term symbols with the same value of $S$ and $L$, $J$ is used to determine the most stable term symbol.

    1. For a subshell *less than* half-filled, the term symbol with the *smallest* $J$ is the most stable.
    2. For a subshell *more than* half-filled, the term symbol with the *largest* $J$ is the most stable.

When obtaining the *ground state* term symbol *without knowing the term symbols*:

1. Start with microstates with the maximum value of $M_S$. This $M_S = S$.
2. Choose the microstate with the maximum value of $M_L$. This $M_L = L$.
3. Calculate $J$ with $L$ and $S$. Choose the correct $J$ according to Hund's Rules.


# Footnotes

[^1]: Most textbooks refer to the most stable term symbol as "the ground state", even though it should really be referred to as "the ground level". In line with most textbooks, this article refers to such ground level term symbol as "the ground state term symbol".