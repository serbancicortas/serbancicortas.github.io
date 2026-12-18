---
permalink: /
title: 
excerpt:
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<head>

<!--<script type="text/javascript" src="https://embeds.iubenda.com/widgets/7f003f48-8055-48b9-acae-547d48faee3c.js"></script> -->
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-T0GR05JR3E"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-T0GR05JR3E');
</script>
</head>

I am a Courant Instructor at the [Courant Institute of Mathematical Sciences, New York University](https://cims.nyu.edu/dynamic/), hosted by [Vlad Vicol](https://cims.nyu.edu/~vicol/). Previously, I completed my PhD at [Princeton University](https://www.math.princeton.edu/) under the supervision of [Igor Rodnianski](https://www.math.princeton.edu/people/igor-rodnianski).

My research interests are partial differential equations, general relativity, and nonlinear wave equations. My research focuses on problems motivated by the weak cosmic censorship conjecture and the existence of naked singularities. Recently, I am working on problems regarding the formation of singularities in compressible fluids as well. I am also interested in the dynamics of cosmological spacetimes, addressing questions such as scattering and singularity formation.

## Publications

8. On critical collapse in the (2+1)-dimensional Einstein-scalar field system, with [Igor Rodnianski](https://www.math.princeton.edu/people/igor-rodnianski), [arXiv:2612.15843](https://arxiv.org/abs/2612.15843). Lean verification available [here](https://github.com/serbancicortas/critical-collapse-2_1-lean).
7. Instability of self-similar implosions for the compressible Euler equations, with [Igor Rodnianski](https://www.math.princeton.edu/people/igor-rodnianski) and [Ely Sandine](https://math.berkeley.edu/~esandine/), [arXiv:2611.07762](https://arxiv.org/abs/2611.07762).
6. Weak cosmic censorship for the circularly symmetric Einstein-scalar field system in 2+1 dimensions, [arXiv:2605.19143](https://arxiv.org/abs/2605.19143). Interactive version [available here](https://serbancicortas.github.io/files/cosmic-censorship-2plus1.html).
5. Discretely self-similar exterior-naked singularities for the Einstein-scalar field system, with [Christoph Kehle](https://math.mit.edu/~kehle/index.html), [Arch Rational Mech Anal 250, 37 (2026)](https://doi.org/10.1007/s00205-026-02194-4), [arXiv:2412.09540](https://arxiv.org/abs/2412.09540).
4. Systems of wave equations on asymptotically de Sitter vacuum spacetimes in all even spatial dimensions, [Journal of Functional Analysis 290, no. 11 (2026)](https://doi.org/10.1016/j.jfa.2026.111414), [arXiv:2411.16655](https://arxiv.org/abs/2411.16655).
3. Nonlinear scattering theory for asymptotically de Sitter vacuum solutions in all even spatial dimensions, [J. Differential Geom. 135, no. 1 (2027)](https://doi.org/10.4310/jdg/1796758345), [arXiv:2410.01558](https://arxiv.org/abs/2410.01558).
2. Scattering for the wave equation on de Sitter space in all even spatial dimensions, submitted, [arXiv:2309.07342](https://arxiv.org/abs/2309.07342).
1. Extensions of Lorentzian Hawking--Page solutions with null singularities, spacelike singularities, and Cauchy horizons of Taub--NUT type, [Ann. Henri Poincaré 26, 3907–3961 (2025)](https://doi.org/10.1007/s00023-024-01507-1), [arXiv:2209.06134](https://arxiv.org/abs/2209.06134).
{: reversed="reversed"}

Lean verified proof (10/27/2026) of the following AI written [extension principle](https://serbancicortas.github.io/files/general_extension_principle.pdf), in collaboration with Christoph Kehle, Yakov Shlapentokh-Rothman, and Maxime Van de Moortel: spherically symmetric solutions of the Einstein–Maxwell-charged-scalar-field equations with absolutely continuous initial data and bounded blue-shift along the terminal ingoing cone do not form singularities. Older AI written version, Lean verified (10/07/2026) for the uncharged case, under the uniform bounded blueshift assumption available [here](https://serbancicortas.github.io/files/extension_principle.pdf).
 
## Talks

* Joint Online Mathematical Relativity Colloquium (JoMaReC), upcoming talk, May 2027

* Analysis Seminar, Princeton University, November 2026

* Analysis Seminar, Stony Brook University, November 2026

* Analysis Seminar, NYU, October 2026

* Princeton Gravity Initiative seminar, Princeton University, September 2026

* ”Singularities and Cosmic Censorship, from vacuum to matter” Workshop, Fields Institute, May 2026. Available online [at this link](https://youtu.be/gygsd3Woj00?si=QCUpMlIHIVsYR0ov).

* Hyperbolic and Dispersive PDE seminar, Rutgers University, March 2026

* Analysis Seminar, Yale University, February 2026

* Geometric Analysis and PDE seminar, University of Cambridge, February 2026

* Junior Analysis Seminar, Imperial College London, February 2026

* PDE Seminar, Pennsylvania State University, January 2026

* ICERM Extremal Black Holes and the Third Law of Black Hole Thermodynamics, January 2026

* Analysis & PDE Seminar, Stanford University, November 2025

* Analysis and PDE Seminar, UC Berkeley, November 2025

* Analysis Seminar, Columbia University, October 2025

* PDE/Analysis Seminar, MIT, September 2025

* Analysis Seminar, Cornell University, September 2025

* Simons Center Workshop on Hyperbolic and Dispersive Equations on Curved Geometries, flash talk, April 2025

* Elaine Hubbard PDE Seminar, Georgia Institute of Technology, November 2024

* Analysis Seminar, University of Toronto, November 2024

* Princeton Gravity Initiative Workshop, flash talk, March 2024

* Princeton Graduate Student Seminar, February 2024

* Mathematical GR and Hyperbolic PDE Seminar, online talk, March 2023

* Princeton Graduate Student Seminar, February 2023

<script>
(() => {
  const talks = document.querySelector('#talks + ul');
  const visibleCount = 9;
  if (!talks || talks.children.length <= visibleCount) return;

  const older = document.createElement('ul');
  older.id = 'older-talks';
  older.hidden = true;
  older.append(...Array.from(talks.children).slice(visibleCount));

  const toggle = document.createElement('button');
  toggle.type = 'button';
  toggle.className = 'btn';
  toggle.textContent = 'See older talks';
  toggle.setAttribute('aria-controls', older.id);
  toggle.setAttribute('aria-expanded', 'false');
  toggle.addEventListener('click', () => {
    older.hidden = !older.hidden;
    toggle.setAttribute('aria-expanded', String(!older.hidden));
    toggle.textContent = older.hidden ? 'See older talks' : 'Hide older talks';
  });
  talks.after(toggle, older);
})();
</script>

## Education

### PhD in Mathematics, Princeton University, September 2021 - May 2026

PhD Thesis: [Nonlinear Scattering Theory for Asymptotically de Sitter Vacuum Solutions in All Even Spatial Dimensions](https://serbancicortas.github.io/files/print_PhD_Thesis_formated.pdf)

Advisor: [Igor Rodnianski](https://www.math.princeton.edu/people/igor-rodnianski)

### MASt in Mathematics, University of Cambridge, Trinity College, October 2020 - July 2021

Part III Essay: [The Existence of Naked Singularities and Their Instability](https://serbancicortas.github.io/files/WCC.pdf) 
(supervised by [Mihalis Dafermos](https://web.math.princeton.edu/~dafermos/))

### BA in Mathematics, Princeton University, September 2016 - June 2020

Senior Thesis: [Global Stability for Weak Null Wave Equations with Multi-localized Initial Data](http://arks.princeton.edu/ark:/88435/dsp01xk81jp40j)
(advised by Sergiu Klainerman)

Here is my complete [resume](https://serbancicortas.github.io/files/Resume_Updated.pdf).

## Teaching

During Fall 2026, I am teaching Analysis ([MATH-UA 325](https://math.nyu.edu/dynamic/courses/undergrad/math-ua-325/)).

During Summer 2024, I was an instructor for the [SLMath Summer School "Mathematics of General Relativity and Fluids"](https://general-relativity-fluids-school.iacm.forth.gr/).

At Princeton, I was a preceptor for [MAT 175 Mathematics for Economics/Life Sciences](https://registrar.princeton.edu/course-offerings/course-details?term=1242&courseid=012060), [MAT 201 Multivariable Calculus](https://registrar.princeton.edu/course-offerings/course-details?term=1252&courseid=004149) and TA for [MAT 330 Complex Analysis with Applications](https://registrar.princeton.edu/course-offerings/course-details?term=1264&courseid=004180), [MAT 335 Analysis II: Complex Analysis](https://registrar.princeton.edu/course-offerings/course-details?term=1242&courseid=004194), [MAT 425 Analysis III: Integration Theory and Hilbert Spaces](https://registrar.princeton.edu/course-offerings/course-details?term=1234&courseid=008172).

## Contact

You can email me at: serbancicortas [at] nyu.edu

<address>
  Courant Institute of Mathematical Sciences <br /> 251 Mercer Street<br /> New York, NY 10012
</address>
