---
layout: center
---

# CNNs in Particle Physics & Astrophysics

---
zoom: 0.8
---

# Why CNN? The HEP Physics Problem

<div class="grid grid-cols-[3fr_2fr] gap-5">
<div>

### The classification challenge at the LHC
* The LHC produces $\sim 10^9$ events/second
* After trigger: $\sim 10^3$ events/second stored
* We need to **discriminate signal from enormous backgrounds**

<br>

### Traditional approach
* Reconstruct event → compute **hand-crafted observables**
  * $p_T$, $\eta$, $\phi$, jet mass, $N$-subjettiness $\tau_N$, ...
* Feed observables into BDT or shallow NN
* **Problem:** expert knowledge is required; information may be discarded

<br>

### CNN approach
* Represent the event as an **image** (or multi-channel tensor)
* Let the CNN **learn** discriminating features end-to-end
* In principle: no lost information, no physics bias

</div>
<div>

### When is a detector an image?

<br>

| Detector | Grid? | CNN? |
|----------|-------|------|
| ECAL $(\eta, \phi)$ | ✅ | ✅ |
| Jet $(\eta, \phi)$ plane | ✅ | ✅ |
| LArTPC wire-time | ✅ | ✅ |
| IceCube DOM grid | ✅ | ✅ |
| ID pixel hits | 2D | ✅ |

<br>

> *"If your detector has a notion of neighborhood, a CNN can exploit it."*

</div>
</div>

<!--
**Presenter Notes:**

**The core question:** Why would a computer vision technique work in particle physics?

**The answer:** Many HEP detectors ARE cameras, just with different input quantities than RGB:
- Calorimeter cells → pixels
- Deposited energy → pixel intensity
- Different readout layers → color channels

**The traditional pipeline:**
- Theorists + experimentalists design observables based on physics insight
- These observables encode what we THINK matters
- CNNs can potentially find patterns we didn't think of

**Important caveat for the audience:**
- CNNs are not magic; they still need training data (usually MC simulation)
- Simulation-to-real gap is a crucial HEP-specific challenge
- Interpretability is harder than with hand-crafted variables
-->

---
zoom: 0.9
---

# A Brief History: CNNs Arrive in HEP

<script setup>
const timelineSource = `
- [2014] #7fc97f Cogan et al. — first "Jet Image" paper
- [2016] #7fc97f de Oliveira et al. — "Jet-images; deep learning edition"
- [2016] #dd5de4 CMS: CNN for boosted W tagging
- [2017] #dd5de4 ATLAS: RNN/CNN for jet flavour
- [2018] #e0891e CaloGAN (GAN + CNN for fast shower sim)
- [2019] #330fff ParticleNet (graph CNN on point cloud)
- [2020] #dd5de4 CMS: DeepJet CNN deployed for Run 3
@ [2022~2026] #d9ff00 Foundation models, transformers replace CNNs for some tasks
`
</script>

<ChronosTimeline :source="timelineSource" />

<!--
**Presenter Notes:**

**The 2014–2016 breakthrough:**
- Cogan et al. (2014) first proposed treating jets as images
- de Oliveira et al. (2016) showed a CNN on jet images beats BDTs
- This is directly analogous to ImageNet in computer vision: a clear proof of concept that changes the field

**For the audience:** These papers used the same LeNet-style architectures we just discussed!

**The evolution:**
- 2016–2019: CNN dominated HEP ML papers
- ~2019: Graph Neural Networks (treating jets as point clouds) became more popular
- ~2022: Transformers (like ViT) catching up

**Key question for students:** Why graph networks instead of CNNs? Because calorimeter cells are irregular in real detectors. CNNs assume a regular grid.

**Living Review:** Tell students this paper (updated regularly on arXiv) is the most comprehensive reference for ML in HEP.
-->

---
zoom: 0.85
---

# Jet Images

<div class="grid grid-cols-[4fr_3fr] gap-5">
<div>

### Jets as pixelated images
* Jet constituents define deposits on the $(\eta, \phi)$ plane
* **Pixel $(i,j)$**: total $p_T$ of particles in cell $(\eta_i, \phi_j)$
* Multi-channel: separate images for charged tracks,<br> neutral EM, neutral hadronic

<br>

#### Quark vs. Gluon discrimination
| Feature | Quark jet | Gluon jet |
|---------|-----------|-----------|
| Multiplicity | lower | higher |
| Spread $(\Delta R)$ | narrower | broader |
| Image | compact core | diffuse halo |

<br>

#### CNN learns these patterns **without being told about them**
</div>
<div>

<br>

<figure>
  <img src="/Jet_image.png" style="width: 450px !important;">
</figure>


<small>de Oliveira et al., [arXiv:1511.05190](https://arxiv.org/abs/1511.05190)</small>


</div>
</div>

<!--
**Presenter Notes:**

**The jet image concept:**

1. Take all particles in a jet
2. Project their (eta, phi) positions onto a pixel grid
3. Sum their pT contributions per pixel
4. The result looks like a blurry, sparse image

**Preprocessing is critical:**
- Without centering/rotating/flipping, the CNN wastes capacity learning rotational/shift invariances that we KNOW from physics
- This is domain knowledge being encoded as preprocessing
- Note: IRC safety is implicitly encoded when we use pT weighting

**Performance:**
- CNN on jet images outperformed BDTs trained on 15 expert variables
- This was the "existence proof" that the approach works

**Limitation:** Jets are SPARSE - most pixels are zero. Dense CNNs waste computation. This led to point cloud / graph approaches.

**Important physics note:** 
- Preprocessing removes exact translation/rotation invariance
- But the CNN still needs to be deep enough to learn the physics
-->

---
zoom: 0.8
---

# Beyond Jets: Other HEP & Astro Applications

<div class="grid grid-cols-[1fr_1fr] gap-5">
<div>

### Neutrino detectors (LArTPC)
* Liquid Argon TPC produces **wire-time** readout
* Each wire plane = a 2D image: time × wire number
* MicroBooNE, SBND, DUNE use CNNs for:
  * Vertex identification
  * Track vs. shower classification
  * Neutrino flavour tagging
  * MicroBooNE CNNs: [arXiv:2010.08653](https://arxiv.org/abs/2010.08653)

<br>

### IceCube Neutrino Observatory
* Photo-sensors (DOMs) on strings → 3D sparse grid
* 2D projection → CNN input for track/cascade classification
* CNN-based direction and energy reconstruction
* [arXiv:2209.03042](https://arxiv.org/abs/2209.03042)

</div>
<div>

### Astrophysics
* **Galaxy morphology** (Galaxy Zoo): CNN classifies  
  spiral / elliptical / irregular with human-level accuracy
* **Gravitational wave detection**:  
  CNN on the **spectrogram** (time–frequency image)  
  of LIGO strain data — millisecond-latency classification
* **Strong gravitational lensing**: CNN finds  
  Einstein rings in telescope images
* **Transient classification**: classify  
  light curves with 1D CNNs (ZTF, Rubin LSST)
* **Cosmic ray air showers**: Auger uses CNN  
  on surface detector hits for composition

### Common thread
* All of these map detector output onto<br> a **(quasi-)regular grid**
* The grid structure enables weight sharing
* CNNs exploit spatial/temporal correlations in the data

</div>
</div>

<!--
**Presenter Notes:**

**LArTPC (for HEP audience, especially neutrino people):**
- The wire readout naturally gives a 2D image
- Each of the 3 wire planes gives a different projection
- MicroBooNE pioneered this; DUNE will scale it massively
- The challenge: very long tracks, sparse hits, complex interactions

**IceCube:**
- 5160 DOMs form an irregular 3D grid
- Closest to a 3D CNN problem
- Typical approach: project to 2D or use graph networks
- But CNN-based methods gave breakthrough results for fast reconstruction

**Gravitational waves:**
- The spectrogram is literally an image
- CNN sees a "chirp" pattern in time-frequency plane
- Can discriminate GW signals from non-Gaussian glitches
- Works alongside matched filtering

**Rubin/ZTF:**
- 1D CNN on time series: the "temporal" dimension replaces "space"
- The same locality principle: nearby time steps are correlated
-->

---
zoom: 0.82
---

# Key Differences from Computer Vision

<div class="grid grid-cols-[1fr_1fr] gap-5">
<div>

### What's different in HEP

#### Symmetries you can exploit
* $\phi$: **exact** periodicity ($\phi \equiv \phi + 2\pi$) — use circular convolutions or augment!
* $\eta \leftrightarrow -\eta$: forward–backward symmetry in symmetric collisions (pp at LHC)
* Azimuthal rotation: physical symmetry → augment training data by rotating in $\phi$
* Boost along $z$: shifts $\eta$ → augment with $\eta$ translations

#### Channels $\neq$ RGB
* Channels represent **physics observables**, not colours
* Example: jet image channels can be:  
  $p_T^\text{charged}$, $p_T^\text{neutral EM}$, $p_T^\text{neutral had}$, hit multiplicity
* Pre-normalise each channel independently

#### Sparsity
* Jet images are $\gtrsim 95\%$ zeros
* Dense convolutions are wasteful
* Sparse convolutions or point-cloud approaches are better in most regimes

</div>
<div>

### Simulation-to-Real Gap

The most critical HEP-specific challenge:

* CNN trained on MC simulation
* Applied to real collision data
* **Systematic uncertainty** if MC shower model is wrong
* Approaches:
  * Domain adaptation
  * Data-driven uncertainty reweighting
  * Decorrelation (DisCo, PIVOT, etc.)

<br>

### Interpretability
* CNNs are less interpretable than BDTs
* Saliency maps, Grad-CAM: which pixels matter?
* For physics: does the CNN re-discover known variables?

<br>

### Data volume vs. labelled samples
* LHC: abundant *unlabelled* data
* Labelled MC can be generated but has its own biases
* → Interest in **self-supervised** and **weakly-supervised** CNNs

</div>
</div>

<!--
**Presenter Notes:**

**This slide is crucial for the HEP audience — they need to think beyond "just apply a CNN".**

**Symmetries — practical advice:**
- Always augment with phi rotation: it's FREE performance
- eta flip is PP symmetric but only for CC/NC processes; check before using
- DON'T assume phi-periodicity will emerge by itself — help the network

**Sim-to-Real gap:**
- This is THE dominant systematic for DNN-based analyses
- Jet images are more affected than simple variables because the CNN uses all pixels
- DisCo / PIVOT are techniques to decorrelate the CNN score from nuisance parameters
- Some experiments use data-driven training (weakly supervised)

**Interpretability:**
- Grad-CAM shows which pixels the CNN attends to → can extract physics insight
- Several papers showed CNNs re-discovered $N$-subjettiness, angularities, etc.
- This builds trust but also shows that CNNs are not "magic"

**Self-supervised:**
- CWoLa (Classification Without Labels) is widely used in HEP
- Use sidebands as proxy labels → unsupervised anomaly detection
-->

---
zoom: 0.9
---

# Practical Insights for HEP Practitioners

<div class="grid grid-cols-[1fr_1fr] gap-5">
<div>

### Data preprocessing
1. **Centre & rotate** the object of interest (jet, shower) to canonical frame — encodes known symmetry
2. **Z-score normalise** each channel separately
3. **Log-scale** energy deposits: physics spans many decades
   $$I_{ij} \leftarrow \log(1 + E_{ij} / E_\text{ref})$$
4. For sparse data: choose **padding = 'same'** carefully — zero-padding implies zero energy, which is physical

### Architecture tips for HEP
* **Small kernels** ($3\times 3$) + **BatchNorm** + **ReLU** usually win
* **Global Average Pooling** instead of Flatten: more robust to input size changes, fewer parameters
* **Residual connections** (ResNet-style) if network is deeper than 10 layers
* For 1D signals (waveforms, spectra): use **1D CNN** with causal or symmetric padding

</div>
<div>

### Transfer learning — does it work in HEP?

* ImageNet pre-trained weights: *sometimes* useful even for non-RGB inputs
  * First layer features (edges, gradients) transfer reasonably
  * Deep layers are too image-specific
  * Fine-tune with HEP data after loading ImageNet weights
* **Better approach**: pre-train on large MC sample, fine-tune on data
* **SimCLR / MAE** self-supervised pre-training on unlabelled data is emerging as best practice

### Benchmark: how much does the CNN beat BDT?

| Task | BDT AUC | CNN AUC |
|------|---------|---------|
| q/g tagging | 0.78 | 0.87 |
| Top tagging | 0.93 | 0.98 |
| $H\to\gamma\gamma$ vs QCD | 0.82 | 0.90 |

*AUC values indicative; depend on working point and preprocessing.*

</div>
</div>

<!--
**Presenter Notes:**

**Preprocessing advice for physicists:**

1. **Canonical frame**: Without centering/rotating, the CNN has to learn translation/rotation invariance from data. You KNOW physics is symmetric → encode it as preprocessing. This reduces the effective complexity of the learning problem.

2. **Log-scale**: Calorimeter energies span O(100 MeV) to O(100 GeV). After log, the CNN weights don't need to handle this dynamic range. Essential for calorimeter imaging.

3. **Zero-padding meaning**: In images, padding with zero means "no edge effect". In physics, zero means "no energy deposited" — this is often the correct interpretation, so 'same' padding makes physical sense.

**Transfer learning:**
- I've seen papers claiming ImageNet pre-training helps for jet images
- Physics papers: the benefit is small but real for small HEP datasets
- The practical recommendation: pre-train on large simulation first, then fine-tune

**Performance table:**
- These numbers should motivate using CNNs
- But also note: the gap shrinks with more hand-crafted variables added to the BDT
- The real advantage of CNN is reduced human effort in feature engineering

**For the audience:** Tell them the "standard" in their subfield matters — check the Living Review!
-->

---
zoom: 0.9
---

# Summary: CNNs in Your Research

<div class="grid grid-cols-[1fr_1fr] gap-6">
<div>

### What we covered today

1. **Convolution** = local pattern detection + weight sharing
2. **Pooling** = downsampling + translation invariance
3. **CNN architectures** from LeNet to ResNet
4. **HEP applications**: jets, calorimeters, neutrinos, astrophysics
5. **Key differences** from CV: symmetries, sparsity, sim–real gap

<br>

### CNNs are a stepping stone
* Still heavily used in **calorimeter simulation**, **image-based analyses**
* Being replaced by **Graph NNs** (point clouds) and **Transformers** for jet tagging
* 1D CNNs remain state-of-the-art for **waveform** and **time-series** inputs

</div>
<div>

### Recommended reading

* de Oliveira et al. — *Jet-images; deep learning edition*  
  [arXiv:1511.05190](https://arxiv.org/abs/1511.05190)
* Kasieczka et al. — *Top tagging benchmark*  
  [arXiv:1902.09914](https://arxiv.org/abs/1902.09914)
* Paganini et al. — *CaloGAN*  
  [arXiv:1712.10321](https://arxiv.org/abs/1712.10321)
* Radovic et al. — *Machine learning at the energy frontier*  
  [Nature 560 (2018) 41](https://www.nature.com/articles/s41586-018-0361-2)
* Living Review of ML for Particle Physics  
  [arXiv:2102.02770](https://arxiv.org/abs/2102.02770)

<br>

### Next lecture
* **Lecture 6**: Recurrent Networks & Sequences  
  (particle trajectories, time series, trigger algorithms)

</div>
</div>

<!--
**Presenter Notes:**

**Closing remarks:**

1. CNNs are the direct application of what was covered in the first half today
2. The key insight: if your data has spatial/temporal structure → CNN is the natural choice
3. In HEP, the "image" metaphor is surprisingly powerful and led to a paradigm shift

**For students who will do ML in their thesis:**
- Start with a proven architecture (ResNet, simple CNN) before inventing something new
- Preprocessing is often worth more than architectural tricks
- Always compare to a BDT baseline on hand-crafted variables
- Understand your systematic uncertainties — CNN does not make them go away

**Nature review (2018) is important:** It represents the community's acknowledgment that ML is mainstream in HEP. Good to cite for introduction to any HEP+ML paper.

**Next lecture teaser:** RNNs for sequences — particle trajectories in the tracker, time-series from calorimeters, trigger algorithms.
-->
