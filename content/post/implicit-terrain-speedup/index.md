---
title: "Accelerating ridge and valley tracing with quintic B-splines"
date: 2026-12-14
authors: ["Haoan Feng"]
summary: "Three ways to compute terrain gradients during tracing, and how each affects the ridges and valleys we recover."
tldr: "Starting from known critical points, **quintic B-splines** and three CPU threads cut tracing time from 913.2 to 81.8 ms (**11.16×** including setup, **7.61×** in an earlier run). All 808 paths matched the reference endpoints and shapes within tolerance. The best Gradient INR matched 781."

tags: ["Terrain", "INR", "Topology"]
image:
  alt_text: "Red ridges and blue valleys traced over a shaded relief map."
---

A ridge separates two valleys. Shift it slightly and a downhill path can end in a different valley, even if the change in elevation is barely visible. That sensitivity makes tracing ridges and valleys a demanding test of a fast approximation to a terrain.

{{< post-figure src="overview" alt="A shaded elevation grid and the corresponding ridge and valley network, with the same patch outlined in black." label="Figure 1" caption="The same patch of California twice. On the left, tan is high and teal is low. On the right, red ridges run up to peaks (triangles) and blue valleys run down to pits (circles). Diamonds mark mountain passes. Some paths leave the map." >}}

The left image comes from a grid of 193 × 193 elevations. Three neighboring samples in the middle row read 1,673.77, 1,674.09 and 1,673.44 meters. Across a map with 378 meters of relief, a bump that small barely registers in the colors. Yet some of the busiest parts of the drawing on the right lie in that nearly uniform teal.

The lines on the right form a **surface network**, a graph whose vertices are peaks, pits and mountain passes. Its edges follow ridges and valleys.

The graph tells us which peaks a pass connects. Smoothing the terrain can remove peaks and change those connections, so each level of smoothing needs its own graph. Even on a fixed surface, changing the stopping tolerance can mean retracing hundreds of paths.

In [ImplicitTerrain](/publication/feng-2024-implicitterrain/), we fit a neural network to elevation samples. Tracing a single path requires repeatedly differentiating this network at positions that depend on the previous step. I tried two ways to reduce that cost. The first learns to predict the gradient directly. The second samples the elevation network on a regular grid and computes gradients from a spline.

## Surface network extraction

Figure 2 enlarges the black square in Figure 1. At the first diamond, the terrain reaches a local maximum along the blue valley and a local minimum along the red ridge. A mountain pass with this geometry is a *saddle*.

{{< post-figure src="valley" alt="Four paths start at one saddle. In the right panel a reference valley goes to pit A and a predicted valley goes to pit B, passing on opposite sides of a second saddle." label="Figure 2" caption="The arrows on the left point away from the starting pass. On the right, follow the downhill path toward the bottom of the map. The inset shows how the blue and purple paths slip past opposite sides of the second pass." >}}

Each saddle gives us four paths, two uphill and two downhill. On this fitted surface I found 22 saddles, which leaves 88 paths to draw. The blue line ending at A will be our test case. Here and throughout, the reference is the fitted neural surface.

### Critical points and saddle directions

Write the elevation at a point $p=(x,y)$ as $f(p)$. Here $f$ is a neural network that takes two coordinates and returns a height. This way of representing a function with a coordinate network is called an *implicit neural representation*, or INR. In the [original paper](https://arxiv.org/html/2406.00227v1#S3) we separated the smooth terrain from the fine detail. We traced the smooth terrain.

The gradient $\nabla f$ is an arrow pointing steepest uphill. Turn it around to go downhill. Scale the arrow to unit length and we can choose how far to step independently of how steep the slope is.

At a saddle, the gradient is zero. To launch a path we need the curvature of the surface.

I find critical points by solving $\nabla f(p)=0$ with Newton’s method from many starting locations. A local minimum of the gradient magnitude can still be positive, so I check the residual at each candidate. At a saddle the surface curves upward along one axis and downward along another. The eigenvectors of the matrix of second derivatives, the Hessian, give these axes. We move a tiny distance along the chosen axis before asking for the first arrow.

### Adaptive integration costs

{{< post-figure src="trace-loop" alt="Find critical points, launch four paths at each saddle, then repeatedly query the gradient and take adaptive steps until a path reaches its destination." label="Figure 3" caption="The top row sets up the map. The bottom loop runs for every path. We finish a path when it enters a small circle around a peak or pit, or crosses the map boundary." >}}

A long step can cut across a bend. My integrator estimates the next position twice, at different orders of accuracy. If the estimates disagree too much, it shrinks the step and tries again. Each attempt costs three fresh gradient queries, even if we discard it. With automatic differentiation, each query runs the elevation network forward and then backpropagates to the coordinates.

There are three ways to supply that gradient. They differ in what you prepare up front and what you pay for at every step.

{{< post-figure src="gradient-routes" alt="Autodiff differentiates the height network at each query. Gradient INR predicts two components after training. A spline reads 36 coefficients from a precomputed table." label="Figure 4" caption="All three start with a fitted elevation network. Each attempted step needs three new gradient queries. The middle and bottom rows move some of that work out of the tracing loop." >}}

## Path tracing with a Gradient INR

A network that predicts both components of the gradient can replace each forward and backward pass through the elevation model with one forward pass.

I sampled 65,536 positions on the map, computed their gradients with automatic differentiation and trained a second network, $G(x,y)$, to predict those two numbers. I’ll call it a **Gradient INR**. Once training finished, I traced each path using $G$ alone.

On 8,192 test points the relative error was just **0.58%**, measured by stacking all the gradients into one long vector and comparing its error norm with the reference norm. Only **50 of the 88 paths** reached the right destination.

### Zero gradients at critical points

Just below the starting saddle in Figure 2, the reference gradient points uphill. For the downhill path to A, reversing it gives a direction down and to the right. The predicted downhill direction pointed left instead, an error of 67.6°.

{{< post-figure src="directions" alt="At the start of the path to A, the predicted direction changes from down-left to down-right after zero-point correction. The median angle error over 88 paths falls from 74.5 to 1.4 degrees." label="Figure 5" caption="Left, the arrows have been rescaled to the same length. The corrected green arrow almost covers the blue reference. Right, each pair of dots represents one path. Before correction, 36 arrows were more than 90° off." >}}

A small absolute error can dominate the direction of a short vector. For example, adding a perpendicular component of the same magnitude rotates a vector by 45°. Gradients near saddles contribute little to the aggregate error, yet they determine the initial direction of every path.

Uniform sampling rarely hits a critical point exactly. I adjusted the network weights to enforce zero gradients at the known peaks, pits and saddles. The initial direction error for the path to A fell to **0.8°**, and 86 of 88 paths reached the right destination.

The path to A was one of the two exceptions. It still ended at B.

### Direction loss on gentle slopes

In the inset in Figure 2, the red ridge through the second saddle separates the two downhill routes. Halfway between the saddles, the reference valley and ridge are about a tenth of a pixel apart on a 1,000-pixel-wide map. The Gradient INR reversed their order. The valley ended in a different pit and the ridge climbed to a different peak.

I let the network trace its own paths, sampled points along them, and went back to the height field for training labels. Two rounds of fine-tuning improved the number of paths that matched both the destination and the shape from 67 to 85.

The squared error used in training gives little weight to direction on gentle slopes. For two vectors of length $r$ separated by an angle $\theta$, the squared error is

$$
2r^2(1-\cos\theta).
$$

Make the slope ten times gentler and the same wrong turn costs a hundred times less during training. The integrator still follows that arrow for a full step.

For the gentlest tenth of the training samples I added a loss on the normalized arrows, skipping zeros. Putting a floor under the normalization denominator kept very short arrows from dominating the loss. This helped a few more curves on the larger benchmark below. In all four settings I tried, our valley still ended at B.

### Integrability of the predicted field

The total elevation change around any closed loop must be zero. This gives us a way to test whether a vector field could be the gradient of a single surface.

A network with two outputs $G=(G_x,G_y)$ can fit individual measurements closely without satisfying that check. For a smooth height function $S$, the field $G=\nabla S$ automatically satisfies

$$
\frac{\partial G_x}{\partial y}=\frac{\partial G_y}{\partial x}.
$$

Both sides are the same mixed derivative. On a square map, this equality guarantees that a smooth vector field comes from a height function. That property is called *integrability*. A generic two-output network has no such constraint.

Even an integrable field can put a ridge in the wrong place, so the detour to B alone cannot establish whether inconsistent slopes caused the error. Differentiating a smooth elevation surface guarantees integrability and lets us test the remaining approximation error directly on the paths.

## Quintic B-splines for terrain elevation

The three elevation samples in Figure 1 rise and then fall. The neural surface may smooth away that small bump. To reproduce the paths on the fitted surface, I built the spline from heights predicted by the network.

I divided each side of the fitted map into 256 intervals and queried the network at all 257 × 257 intersections. I added three rows of samples beyond each edge so that near the boundary the interpolant would have neighbors on both sides. Tracing still stops at the original boundary.

The grid includes points that no path will visit. Its advantage is that all coordinates are known in advance, so a single batched forward pass can evaluate thousands of heights. During tracing, each new query depends on the previous gradient.

### Cubic versus quintic interpolation

A spline joins short polynomial pieces smoothly. A quintic spline uses pieces of degree at most five. Cubics are cheaper, so I tried those first. On a separate development map, nine paths headed more than 90° away from the reference direction at launch. Switching to quintics on the same grid brought all 452 paths within the endpoint and shape tolerances. That’s how I chose the degree for this grid.

{{< post-figure src="spline-profile" alt="On a horizontal slice through the second saddle, three interpolants agree at samples but have different slopes. Six quintic basis functions overlap at one query." label="Figure 6" caption="A slice through the second pass, sampled at eight times the tracing grid spacing to make the differences visible. Left and center use the same samples and horizontal coordinates. At right, the vertical line crosses all six active quintic basis functions. Coordinates and heights are normalized." >}}

### Local derivatives on a 6 × 6 stencil

The black dot in Figure 7 marks a gradient query just before the second saddle on the route to A. The small dots mark the elevation samples.

{{< post-figure src="stencil" alt="A downhill arrow at p points down and right. Two six-by-six weight matrices show left-right and bottom-top differencing." label="Figure 7" caption="The dashed square locates the 36 spline coefficients used at this step. Orange weights add, blue weights subtract. The middle panel compares right with left, the last panel compares top with bottom. The weights change as the point moves." >}}

The spline is a weighted sum of overlapping basis functions. Each one is active only over a short interval. With degree five, at most six basis functions overlap at any position along an axis. Six across and six down gives us just **36 coefficients** to read.

Let $B_i$ and $B_j$ be the basis functions along the two axes. At setup time we solve for coefficients $c_{ij}$ that make the surface pass through the height samples. These coefficients generally differ from the sampled heights. The resulting surface is

$$
S(x,y)=\sum_{i,j}c_{ij}B_i(x)B_j(y).
$$

To get the horizontal slope, replace $B_i(x)$ with its derivative. For the vertical slope, differentiate $B_j(y)$ instead. That gives the two weight patterns above. Multiply each pattern by the same block of coefficients and sum.

At the black dot I get $(-0.1529, 0.3604)$ in normalized coordinates. The ground gets lower to the right and higher toward the top of the map. So our next step downhill goes **right and down, mostly down**.

I restarted the trace at the first pass. This time the valley slipped to the left of the second pass and reached A. The other 87 paths reached the right destinations too.

## Parallel tracing and early stopping

I timed three other maps with 52, 52 and 704 paths. Switching from autodiff to SciPy’s quintic spline derivatives cut the total from **913 ms to 232 ms**, including the time to build the tables.

The batch schedule still wasted work on short paths. One path reached its destination on attempt 7, but the tracer computed 64 attempts.

I’d batched the paths to keep the neural network busy. Every path in a batch advanced for 64 attempts before I checked the saved positions for arrivals. For that short path, I threw away 57 attempts, or 171 gradient evaluations.

{{< post-figure src="blocks" alt="A staircase of batched step counts sits above a green curve of required steps for 704 paths." label="Figure 8" caption="One path per position along the horizontal axis. Green shows the attempts each path needed. Orange reconstructs the old 64-attempt schedule. The shaded area is discarded work." >}}

With a small local table lookup, there was little reason to wait for a batch. I put spline differentiation, stepping and endpoint checks in one C++ loop. Three threads share the same table. Each picks up a path and traces it until it finishes, then takes the next one.

On the largest map the query count fell from 187,136 to 120,713. Across all three maps, the fused loop took **81.8 ms** including the tables. With those tables already in memory, another trace took **7.8 ms**.

## Runtime and path accuracy

### Endpoint and shape criteria

A path can reach the right pit by cutting a corner. To check its shape, imagine two people walking the reference and candidate curves, connected by a leash. They can wait for each other, but neither can walk backward. The shortest leash that lets them complete both walks is the continuous Fréchet distance.

I required the same peak, pit or exit side and a leash no longer than one thousandth of the map width against each of three high-accuracy reference traces. All 808 paths passed with the fused spline tracer.

### Speedup on 808 paths

{{< post-figure src="time-quality" alt="Tracing times and number of paths passing both tests. All spline methods pass 808 paths. Directly learned gradients pass fewer." label="Figure 9" caption="Left, the total time for the same three maps. The last row reuses the spline tables. Right, each dot is one configuration or training seed. The closer to the upper left, the faster the method and the more paths it reproduced." >}}

At the same 512-attempt limit, Gradient INR ran about **2.34×** as fast as autodiff without calling the elevation network during tracing. Direction supervision improved the shape of a few paths, but the number of correct destinations stayed the same for both seeds. Even the better run left 27 paths outside the acceptance criteria.

{{< post-figure src="benchmark" alt="All 808 paths pass with autodiff and quintic splines. The Gradient INR passes 768 to 776 paths, or 772 to 781 with direction supervision." label="Table 1" caption="Apple M5 Pro CPU. Each time sums the medians of 22 interleaved runs per map. We allowed 512 attempts per path. Timeouts count as failures. Ranges span two training seeds. Training is extra time in seconds across the three maps, excluding label preparation and calibration." >}}

The **11.16×** figure comes from this side-by-side run. An earlier benchmark gave **7.61×** (525.4 to 69.0 ms). Most of the difference came from autodiff on the largest map, which rose from 265 to 652 ms. I haven’t isolated the cause. The same 808 paths passed both times.

Timing starts with a loaded height model, known critical points and launch directions. It includes sampling the network, fitting the spline, moving the stepping loop into C++, checking for arrivals at each step and sharing the work across three threads. Training the height model, finding critical points, first-time compilation and scoring are separate.

Of the 81.8 ms spent tracing with the fused spline implementation, **74 ms went into building the tables**. That cost makes direct differentiation attractive for a handful of queries. For repeated traces of the same surface, the table can stay in memory and the next trace takes just 7.8 ms.

The grid spacing still needs validation on each new terrain. The valley in Figure 2 illustrates why. A displacement smaller than a pixel can change which pit a valley reaches, an error that an average over thousands of gradient samples can easily hide.

---

**Further reading** · [ImplicitTerrain paper](https://arxiv.org/abs/2406.00227) · [Project and demos](https://fengyee.github.io/implicit-terrain/)

[Copernicus GLO-30](https://doi.org/10.5270/ESA-c5d3d65) terrain figures produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA, all rights reserved.
