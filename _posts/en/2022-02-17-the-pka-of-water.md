---
layout: post
title:  "The pKa of Water ... and more"
categories: general-chemistry
lang: en
---

# Disclaimer

This article argues that the $\text{p}K_{\text{a}}$ of water is $14.0$, not $15.7$ as stated by most organic chemistry textbooks. Unless you can convince your organic chemistry teacher/professor, stick to $15.7$. 

This article is based on three sources.

On the $\text{p}K_{\text{a}}$ of water:

- [What is the pKa of water?](https://chem.libretexts.org/Bookshelves/Organic_Chemistry/Supplemental_Modules_(Organic_Chemistry)/Fundamentals/What_is_the_pKa_of_water) on LibreTexts[^5] 
- [pKa Values in the Undergraduate Curriculum: What Is the Real pKa of Water?](https://doi.org/10.1021/acs.jchemed.6b00623) by Silverstein and Heller, published in the *Journal of Chemical Education*

And on $\text{p}K_{\text{a}}$ in general:

- [pKa Values in the Undergraduate Curriculum: Introducing pKa Values Measured in DMSO to Illustrate Solvent Effects](https://doi.org/10.1007/s40828-020-00112-z) by Heller and Silverstein

# 14.0 or 15.7

The $\text{p}K_{\text{a}}$ of water, according to any general chemistry textbook, is $14.0$ [^1]. However, in most organic chemistry textbooks and resources, the $\text{p}K_{\text{a}}$ of water is $15.7$. 

Here is one example in the textbook *Organic Chemistry* by David Klein.

![Table 3.1 of Klein's Organic Chemistry, which lists a pKa of 15.7 for water](/assets/img/the-pka-of-water/pKa_values.png)

Here is another from the widely used $\text{p}K_{\text{a}}$ table by Ripin and Evans.

![Part of the Ripin and Evans pKa table: 15.7 for water in water and 32 in DMSO](/assets/img/the-pka-of-water/evans.png)

The rationale for this value is as follows[^2]. Below is the equation for the acid dissociation constant $K_\text{a}$, in terms of activities of each chemical species[^3].

$$K_\text{a} = \frac{a_{\text{H}^{+}} a_{\text{OH}^{-}}}{a_{\text{H}_2\text{O}}} $$

For dilute solutions, activity is well approximated by molarity[^4]. Thus, $a_{\text{H}^{+}} = \left [ \text{H}^{+} \right ]$ and $a_{\text{OH}^{-}} = \left [ \text{OH}^{-} \right ]$. In addition, we know for pure water that $\left [ \text{H}^{+} \right ] = 1.0 \times 10^{-7} \, \text{M}$ and $\left [ \text{OH}^{-} \right ] = 1.0 \times 10^{-7} \, \text{M}$. 

The only value left to determine is $a_{\text{H}_2\text{O}}$. Instead of treating water as a solvent and taking this value as unity (as $1$), we treat water as a solute and use the molarity of pure water for the activity of water.

Let us now calculate the molarity of pure water. The molar mass of water is $18.015 \, \text{g/mol}$, and its density at $25 ^{\circ} \text{C}$ is $997 \, \text{g/L}$. Therefore, the molar concentration of water $ \left [ \text{H}_{2}\text{O} \right ]$ is $55.3 \, \text{M}$. We plug this value in to obtain $\text{p} K _{\text{a}} = 15.7 $.

The calculation above is **wrong** for three reasons.

1. The activity of water should be taken as unity and only unity: pure substances in their standard state have their activities set to $1$.
2. The term 'concentration' for the molar concentration of water implies that water can be viewed as both a solvent and a solute, which is not possible.
3. Even if this were possible, $ \left [ \text{H}_{2}\text{O} \right ] = 55.3 \, \text{M}$ is too large to be considered as dilute. Thus, one cannot approximate the activity of water with its molar concentration.

This may seem like a silly mistake; one may ask why such an error is so widespread. This is well laid out in the aforementioned ["What is the pKa of water?"](https://chem.libretexts.org/Bookshelves/Organic_Chemistry/Supplemental_Modules_(Organic_Chemistry)/Fundamentals/What_is_the_pKa_of_water) article. In essence, the idea of including the concentration of water goes back to Brønsted in 1928, although he used only the conventional values in his 1937 textbook. After a while, some other physical organic chemists arrived at $15.7$ while trying to indirectly obtain the $\text{p}K_{\text{a}}$ of water. Then it made its way to countless publications, textbooks, and $\text{p}K_{\text{a}}$ tables without being scrutinized, and now thousands and millions of chemistry students are left to suffer from the resulting confusion.

The **correct** way of obtaining the $\text{p}K_{\text{a}}$ of water continues from $\left [ \text{H}^{+} \right ] = 1.0 \times 10^{-7} \, \text{M}$ and $\left [ \text{OH}^{-} \right ] = 1.0 \times 10^{-7} \, \text{M}$.

$$K_\text{a} = \frac{1.0 \times 10^{-14}}{a_{\text{H}_{2}\text{O}}} = 1.0 \times 10^{-14}$$

The activity of water is taken as unity (as $1$), and even though this '$1$' is mathematically insignificant, it is very important in chemistry. It signifies that water is in its *standard state* as a pure liquid. Thus, the resulting $\text{p}K_{\text{a}} = 14.0$ ***automatically implies* that water is the solvent and not a solute**. This emphasis on the solvent will prove to be very important for the rest of the article.

# Water as Both Solvent and Acid

Although we have established that the $\text{p}K_{\text{a}}$ of water is indeed $14.0$, we must take care when using this result. Below is an easy example.

![Acetylene (pKa 25) and the amide ion in equilibrium with the acetylide ion and ammonia (pKa 38), in water](/assets/img/the-pka-of-water/acid_base_example.svg)

Because acetylene has a smaller $\text{p}K_{\text{a}}$ than ammonia, it is the stronger acid. 

More specifically, acetylene is a stronger acid than ammonia *in water*, as the $\text{p}K_{\text{a}}$ values assume the solvent to be water.[^6] 

Here's another example.

![Acetylacetone (pKa 9.0) and hydroxide in equilibrium with its enolate and water (pKa 14.0), in water](/assets/img/the-pka-of-water/water.svg)

In this case, acetylacetone (the 1,3-diketone on the far left) is a stronger acid than water as **both solvent and acid**. If we wanted to compare the acid strength of acetylacetone and water both as an **acid/solute**, we must use a solvent other than water. 

![Structure of dimethyl sulfoxide (DMSO)](/assets/img/the-pka-of-water/dimethyl_sulfoxide.svg)

When dissolved in dimethyl sulfoxide (DMSO), acetylacetone and water each have a new $\text{p}K_{\text{a}}$. In practice, this is still referred to as $\text{p}K_{\text{a}}$. However, to reduce confusion, we will denote this new $\text{p}K_{\text{a}}$ as $\text{p}K_{\text{a}}^{\ast}$. 

![The same equilibrium in DMSO, with a pKa* of 13.3 for acetylacetone and 32 for water](/assets/img/the-pka-of-water/DMSO.svg)

From the $ \text{p} K_{\text{a}}^{\ast} $ of acetylacetone and water, we can conclude that acetylacetone is a stronger acid than water *as acid/solute* (in DMSO).

# One Caveat

One caveat of the method above, using different solvents, is that the order of acid strength may change from solvent to solvent.

![Acetic acid and ammonia in equilibrium with acetate and ammonium. Products are favored in water (Keq = 10^4.4) and reactants in DMSO (Keq = 10^-2.1)](/assets/img/the-pka-of-water/different_solvents.svg)

For example, in water, acetic acid is a stronger acid than the ammonium ion (top equilibrium). However, in DMSO, the order is reversed and the ammonium ion is a stronger acid than acetic acid (bottom equilibrium).

# pKa ≠ Acid Strength?

When learning organic chemistry, there is this notion that the strength of an acid is *inherent*. The $\text{p}K_{\text{a}}$ is thought of as a measure of this inherent property. The fact is, as we have seen above, the strength of an acid is not inherent and rather *depends* on a variety of factors, most notably the solvent. It is a mistake to use the $\text{p}K_{\text{a}}$ (based on water) for a solvent vastly different from water, such as DMSO.

That being said, the $\text{p}K_{\text{a}}$ is *not too terrible* for judging the strength of an acid in any solvent, water or not. Below is a graph of $\text{p}K_{\text{a}}$ and $\text{p}K_{\text{a}}^{\ast}$. Within a family of acids, as $\text{p}K_{\text{a}}$ increases, $\text{p}K_{\text{a}}^{\ast}$ increases roughly linearly. In essence, the stronger acid within a family tends to stay stronger, irrespective of the solvent.

![pKa* in DMSO against pKa in water for carboxylic acids, alcohols, CH acids, and ammonium ions, with one line for each family](/assets/img/the-pka-of-water/DMSO_water.png)

Simply put:

For acid-base equilibria in polar protic solvents (like methanol and ethanol), the $\text{p}K_{\text{a}}$ is a very good predictor of acid strength, as they dissolve various chemical species in a similar way to water.

For acid-base equilibria in polar aprotic solvents (like acetone or THF), the $\text{p}K_{\text{a}}$ is an acceptable predictor of acid strength. $\text{p}K_{\text{a}}^{\ast}$ (with DMSO as solvent), on the other hand, is a much better predictor of acid strength. When possible, use $\text{p}K_{\text{a}}^{\ast}$, not $\text{p}K_{\text{a}}$ for polar aprotic solvents.

# Conclusion

1. The $\text{p}K_{\text{a}}$ of water (with water as its solvent) is without doubt $14.0$, not $15.7$.
2. The acid strength of 'water *as both solvent and acid*' differs from the acid strength of 'water *only as acid*'.
3. Acid strength is not an inherent property: the solvent in which acid-base equilibria occur appreciably affects the strength of an acid.

# Addendum

There is an entire book devoted to acid-base equilibria in various solvents. Check this out for more in-depth information.

- Acids and Bases: Solvent Effects on Acid-Base Strength by Brian G. Cox

# Footnotes

[^1]: $25 ^{\circ} \text{C}$, $ 1 \, \text{atm}$ or $1 \, \text{bar}$, depending on the source.

[^2]: Actually, this is just one of many ways of obtaining $\text{p}K_{\text{a}} = 15.7$. For a more complete explanation, including the most complete derivation of $\text{p}K_{\text{a}} = 14.0$ using the Gibbs free energy, see ["What is the pKa of water?"](https://chem.libretexts.org/Bookshelves/Organic_Chemistry/Supplemental_Modules_(Organic_Chemistry)/Fundamentals/What_is_the_pKa_of_water).

[^3]: Activity is the "effective concentration" of chemical species. To learn more, check out [this article](https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Supplemental_Modules_(Physical_and_Theoretical_Chemistry)/Physical_Properties_of_Matter/Solutions_and_Mixtures/Nonideal_Solutions/Activity).

[^4]: The proper way to relate activity and molar concentration is by using the equation $a = \gamma \frac{c}{c^{\circ}}$, where $\gamma$ is the activity coefficient (dependent on solvent, solute, concentration, etc.) which approaches unity (the value $1$) as the concentration approaches $0 \, \text{M}$ (infinite dilution). $c$ is the molarity and $c^{\circ}$ is the standard concentration, usually set as $1 \, \text{M}$. Note how the activity $a$ is a dimensionless quantity - this is the conclusive reason why all equilibrium constants are dimensionless.

[^5]: The LibreTexts article is by Prof. Tom Neils (Grand Rapids Community College, emeritus) and Prof. Stephanie Schaertel (Grand Valley State University). Neils has also co-authored these papers on the topic:

    - Neils, T. L.; Schaertel, S.; Silverstein, T. P. "The pKa of Water and the Fundamental Laws Describing Solution Equilibria: An Appeal for a Consistent Thermodynamic Pedagogy." *Helv. Chim. Acta* **2024**, *107* (11), e202400103. [doi:10.1002/hlca.202400103](https://doi.org/10.1002/hlca.202400103)
    - Neils, T. L.; Silverstein, T. P.; Schaertel, S. "H<sub>2</sub>O(aq) Does Not Exist: Critique of a Proof-of-Concept Derivation." *J. Chem. Educ.* **2023**, *100* (4), 1676–1679. [doi:10.1021/acs.jchemed.3c00099](https://doi.org/10.1021/acs.jchemed.3c00099)
    - Silverstein, T. P.; Neils, T. "A Meta-Analysis of Published Brønsted Plots Supports Brønsted's 'Conventional' pKa Values: 14.00 for Water and 0.00 for H<sup>+</sup>(aq)." *Eur. J. Org. Chem.* **2025**, *28* (9), e202401135. [doi:10.1002/ejoc.202401135](https://doi.org/10.1002/ejoc.202401135)

[^6]: These two values are estimates. They cannot be measured directly in water, because bases as strong as $\text{NH}_2^{-}$ and the acetylide ion react with water itself.
