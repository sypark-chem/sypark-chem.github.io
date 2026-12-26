---
layout: post
title:  "d Orbitals and Crystal Field Splitting without Group Theory"
categories: general-chemistry
lang: en
published: true
---

# Introduction

Among atomic orbitals, the most interesting orbitals are arguably the $d$ orbitals. Not only are they important in inorganic chemistry and organometallic chemistry, they also look more interesting than the simpler $s$ or $p$ orbitals without being too complicated like the $f$ orbitals.

Among a set of five $d$ orbitals, the orbital with the most interesting shape is the $d_{z^2}$ orbital. How come other $d$ orbitals have four symmetrical lobes, whereas the $d_{z^2}$ orbital has two opposing lobes with a ring in the middle? In this article, we figure out why the $d_{z^2}$ orbital has this unusual shape by deriving it in a very simple way.

# A Simple Trend?
Let’s look at the trend of the orbital shapes as we go from $1s$ → $2p$ → $3d$. We will only consider the angular properties of orbitals while ignoring any radial aspects. The $s$ orbital is just a sphere - same from all angles with no angular nodes. The three $p$ orbitals each consist of two opposing lobes, pointing at $x$, $y$, and $z$ directions. They each have one angular node that separates the two lobes (the nodal planes being $x = 0$, $y = 0$, $z = 0$). From this observation, you would expect the $d$ orbitals to each have four symmetric lobes with two angular nodal planes between them.

![Family of orbitals](/assets/img/d-orbitals/all_orbitals.svg)

Indeed, some of the $d$ orbitals follow this line of thought. We have the $d_{xy}$, $d_{yz}$, and $d_{xz}$ orbitals, sharing the same nodal planes as the $p$ orbitals. You also have the $d_{x^2 - y^2}$ orbital by slightly rotating the $d_{xy}$ orbital by 45 degrees. By the same logic, you could also have the $d_{z^2 - x^2}$ orbital and the $d_{z^2 - y^2}$ orbital. If so, why do we have the $d_{z^2}$ orbital instead of the two other $d$ orbitals? Why are there five $d$ orbitals instead of six?

To answer these questions, we must know a bit about linear algebra and the concept of linear independence. First, functions can either be multiplied by a constant or be added to each other to form a new function. In other words, you can create a new function by *linearly combining* various functions. This is because functions are "linear objects". Coordinate vectors in 3D are also "linear objects". This is because they can be multiplied by a constant (which adjusts their magnitude or flips their direction) and be added to each other (like with the parallelogram method). 

We have a particular name for "linear objects" that can form linear combinations: vectors. You may think that the term "vector" is synonymous with "coordinate vector", but coordinate vectors are just one type of vectors. Functions are vectors, **and as orbitals are 3D functions, they are also vectors as well.** 

Moving on to linear independence, suppose we have a set of vectors. When any vector in that set of vectors cannot be produced by a linear combination of the rest of the vectors, then that set is linearly independent. The concept of being linearly independent is best shown with 3D coordinate vectors. 

![unit vectors](/assets/img/d-orbitals/unit_vectors.svg)

The set of three unit vectors $\hat{x}$, $\hat{y}$, and $\hat{z}$, each in the $x$, $y$, or $z$ direction respectively, is linearly independent. This is because you cannot obtain the unit vector $\hat{x}$ with any linear combination of unit vectors $\hat{y}$ and $\hat{z}$, as $\hat{y}$ and $\hat{z}$ are perpendicular to $\hat{x}$. Any linear combination of $\hat{y}$ and $\hat{z}$ would be perpendicular to $\hat{x}$, so the linear combination cannot form the $\hat{x}$ unit vector. The same goes for $\hat{y}$ and for $\hat{z}$, making the set $\left\\{\hat{x},\, \hat{y},\, \hat{z}\right\\}$ linearly independent[^1].

This is the same for atomic orbitals. Take a set of $p$ orbitals for example. Roughly speaking, the $p_x$ orbital corresponds to the unit vector $\hat{x}$, the $p_y$ orbital to $\hat{y}$, and the $p_z$ orbital to $\hat{z}$. Therefore, roughly speaking, a set of $p$ orbitals should be linearly independent. One way to show this is to check that the orbitals are perpendicular (more precisely, orthogonal) to each other.

The formal definition of orthogonality between two orbitals $f(x, y, z)$ and $g(x, y, z)$ is something like the following[^2]:

$$ \int_{\text{all space}} f(x, \, y, \, z)\times g(x, \, y,\, z) \,dV = 0 $$

For highly symmetric functions like atomic orbitals, it is possible to determine orthogonality based on the symmetry of $f(x, y, z)$ and $g(x, y, z)$, instead of fully carrying out the integration above. **If the product of $f(x, y, z)$ and $g(x, y, z)$ result in equal amounts of positive parts (red) and negative parts (blue), then they are orthogonal,** because the integration over all space cancels out.

![product of p_x and p_y](/assets/img/d-orbitals/px_py_product.svg)

For $p_x$ and $p_y$ orbitals, the product has two positive parts and two negative parts, all equally sized. Therefore, the two orbitals are orthogonal. Likewise, $p_y$ and $p_z$ are orthogonal, and $p_x$ and $p_z$ are orthogonal as well. Therefore, just like the set of three unit vectors, the set of three $p$ orbitals is linearly independent.

# *d* orbitals

With the mathematical details out of the way, let us discuss $d$ orbitals. Like $p$ orbitals, a set of $d$ orbitals should be linearly independent. Previously, we supposed that a set of $d$ orbitals could contain six $d$ orbitals rather than five: $d_{xy}$, $d_{yz}$, $d_{xz}$, $d_{x^2 - y^2}$, $d_{z^2 - x^2}$, $d_{z^2 - y^2}$. The question is, are these $d$ orbitals linearly independent?

To begin with, let us start with a set of three $d$ orbitals: $\left\\{d_{xy},\, d_{yz},\, d_{xz}\right\\}$. The picture below shows that the $d_{xz}$ orbital and $d_{yz}$ orbital are orthogonal. 

![product of d_xz and d_yz](/assets/img/d-orbitals/dxz_dyz_product.svg)

Likewise, the three $d$ orbitals are mutually orthogonal, and like the set of three p orbitals, this set is also linearly independent. Let’s add the $d_{x^2 - y^2}$ to the set and consider $\left\\{d_{xy},\, d_{yz},\, d_{xz},\, d_{x^2 - y^2}\right\\}$. $d_{x^2 - y^2}$ is orthogonal with $d_{xy}$, as shown with the picture below.

![product of d_xy and d_{x2-y2}](/assets/img/d-orbitals/dxy_dx2_y2_product.svg)

![product of d_xz and d_{x2-y2}](/assets/img/d-orbitals/dxz_dx2_y2_product.svg)

$d_{x^2 - y^2}$ is also orthogonal with $d_{xz}$ (as shown above), as well as $d_{yz}$ (not shown). As the orbitals of the set $\left\\{d_{xy},\, d_{yz},\, d_{xz},\, d_{x^2 - y^2}\right\\}$ are all mutually orthogonal, the set of four $d$ orbitals is also linearly independent.

What happens if we add the $d_{z^2 - x^2}$ orbital and $d_{z^2 - y^2}$ orbital to the set $\left\\{d_{xy},\, d_{yz},\, d_{xz},\, d_{x^2 - y^2}\right\\}$, resulting in a set of six $d$ orbitals $\\{d_{xy},\, d_{yz},\, d_{xz},\,\allowbreak d_{x^2 - y^2},\, d_{z^2 - x^2},\, d_{z^2 - y^2}\\}$? Like $d_{x^2 - y^2}$, the two new $d$ orbitals should be orthogonal to $d_{xy}$, $d_{yz}$, $d_{xz}$, and $d_{x^2 - y^2}$. Below is the product of $d_{z^2 - x^2}$ and $d_{x^2 - y^2}$ and the product of $d_{z^2 - y^2}$ and $d_{x^2 - y^2}$.

![product of new d orbitals](/assets/img/d-orbitals/nonzero_product.svg)

Unfortunately, **the $d_{z^2 - x^2}$ and $d_{z^2 - y^2}$ orbitals are not orthogonal with $d_{x^2 - y^2}$.** The product of $d_{z^2 - x^2}$ and $d_{x^2 - y^2}$ has more negative lobes than positive lobes. The product of $d_{z^2 - y^2}$ and $d_{x^2 - y^2}$ has more positive lobes than negative lobes. In fact, the set of six is not linearly independent, as $d_{z^2 - y^2} - d_{z^2 - x^2} = d_{x^2 - y^2}$.

![sum of products of new d orbitals](/assets/img/d-orbitals/nonzero_product_sum.svg)

Looking closely, the two products are basically the same except for their sign. This could mean that the linear combination of $d_{z^2 - x^2}$ and $d_{z^2 - y^2}$ by equal amounts are orthogonal to $d_{x^2 - y^2}$, because the positive parts and the negative parts may cancel out. To test this, below is the product between the sum of $d_{z^2 - x^2}$ and $d_{z^2 - y^2}$ (thus $d_{2z^2 - x^2 - y^2}$) and $d_{x^2 - y^2}$.

![product of d_z2 and d_{x2-y2}](/assets/img/d-orbitals/dz2_dx2_y2_product.svg)

Indeed, $d_{2z^2 - x^2 - y^2}$ and $d_{x^2 - y^2}$ are orthogonal, as their product has equal amounts of positive and negative parts. We call this new $d$ orbital $d_{z^2}$ instead of $d_{2z^2 - x^2 - y^2}$. This is because $2z^2 - x^2 - y^2 = 3z^2 - r^2$, and $r^2$ is the same in every direction, so only $z^2$ is kept in the name. **This leaves five $d$ orbitals ($d_{xy}$, $d_{yz}$, $d_{xz}$, $d_{x^2 - y^2}$, $d_{z^2}$), instead of six.**

![Conclusion](/assets/img/d-orbitals/all_orbitals_conclusion.svg)

To obtain $d_{z^2}$ exactly, we sum $d_{z^2 - x^2}$ and $d_{z^2 - y^2}$, then normalize the result like any other atomic orbital:

$$ d_{z^2} = \frac{1}{\sqrt{3}}\left( d_{z^2 - x^2} + d_{z^2 - y^2} \right) $$

The animation below shows how the shape of $d_{z^2}$ lies between the two.

![Animation from one orbital to the other, passing through d_z2](/assets/img/d-orbitals/dz2.gif){: width="200"}

# Application: Crystal Field Theory

Because $d_{z^2}$ is a combination of $d_{z^2 - x^2}$ and $d_{z^2 - y^2}$, we can understand octahedral and tetrahedral splitting without group theory.

Let's first look at octahedral splitting. There are two types of repulsions between ligands (denoted by green lines and circles) and the $d$ orbitals: small repulsions and large repulsions. The $d_{xy}$, $d_{yz}$, and $d_{xz}$ orbitals feel small repulsions, as their lobes point between the ligands.

![Octahedral splitting small repulsions](/assets/img/d-orbitals/o_small_rep.svg)

For large repulsions, the $d$ orbitals are strongly destabilized by the ligands. By inspection, the $d$ orbitals (excluding $d_{z^2}$) that feel large repulsions are $d_{x^2 - y^2}$, $d_{z^2 - x^2}$, and $d_{z^2 - y^2}$, as four lobes of each $d$ orbital are directed towards the ligands. These three orbitals are destabilized by the same amount, as they differ only in which axes they point along. A combination of orbitals with the same energy also has that energy, so $d_{z^2}$ is destabilized by the same amount.

![Octahedral splitting large repulsions](/assets/img/d-orbitals/o_large_rep.svg)

This results in the familiar $e_g$ and $t_{2g}$ octahedral splitting pattern.

![Octahedral splitting](/assets/img/d-orbitals/octahedral_splitting.svg)

For tetrahedral splitting, the large repulsion cases are the same $d$ orbitals as the small repulsion cases of octahedral splitting. As shown below, the four lobes of each $d$ orbital point roughly toward the four ligands. Therefore, the $d$ orbitals that feel large repulsions are $d_{xy}$, $d_{yz}$, $d_{xz}$. As the lobes are directed at an angle of about 35 degrees from the four ligands, tetrahedral splitting is smaller than octahedral splitting.

![Tetrahedral splitting large repulsions](/assets/img/d-orbitals/t_large_rep.svg)

The $d$ orbitals with small repulsions are the same $d$ orbitals as the ones with large repulsions for octahedral splitting. Therefore, they are $d_{x^2 - y^2}$, $d_{z^2 - x^2}$, $d_{z^2 - y^2}$, and as a result, $d_{z^2}$.

![Tetrahedral splitting small repulsions](/assets/img/d-orbitals/t_small_rep.svg)

This results in the inverted $t_2$ and $e$ tetrahedral splitting pattern.

![Tetrahedral splitting](/assets/img/d-orbitals/tetrahedral_splitting.svg)

By knowing that $d_{z^2}$ is a combination of $d_{z^2 - x^2}$ and $d_{z^2 - y^2}$, the octahedral and tetrahedral splitting patterns can be easily derived without group theory.

# Footnotes

[^1]: Although orthogonality is not a requirement for linear independence, a set of mutually orthogonal vectors is always linearly independent.
[^2]: In reality, orbitals can be complex-valued functions. In this case, the orthogonality condition is something like $\int_{\text{all space}} f^{*}\, g \,dV = 0$.