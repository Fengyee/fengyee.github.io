---
title: "Computing SASNet’s input masks before training"
date: 2026-12-15
draft: false
authors: ["Haoan Feng"]
summary: "A photograph can tell us where to use high frequencies. Replaying learned masks reveals what a single map can miss."
tldr: "I fit one network per photograph. At width 256, precomputing the input masks cut **GPU time per step by 28%** on Kodak 5. On 22 Open Images crops excluded from calibration, computed masks trailed learned masks by **0.08 dB** on average after 5,000 steps per crop, versus **0.84 dB** at width 128. No width met my boundary tolerance."
tags: ["INR", "SASNet", "Image reconstruction"]
image:
  alt_text: "A lighthouse and its roofline split between the photograph and a computed frequency mask."
---

A few pixels separate the red roof from the blue sky in Figure 1. A network drawing this photograph has to change color abruptly at the roofline and then keep nearly the same shade of blue for dozens of pixels. The high frequencies that help draw the edge can leave ripples in the sky.

{{< post-figure src="roof" label="Figure 1" alt="The first mask picks out the roofline, lighthouse and rocks. Most of the sky is black." caption="The gold boxes in Kodak 21 mark the crops enlarged 2× below. On the right, white lets a group of waves through at full strength, black switches it off and gray lets a fraction through." >}}

In our [original SASNet paper](https://arxiv.org/abs/2503.09750), we trained a second network to decide how strongly each group of waves should contribute at each pixel. That cost time at every step. Yet the map on the right already picks out the roofline. I computed it directly from the photograph before training.

How much of the improvement could I keep by fixing those maps from the first step to the last?

## Computing the four spatial masks

The network maps pixel coordinates to RGB through an input layer of sine waves and two hidden layers with sine activations. Width counts the input waves and the units in each hidden layer. To isolate the input masks, I fixed the gain after each hidden layer at 0.5 in every comparison.

### Local gain at the roofline

The lowest frequency band stays on. At each pixel, a mask multiplies all waves in one higher band by the same gain $m$ between zero and one.

For this calculation, let the pixels in a small patch share one gain. Close the band and hold the others fixed. Let $r$ be the RGB error (target minus prediction) and $v$ the derivative of predicted RGB with respect to the gain at zero. Opening the band slightly leaves an error of approximately $r-mv$. For a nonzero response, the gain that minimizes squared error in this linear approximation is

$$
m^*=\mathrm{clip}_{[0,1]}\!\left(\frac{\langle r,v\rangle}{\langle v,v\rangle}\right).
$$

The inner products sum over pixels and colors. If the roof is too blue and opening the band makes it bluer, the best gain can be zero. If the response points in the right direction and has roughly the same strength across patches, the gain scales with local error amplitude.

Before training, I can estimate the size of the error from the detail that lower bands are likely to miss. The direction of the response is still unknown.

### Frequency reach of the lower bands

Sine layers generate harmonics. An input at frequency 8 can produce an output at 24. In SASNet’s embedding, each image axis spans $[-1,1]$ and the base period is 2.1. Frequency $n$ therefore means $2n/2.1$ cycles across that axis, whatever its pixel count.

To estimate harmonic power, I used six width-128 networks fitted to [Kodak photographs](https://r0k.us/graphics/kodak/) with all gains set to one. I modeled output frequencies as sums of signed input frequencies, weighting each band by the mean squared weights connecting it to the first hidden layer.

Excluding mean brightness, I draw the smallest square centered at zero that contains 90% of the modeled power. Its half-width is the **frequency reach**. The lowest band ends at 8 and reaches 36. Adding bands gives 46, 64 and 91. I would recalibrate these natural-image hyperparameters for terrain.

### From filtered detail to gain

For the first mask I set the half-power radius of a circular fourth-order Butterworth high-pass filter to 36 **in the same embedding units**. Along either axis that works out to about 34.3 cycles across the original image.

I average the squared response over RGB channels, smooth with a Gaussian ($\sigma=0.5$ pixels) and subtract a noise floor of 0.0003 for RGB in $[0,1]$. Call the result at each pixel $E$ and its 99th percentile across the image $Q$.

$$
m=\sqrt{\mathrm{clip}_{[0,1]}\!\left(\frac{E}{\max(Q,10^{-15})}\right)}.
$$

The square root converts energy to amplitude. In Figure 1, the 99th percentile gets full gain and a quarter of that energy gets half gain. I repeat this at the other three radii.

## What a training step costs

To learn the masks, SASNet looks up features in a multiresolution hash grid and feeds them to a small network. Each step also computes gradients through both. With computed masks, I cache two values per wave at each pixel. Figure 2 shows why that still lets me shift the wave as the network learns.

{{< post-figure src="overview" label="Figure 2" alt="The lowest band reaches 90% of its modeled power at radius 36. The first mask uses that radius. Training reuses two cached values to learn each wave’s phase." caption="Follow the blue curve to 90% power. Its radius of 36 sets the first filter on Kodak 21. Blue and orange in the middle image show negative and positive detail. The cache uses the wave’s angle a at each pixel and its fixed gain m. Changing the phase b simply mixes the two cached values in new proportions." >}}

The simplest baseline leaves every band open. I score the reconstruction against the original pixels using peak signal-to-noise ratio (PSNR). Higher scores mean less squared error. In Figure 3, computing the masks raises PSNR at almost exactly the cost of leaving every band open.

{{< post-figure src="cost" label="Figure 3" alt="At width 128 on Kodak 5, computing masks raises PSNR from 24.50 to 27.56 dB at about 23 ms per step. Learned masks reach 27.88 dB at 40 ms." caption="Higher and farther left is better. Each point pairs the mean score of two fits on Kodak 5 with a separate timing on the same photograph. I report the median of three interleaved runs of 100 full-image steps on an RTX A5000." >}}

Across all 12 Kodak development photographs at width 128, computed masks gained **3.33 dB** over leaving the bands open. Learned masks gained **3.74 dB**. Most of the benefit was already there in the photograph.

I timed the learned masks with SASNet’s [Kaolin Wisp](https://github.com/NVIDIAGameWorks/kaolin-wisp) hash grid and fixed hidden gains. Switching to cached masks cut a step from 40.05 to 23.36 ms at width 128 and from 74.79 to 53.81 ms at width 256. Those savings of **42% and 28%** apply to repeated GPU steps in this implementation.

I timed setup separately on the lighthouse. Computing the four masks took 59.4 ms. Building the cache took another 6.1 ms at width 128 or 12.1 ms at width 256. Both timings exclude the six calibration fits shared across photographs.

## Where wider networks still disagree

At width 256, computed masks scored 0.54 dB above learned masks on average across Kodak. I had used Kodak to choose the filter, so I took the same settings to 22 new [Open Images](https://storage.googleapis.com/openimages/web/index.html) crops.

I fit each image for 5,000 steps using all 768 × 512 pixels, with dimensions reversed for portraits. Both methods used the same input frequencies and two sets of starting weights. I averaged the paired differences for each image before averaging across images.

At width 128, learned masks won on **21 of 22** crops. At width 256, computed masks won on **12 of 22** and still trailed by 0.08 dB on average. A win count gives the same weight to a narrow win and a large loss.

To assess edges like the roofline, I identified smooth regions from the original photograph and scored a strip up to 12 pixels wide just outside them. For regional PSNR I compared predictions with a copy denoised by [non-local means](https://www.ipol.im/pub/art/2011/bcm_nlm/) to reduce the influence of grain. The strip covered at least 1% of the image on 9 Kodak photographs and 18 Open Images crops.

Before comparing widths, I set a rule for switching to computed masks. For whole images, smooth areas and boundaries, the mean difference minus one standard error had to reach −0.3 dB or better. For each initialization, the mean whole-image loss across photographs also had to stay within 0.5 dB.

{{< post-figure src="width" label="Figure 4" alt="Computed masks trail by 0.84, 0.08 and 0.08 dB on Open Images. All four boundary estimates at widths 192 and 256 favor learned masks." caption="Right of zero favors computed masks. Each bar extends one standard error across images in both directions. For a score to pass my check, the left tip must fall on or to the right of the dashed line at −0.3 dB." >}}

Look at the bottom purple square in Figure 4. At width 256 the average boundary loss on Open Images was only 0.12 dB, but the bar extends to **−0.41 dB**. All four comparisons at widths 192 and 256 passed the whole-image and initialization checks. All four missed the boundary requirement. One also missed the smooth-area threshold, at width 192 on Open Images (−0.34 dB after subtracting one standard error).

For natural photographs I would start with computed masks in a wide network when average quality and fitting time matter most. I would keep learning the masks when clean edges are critical.

## Freezing the final masks from step one

At width 128 I saved the final masks from joint training, reset the image network to its original weights and held those masks fixed throughout a second fit.

Every Kodak photograph got worse. Across the 12 images, the mean loss relative to joint training was **1.86 dB** for one initialization and **1.80 dB** for the other. The masks computed from the photograph lost just 0.43 and 0.38 dB on the same fits.

I then recorded 22 snapshots during joint training and linearly interpolated the masks between them. Replaying the sequence from its original weights recovered the mean Kodak PSNR of joint training to two decimal places for both initializations. Borrowing the other initialization’s sequence for the same photograph cost about 2 dB on average, even after matching each band’s mean gain before clipping.

At width 256 I tested the first initialization. Even its own sequence lost 0.71 dB, and saving 107 snapshots barely changed the result. I still cannot explain that failure.

The roofline stays put. What changes is how the network responds when a mask lets more of a wave through. At width 128 each sequence worked best with its own initialization. Swapping sequences changes both the gains and their timing, so their individual contributions remain open. To understand why learning masks helps a narrow network fit more detail, I would track the RGB error at the roofline alongside the color change each band can produce, step by step.

---

**References**

My follow-up study, [*Understanding and Computing Spatial Frequency Masks in SASNet*](https://arxiv.org/abs/2612.25056), reports the calibration (Table 1), reconstruction scores (Table 2), GPU timings (Table 3) and width-128 replay results (Table 4).

**Original SASNet** · [Feng et al., CVPR 2026](https://fengyee.github.io/SASNet_inr/) · [Model code](https://github.com/Fengyee/SASNet_inr)

**Network architecture** · [Sitzmann et al. on sine activations](https://arxiv.org/abs/2006.09661) · [Müller et al. on multiresolution hash grids](https://arxiv.org/abs/2201.05989)

**Frequency analysis** · [Yüce et al. on harmonics](https://arxiv.org/abs/2112.01917) · [Novello et al. on frequency embeddings](https://arxiv.org/abs/2407.21121)
