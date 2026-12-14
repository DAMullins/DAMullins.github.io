
---
pubDatetime: 2026-11-23T14:30:00Z
title: SC26 Blog
slug: SC26-Blog
featured: true
draft: false
tags:
  - SC26
  - CoNGA26
  - HPC
description: A blog documenting my experience at SC26 and CoNGA26.
---

# My Experience at SC26

This year, I had the opportunity to attend SC26 held in Chicago, Illinois. In addition to attending the main conference, I participated in CoNGA26, the Conference on Next Generation Arithmetic, which took place immediately preceding SC26.

Coming from a background in physics, my interests in high performance computing are somewhat different from those of attendees coming from computer science backgrounds. My experience with computational science has involved developing numerical methods to solve problems in my research, processing large scientific datasets, and developing software and firmware for scientific instrumentation.

Throughout both conferences, I was particularly interested in learning how advancements in numerical methods and hardware architectures could help me in my approach to the computational problems I see in physics.

<img 
  src="/assets/sc26/SC26Logo.jpg" 
  alt="SC26 conference logo" 
  class="rounded-lg border border-skin-line shadow-md mx-auto" 
  style="width: 100%;"
/>

## CoNGA26: Conference on Next Generation Arithmetic

Before the start of SC26, I attended the [Conference on Next Generation Arithmetic (CoNGA26)](https://posithub.org/conga/2026/). This preconference workshop brought together researchers interested in exploring alternatives to conventional IEEE floating point representation to develop more efficient approaches to numerical computation.


<img 
  src="/assets/sc26/CoNGAGroup.jpg" 
  alt="Group photo of the CoNGA26 participants" 
  class="rounded-lg border border-skin-line shadow-md mx-auto" 
  style="width: 100%;"
/>

As the computational demands of scientific simulations and artificial intelligence continue to grow, simply increasing the amount of available computational hardware is becoming an increasingly expensive solution. An important question being explored at this workshop is whether we can improve computational performance by reconsidering our choice in numerical representation. In particular, how much precision do we actually need, and are we representing numbers in the most efficient way possible?


### Rethinking Floating-Point Arithmetic

The main topic of CoNGA26 was a floating point representation known as posits. [Posits](https://posithub.org/) are an alternative to the IEEE 754 floating point representations that have been the standard for several decades.

For most scientific applications, we generally use either single (32 bit) or double (64 bit) precision floating point numbers. However, the computational demands of machine learning have pushed researchers to look into lower precision numerical representations. While this research is being driven by AI development, can the same ideas be applied to scientific computations?

Benefits of using fewer bits: 
- Reduced memory consumption
- Reduced memory bandwidth requirements
- Reduced energy consumption

The main issue is that reducing the precision can also introduce numerical errors. The idea should then be to find a numerical representation that uses fewer bits while keeping the numerical precision in ranges that we care about.

Posits represent values differently compared to the usual floating point representations. Rather than using fixed width exponent and fraction bits, posits have a variable length field known as the regime. This allows the available bits to be distributed differently depending on the magnitude of the number being represented. This gives posits a tapered precision, where numbers with magnitudes near one are represented with greater relative precision, while precision decreases for extremely large or extremely small values.

For certain problems, this creates the possibility of achieving comparable numerical accuracy using fewer bits.

Another issue is that modern processors have been optimized to perform operations using conventional floating point representations. The performance benefits of alternative formats will require developments in hardware architectures, compilers, and supporting software libraries.

This is an area where FPGAs are particularly interesting. Unlike conventional CPUs and GPUs, FPGAs provide developers with the flexibility to implement custom arithmetic units. This makes them a useful platform for evaluating numerical representations, such as posits, without requiring the development of entirely new processors.

### Quantum Computing

<img 
  src="/assets/sc26/CoNGADay1.jpg" 
  alt="Photo from Day 1 of the CoNGA26 workshop" 
  class="rounded-lg border border-skin-line shadow-md mx-auto" 
  style="width: 100%;"
/>

During the first day of the workshop, we were given an overview of quantum computing and the development of algorithms designed to run on quantum hardware. Unlike classical computers, which operate on bits with discrete values of zero or one, quantum computers operate on qubits. Through the use of superposition, entanglement, and quantum interference, quantum algorithms approach certain problems in a way that is different than a classical computer can. 

For certain classes of problems, quantum algorithms offer the potential for significant computational speedups. However, current quantum computing hardware is limited by factors such as the number of usable qubits, hardware noise, and the difficulty of maintaining quantum coherence.

As part of the workshop, we were introduced to the use of Google Colab as an environment for executing quantum algorithms on simulated quantum hardware. This provided an accessible way to experiment with quantum circuits and investigate their behavior without requiring direct access to a physical quantum computer.

Coming from a background in physics, I was already familiar with many of the quantum mechanical principles underlying these systems. However, understanding the physical principles behind quantum computing is quite different from understanding how to implement an algorithm for a quantum computer. Seeing the examples firsthand was a valuable experience.

### My Takeaways
I found the discussion surrounding numerical precision particularly interesting. In experimental physics, when developing software to analyze our measurements, it is common to default to doubles without knowing whether that level of precision is required. Using higher precision than necessary safeguards against numerical errors, but it also introduces unnecessary computational load. I am interested in exploring how posits could be incorporated into scientific data analysis. In particular, real-time FPGA-based signal processing. 

This workshop was an exceptional introduction into the world of posits and emerging hardware. The list of conference talks can be found [here](https://posithub.org/conga/2026/CoNGA2026.html).

## SC26: Technical Highlight

While CoNGA26 focused largely on the arithmetic used to perform computations, this presentation demonstrated how reconsidering the mathematical formulation of a physical problem could expose new opportunities for parallelization.

### Printing in a JIFFY: A Parallel-in-Time Heat Transfer Solver for Additive Manufacturing

**Authors:** Shan Jiang, Hikmet Alperen Aydin, and George Biros (University of Texas at Austin)  
**Session:** Extreme-Scale Multiphysics and PDE Solvers

[Presentation Abstract](https://sc26.conference-program.com/presentation/?id=pap528&sess=sess199)

Having previous experience developing finite element solvers, this presentation immediately caught my attention. I was particularly interested in how the researchers used their understanding of the physical system they wanted to model to develop a more efficient computational method.

From the abstract, one of the major challenges in additive manufacturing is the certification of mission critical components. The physical properties of a 3D-printed component are highly dependent on the manufacturing process, and certification can take over a year. Computational simulations have the potential to significantly accelerate this process, but the large range of spatial and temporal scales involved makes these simulations computationally expensive.

#### Technical Discussion

The researchers presented a parallel heat transfer solver designed to predict the temperature generated by a moving heat source during additive manufacturing.

One of the challenges associated with traditional time stepping methods is that the solution at a given time step generally depends on the solution at previous time steps. This makes them inherently sequential. This creates a limitation on how effectively additional computational resources can be utilized.

JIFFY approaches this problem by using an approximate Green's function to characterize the thermal response of the system. The Green's function describes how heat deposited at a particular location propagates through space over time. Given the path of the heat source, the algorithm constructs a directed acyclic graph (DAG) representing the spatial and temporal dependencies of the problem. The path is then decomposed into segments that can be processed in parallel. The remaining dependencies are then resolved through a small number of iterations localized in both space and time.

An example of the performance of the method can be seen below:

<img 
  src="/assets/sc26/JiffySlide1.png" 
  alt="JIFFY performance comparison for a 15-layer Longhorn additive manufacturing simulation using 1, 8, and 64 GPUs." 
  class="rounded-lg border border-skin-line shadow-md mx-auto" 
  style="width: 100%;"
/>


What makes these results particularly impressive is how closely the performance approaches ideal linear scaling. For the same build geometry and accuracy target, increasing the number of GPUs from 8 to 64 reduced the computation time from 26 minutes and 48 seconds to just 3 minutes and 46 seconds. This corresponds to approximately 89% parallel efficiency relative to the 8-GPU configuration. Given the temporal dependencies associated with heat transfer problems, achieving this level of strong scaling is particularly impressive.

#### My Takeaways

What I found most interesting about this presentation was that the performance improvements were achieved not simply by accelerating an existing numerical method, but by looking at the physical dependencies of the problem itself and using that to determine the most efficient way of scaling with parallel computing. This presentation left me wondering how similar techniques could be applied to other physical systems.

One of the aspects of HPC that I find most interesting is the intersection of physics, mathematics, and computer science. This presentation has shown that understanding the underlying physics can be just as valuable to improving computational performance as understanding the hardware on which the simulation is performed.

## SC26: Networking Events

In addition to the technical presentations and workshops, I participated in several networking and professional development events hosted at SC26. These included one-on-one career coaching, speed mentoring, and the career fair.

As I approach the completion of my PhD in physics, I have been exploring potential career opportunities outside of academia. Given my research, I was particularly interested in learning how my experience could translate into different roles within industry.

The one-on-one career coaching and speed mentoring events provided opportunities to discuss my professional background and potential career paths with experienced members of the HPC community. These discussions encouraged me to think more broadly about the types of positions that would benefit from my research experience and the transferable skills I have developed throughout my graduate studies.

The career fair also provided an opportunity to engage directly with representatives from several companies, most notably Lockheed Martin and Meta. Although these companies operate in very different industries, both address challenging computational problems that require expertise across software and hardware. Learning about the opportunities available at these companies was particularly valuable given my interests in scientific computing, software development, and FPGA-based systems.

<img 
  src="/assets/sc26/SC26CareerFair.png" 
  alt="Career Fair." 
  class="rounded-lg border border-skin-line shadow-md mx-auto" 
  style="width: 100%;"
/>

One of my biggest takeaways from these events was the versatility of the skills developed through scientific research. While my academic background is in physics, many of the computational and engineering challenges I encounter in my research are relevant to a much broader range of industries.

These networking events were a valuable complement to the technical program at SC26, providing me with a better understanding of the career opportunities available within the HPC community and how I might apply my research experience outside of academia.

## Acknowledgements

Attending CoNGA26 and SC26 was a valuable experience, both technically and professionally. The conferences provided an opportunity to explore new developments in high-performance computing, consider how these developments might be applied to my own research, and learn about potential career opportunities outside of academia.

I would like to thank Elizabeth Leake of STEM-Trek and the sponsors whose support helped make my participation in these conferences possible. I greatly appreciate the opportunity to attend and engage with researchers and industry professionals from a variety of technical backgrounds.

I would also like to thank the organizers, presenters, and mentors who took the time to share their knowledge and experiences throughout both conferences. I look forward to applying some of what I learned to my current research and future work.