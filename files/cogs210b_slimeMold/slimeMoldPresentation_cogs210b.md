---
marp: true
theme: default
class: invert
transition: slide-up
paginate: true
header: "[home](#slime-molds-and-problem-solving) > [the slime mold](#the-slime-itself-physarum-polycephalum) > [to err is ~~human~~ slime mold](#to-err-is-human-slime-mold) > [computational models](#computational-models) > [results and outcomes](#results-and-outcomes) > [future directions](#future-directions)"
style: |
    .columns2 { /* style="grid-template-columns: 2fr 1fr" */
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1rem;
    }
    .columns3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1rem;
    }
    section {
        align-content: start;
        padding: 60px 40px;
        }
    h1 {
        font-size: 50px;
        color: #35a4ff; /* Replace with your desired color */
        }
    h2 {
        color: #ff8724; /* Replace with your desired color */
        font-size: 35px;
        margin-top: 0px;
        margin-bottom: 5px;
        }
    h3 {
        color: #ffa114; /* Replace with your desired color ff8724 */
        font-size: 30px;
        margin-bottom: 10px;
        margin-top: 0px;
        /* text-decoration: underline; */
        /* font-style: italic */
        }
    h4 {
        color: #ffb744; /* Replace with your desired color */
        font-size: 25px;
        margin-top: 0px;
        /* text-decoration: underline; */
        /* font-style: italic */
        }
    em {
        font-style: italic;
        /* color: #ff8724; Replace with your desired color */
        }
    /* inline code */
    :not(pre) > code {
        padding: 5px 5px;
        border-radius: 5px;
    }
    /* code blocks */
    pre {
        /* background-color: rgba(1, 1, 1, 0.9); */
    }
    pre code {
        color: #fafafa;
        background-color: transparent;
        white-space: pre-wrap !important;
    }
    strong {
        color: #ff7925; /* Replace with your desired color */
        }
    p, li, table {
        font-size: 20px;
        }
    .container {
        display: true;
    }
    .col {
        flex: 1;
    }
    section footer {
        font-size: 10px;
        bottom: 5px;
        left: 15px;
    }
    section header {
        font-size: 15px;
        top: 10px;
        left: 15px;
    }
    img[alt~="center"] {
        display: block;
        margin: 0 auto;
    }
---
<!-- markdownlint-disable blank_lines html emphasis blanks-around-tables-->

# Slime Molds and Problem Solving

<!-- _header: ""-->

<div class="columns2" style="grid-template-columns: 3fr 2fr" >
<div>

*December 1st, 2026*

*Oğul Can Yurdakul*

*Department of Cognitive Science, UC Irvine*

</div>
<div>

|Click the links!|Presentation|Handout|
|-|:-:|:-:|
|Dark mode|[link](https://ogulyurdakul.github.io/files/cogs210b_slimeMold/)|[link](https://ogulyurdakul.github.io/files/cogs210b_slimeMold/dark_handout.pdf)|
|Light mode|[link](https://ogulyurdakul.github.io/files/cogs210b_slimeMold/light.html)|[link](https://ogulyurdakul.github.io/files/cogs210b_slimeMold/light_handout.pdf)|


</div>
</div>

<hr>

- [the slime itself: *Physarum polycephalum*](#the-slime-itself-physarum-polycephalum)
- [slime molds as "problem solvers"](#slime-molds-as-problem-solvers)
- [to err is ~~human~~ slime mold](#to-err-is-human-slime-mold)
- [computational models](#computational-models)
- [results and outcomes](#results-and-outcomes)
- [future directions](#future-directions)
- [thank you!](#thank-you)



---

<!-- 
footer: "
    Adamatzky (ed.) (2016) “Advances in Physarum Machines,” https://doi.org/10.1007/978-3-319-26662-6

    Mayne (2016). “Biology of the Physarum polycephalum Plasmodium: Preliminaries for Unconventional Computing,” In: Adamatzky, A. (eds) Advances in Physarum Machines. https://doi.org/10.1007/978-3-319-26662-6_1

    Li et al. (2020) “Slime mould algorithm: A new method for stochastic optimization,” https://www.sciencedirect.com/science/article/pii/
"
-->

## the slime itself: *Physarum polycephalum*

<div class="columns2" style="grid-template-columns: 3fr 2fr" >
<div>

- eukaryote but not a fungus!
  - amoeboid protist
- "syncytium:" one cell, *millions* of nuclei!

![width:350 center](plasmodium.jpg)
- plasmodium: mobile form
  - few mm$^2$ to over half a m$^2$
  - can move up to 1cm/h
- has inspired many work, including an optimization algorithm

</div>
<div>

![width:400 center](slimeCycle.png)
(a) Fragments of sclerotium. (b) Sporangia. (c) Spores. (d) Swarm cell (arrowed). c, d Scale bar = 10$\upmu$m

</div>
</div>


---

## slime molds as "problem solvers"

### path finding

<!-- 
footer: "
    Nakagaki et al. (2000) “Maze-solving by an amoeboid organism,” https://www.nature.com/articles/35035159

    Tero et al. (2010), “Rules for Biologically Inspired Adaptive Network Design,”  https://www.science.org/doi/10.1126/science.1177894
"
-->

<div class="columns2">
<div>

- maze solving
  <!-- ![h:200 center](mazeSolving.png)  -->
$\quad\quad$<video src="mazeSolvingReal.mp4" controls height="400" allowfullscreen></video>

[YouTube: Slime mold solving a maze in the lab](https://www.youtube.com/watch?v=F3z_mdaQ5ac)

</div>
<div>

- Tokyo subway map
    <!-- ![h:200](tokyoBefore.png) ![h:200](tokyoAfter.png)  -->
$\quad\quad\quad\quad$<video src="tokyoMap.mp4" controls height="400" allowfullscreen></video>

[YouTube: Slime mold form a map of the Tokyo-area railway system](https://www.youtube.com/shorts/GwKuFREOgmo)

</div>
</div>

---

## slime molds as "problem solvers" - 2

### traveling salesperson problem

<!-- 
footer: " 

    Jones and Adamatzky (2014) “Computation of the travelling salesman problem by a shrinking blob,” https://doi.org/10.1007/s11047-013-9401-x
    
    Bajpai et al. (2026) “Tracking and distinguishing slime mold solutions to traveling salesperson problems through synchronized amplification in the non-equilibrium steady state,” http://arxiv.org/abs/2504.03492
"
-->

<div class="columns3" style="grid-template-columns: 2fr 2fr">
<div>

- under standard foraging, the plasmodium doesn't solve the TSP
  ![width:500 center](image-1.png)

</div>
<div>

- Bajpai et al. (2026): light feedback to keep the plasmodium in non-equilibrium
  ![width:500 center](travelingSlime.png)

</div>
</div>

---

## slime molds as "problem solvers" - 3

### towers of Hanoi puzzle

<!-- 
footer: "

    Reid and Beekman (2013) “Solving the Towers of Hanoi – how an amoeboid organism efficiently constructs transport networks,” https://doi.org/10.1242/jeb.081158
"
-->

<div class="columns2">
<div>

![width:550 center](hanoiSetup.png)
again needs some feedback!

</div>
<div>

![width:400 center](hanoiSolution-2.png)

</div>
</div>

---

### slime molds as ???

<!-- 
footer: "
    Kay et al., (2022) “Stepwise slime mould growth as a template for urban design,” https://www.nature.com/articles/s41598-022-05439-w

    Evangelidis et al., (2017) “Physarum machines imitating a Roman road network: the 3D approach,” https://www.nature.com/articles/s41598-017-06961-y

    Adamatzky, (2012) “The World’s Colonisation and Trade Routes Formation as Imitated by Slime Mould,” https://arxiv.org/abs/1209.3958v1

    Elek et al. (2021) “Polyphorm: Structural Analysis of Cosmological Datasets via Interactive Physarum Polycephalum Visualization,” https://ieeexplore.ieee.org/document/9240061

"
-->

<div class="columns3">
<div>

- urban designers?
  ![width:500 center](urbanDesign.png)

- Romans??
  ![width:500 center](balkans.png)

</div>
<div>

- colonizers???
  ![width:500 center](colonization.png)
  ![width:500 center](colonization2.png)

</div>
<div>

- the universe????
  - dark matter filaments:
  ![width:500 center](universe.png)
  - cosmic web:
  ![width:500 center](universe-2.png)

</div>
</div>

---

## to err is ~~human~~ slime mold

<!-- 
footer: "
    Latty and Beekman (2011) “Speed-accuracy trade-offs during foraging decisions in the acellular slime mould Physarum polycephalum,” https://dx.doi.org/10.1098/rspb.2010.1624
"
-->

### speed-accuracy trade-off

when having to choose between food sources, adding stressors reduce accuracy of choosing the larger one

<div class="columns2" style="grid-template-columns: 2fr 3fr">
<div>

![width:350 center](satSetup.png)

black: easy discrimination task
gray: difficult discrimination task

</div>
<div>

![width:600 center](satResultFull.png)

</div>
</div>

---

## to err is ~~human~~ slime mold - 2

### independence of irrelevant alternatives

<!-- 
footer: "

    Latty and Beekman, (2011) “Irrational decision-making in an amoeboid organism: transitivity and context-dependent preferences,” https://pmc.ncbi.nlm.nih.gov/articles/PMC3013386/
"
-->

when an overall worse option is introduced into a choice among two, slime molds sometimes choose it!

<div class="columns3">
<div>

overall worse decoy
![width:350 center](iiaSetup.jpg)

black: two-choice setup
gray: three-choice setup

</div>
<div>

non-starved plasmodia
![width:350 center](iiaResult_a.jpeg)
![width:350 center](iiaResult_xlabel.jpeg)

</div>
<div>

starved plasmodia
![width:350 center](iiaResult_b.jpeg)
![width:350 center](iiaResult_xlabel.jpeg)

</div>
</div>

---

## computational models

<!-- 
footer: "
    Kobayashi et al. (2006) “Mathematical Model for Rhythmic Protoplasmic Movement in the True Slime Mold,” https://doi.org/10.1007/s00285-006-0007-0

    Jones (2010a) “The emergence and dynamical evolution of complex transport networks from simple low-level behaviours,”  https://www.scopus.com/pages/publications/77949441365

"
-->

<div class="columns2">
<div>

**analytically derived**

- the slime mold's thickness is assumed to be/approximated by a mathematical rule
  $$\frac{\partial s}{\partial t} = \nabla\cdot(sM\nabla p)$$
  <!-- - $s(\mathbf x, t)$ is the sol thickness
  - $p(\mathbf x, t)$ is sol pressure -->
![width:400 center](solFlow.png)

<div class="columns2" style="gap: 1rem">
<div>

![width:290](circuitReal.png)
real slime mold patterns

</div>
<div>

![width:290](circuitSim.png)
simulation results

</div>
</div>



</div>
<div>

**Monte Carlo-based**

- lots of small particles make small decisions to generate overall behavior

![width:250 center](MCunit.png)

![width:490 center](MCgeneral.png)

</div>
</div>

---

### analyticaly derived models

<!-- 
footer: "
    Tero et al. (2007) “A mathematical model for adaptive transport network in path finding by true slime mold,” https://www.sciencedirect.com/science/article/pii/S002251930600289X

    Kobayashi et al. (2006) “Mathematical Model for Rhythmic Protoplasmic Movement in the True Slime Mold,” https://doi.org/10.1007/s00285-006-0007-0

"
-->

Tero et al (2007) adapted Kobayashi et al. (2006)'s model to graphs

![height:170 center](circuitFull.png)

<div class="columns2" style="grid-template-columns: 2fr 2fr">
<div>

- flux $Q_{ij}$ from node $i$ to $j$: 
$$\qquad Q_{ij} = \dfrac{D_{ij}}{L_{ij}}(p_i - p_j)$$
where $D_{ij}$ is the conductivity of the edge, $p_i$ are pressures at nodes
<div class="columns3" style="gap: 1rem">
<div>

flux _conserved_ at regular node $i$

$$\sum_j Q_{ij} = 0$$

</div>
<div>

flux _generated_ at source node

$$\sum_j Q_{\textrm{source},j} = I_0$$

</div>
<div>

flux _consumed_ at sink node

$$\sum_j Q_{\textrm{sink},j} = -I_0$$

</div>
</div>

</div>
<div>

- adapt the conductivities according to
  $$\dfrac{d}{dt}D_{ij} = f(|Q_{ij}|) - rD_{ij}$$
  where
  $$f(x) = x^\mu$$
  or
  $$f(x) = \dfrac{(1+\alpha)x^\mu}{1 +\alpha x^\mu}$$

</div>
</div>

---

### analyticaly derived models - 2

<!-- 
footer: "

Tero et al. (2010) “Rules for Biologically Inspired Adaptive Network Design,” https://doi.org/10.1126/science.1177894

Bonifaci et al. (2012) ”Physarum can compute shortest paths” https://doi.org/10.1016/j.jtbi.2012.06.017

Bonifaci (2012) “Physarum can compute shortest paths: A short proof” https://doi.org/10.1016/j.ipl.2012.09.005
    
"
-->

<div class="columns2" style="grid-template-columns: 1fr 1fr">
<div>

- **this is just a lumped circuit model!**
  $$\qquad Q_{ij} = \dfrac{D_{ij}}{L_{ij}}(p_i - p_j)$$
  - $p_i$ is node voltages,
  - $Q_{ij}$ is the current,
  - $G_{ij} = \dfrac{D_{ij}}{L_{ij}}$ is the conductance

<!-- ![width:300 center](wardog.gif) -->
![width:300 center](image.png)

</div>
<div>

Tero et al. (2010) replicate the Tokyo railway:

![width:400 center](image-3.png)

Bonifaci et al. (2012) proves that the circuit model is optimal, with a shorter proof by Bonifaci (2012)

</div>
</div>

---

### Monte Carlo-based models

<!-- 
footer: "
    Jones (2010a) “The emergence and dynamical evolution of complex transport networks from simple low-level behaviours,”  https://www.scopus.com/pages/publications/77949441365

    Jones (2010b) “Characteristics of Pattern Formation and Evolution in Approximations of Physarum Transport Networks”  https://doi.org/10.1162/artl.2010.16.2.16202

    Elek et al. (2022) “Monte Carlo Physarum Machine: Characteristics of Pattern Formation in Continuous Stochastic Transport Networks” https://doi.org/10.1162/artl_a_00351
"
-->

simple actions of little particles can give rise to complex behavior at the population level...

<div class="columns2" style="grid-template-columns: 2fr 3fr">
<div>

Jones (2010a)'s model:

![width:300 center](MCalgo.png)
![width:300 center](MCunit.png)

</div>
<div>

Jones (2010b)'s _update_ to the model: chemoattraction and chemorepulsion

![width:500 center](image-2.png)

Elek et al. (2022)'s model:

![width:500 center](MCPM.png)

<!-- **can we build on this?**

- say each particle "looks" at all the nodes it can travel to and assigns a positive "score" to each of them
  - softmax decision:
    - sample the next node proportional to these scores
  - Metropolis-Hastings decision:
    - sample a candidate next node
      - if better, move there
      - if worse, move or stay probabilistically -->

</div>
</div>

---

### Monte Carlo-based models - 2

<!-- 
footer: "
    Jones and Adamatzky (2014) “Computation of the travelling salesman problem by a shrinking blob,” https://doi.org/10.1007/s11047-013-9401-x

    Jones (2010b) “Characteristics of Pattern Formation and Evolution in Approximations of Physarum Transport Networks”  https://doi.org/10.1162/artl.2010.16.2.16202
"
-->

Jones and Adamatzky (2014) use the model in Jones (2010b) to devise a solution to TSP

<div class="columns2" style="grid-template-columns: 3fr 2fr">
<div>

![width:500 center](travelingSlime2.png)

</div>
<div>

![width:500 center](travelingSlime2_read.png)

</div>
</div>

---

<!-- 
footer: "
    
"
-->

## results and outcomes

- a `ratinabox`-style toolbox emerges!
  - `world = slimeWorld(node_locs, C_, light, slime, opts)`
  - `slime = circuitSlime(world, options)`
  - `slime = softmaxSlime(world, options)`
  - `slime = MHslime(world, options)`

<div class="columns3" style="grid-template-columns: 1fr 1fr 1fr">
<div>


</div>
<div>


</div>
<div>

</div>
</div>

---

<!-- 
footer: "
    
"
-->

## results and outcomes

- a `ratinabox`-style toolbox emerges!
  - `world = slimeWorld(node_locs, C_, light, slime, opts)`
  - `slime = circuitSlime(world, options)`
  - `slime = softmaxSlime(world, options)`
  - `slime = MHslime(world, options)`
- example:

<div class="columns3" style="grid-template-columns: 1fr 1fr 1fr">
<div>

![height:300 center](results/random_map.png) 

</div>
<div>

![height:300 center](results/random_env.png)

</div>
<div>

</div>
</div>

---

<!-- 
footer: "
    
"
-->

## results and outcomes

- a `ratinabox`-style toolbox emerges!
  - `world = slimeWorld(node_locs, C_, light, slime, opts)`
  - `slime = circuitSlime(world, options)`
  - `slime = softmaxSlime(world, options)`
  - `slime = MHslime(world, options)`
- example:

<div class="columns3" style="grid-template-columns: 1fr 1fr 1fr">
<div>

![height:300 center](results/random_map.png) 

</div>
<div>

![height:300 center](results/random_env.png)

</div>
<div>

![height:300 center](results/circuit_random.gif)

</div>
</div>

---

## results and outcomes - 2

### path-finding and detours

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/circuit_gridWorld.gif)

</div>
<div>

</div>
</div>

---

## results and outcomes - 2

### path-finding and detours

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/circuit_gridWorld.gif)

</div>
<div>

![height:500 center](results/circuit_gridWorld2.gif)

</div>
</div>

---

## results and outcomes - 3

### path memory

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/circuit_gridWorld2.gif)

</div>
<div>

</div>
</div>

---

## results and outcomes - 3

### path memory

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/circuit_gridWorld2.gif)

</div>
<div>

![height:500 center](results/circuit_gridWorld3.gif)

</div>
</div>

---

## results and outcomes - 4

### undesirable paths

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/light_gridWorld.png)

</div>
<div>

</div>
</div>

---

## results and outcomes - 4

### undesirable paths

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/light_gridWorld.png)

</div>
<div>

![height:500 center](results/circuit_gridWorld4.gif)

</div>
</div>

---

## results and outcomes - 5

### railway map

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/bigger/circuit_gridWorld_noShuffle.gif)

</div>
<div>

</div>
</div>

---

## results and outcomes - 5

### railway map

<div class="columns3" style="grid-template-columns: 1fr 1fr">
<div>

![height:500 center](results/bigger/circuit_gridWorld_noShuffle.gif)

</div>
<div>

![height:500 center](results/bigger/circuit_gridWorld_multiShuffle.gif)

</div>
</div>

---

<!-- 
footer: "
    
"
-->

## future directions

<div class="columns3" style="grid-template-columns: 1fr 1fr 1fr">
<div>

- spatial memory 
  - Tolman's sun maze: latent learning in slime molds?
- temporal memory: habituation to repeated stimuli
- foraging experiments
- memory sharing in slime molds in contact
- equivalence between models
- ...

</div>
<div>

![height:300 center](sunMaze_before.png)

</div>
<div>

![height:300 center](sunMaze_after.png)

</div>
</div>

---

## thank you!