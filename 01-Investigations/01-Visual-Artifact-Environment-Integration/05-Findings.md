# 05 — Findings

The visual relationship initially observed in the original artifact was also examined under conditions in which its appearance, alpha distribution, generative origin and presentation environment could be distinguished. The following findings concern what was observed in those conditions, what remained unchanged when the files were transferred, and how closely the recorded appearance agreed with the two compositing models described in [Section 04 — Methodology](04-Methodology.md).

## 01 — Properties of the Original Artifact

The original artifact was a 1536 × 1024 RGBA PNG containing 1,572,864 pixel positions. Its transparency was not confined to the area surrounding the plate. **No pixel in the image was fully opaque.** The center pixel had an alpha value of 16 out of 255, corresponding to approximately 6.27% opacity.

<p align="center">
  <img src="_resources/findings/03-alpha-distribution.png" alt="Grayscale alpha map and distribution of transparent, partially transparent and opaque pixels" width="100%">
</p>
<p align="center"><sub>Figure 03 — Alpha channel of the original artifact and distribution of pixel opacity. The grayscale map is derived directly from the preserved PNG; percentages are rounded to two decimal places.</sub></p>

The two files preserved from the initial observations differed in their binary representation and stored RGB values. Nevertheless, their complete alpha maps were identical, as were their RGB values after quantization in the eight-bit premultiplied representation used in this investigation.

The original Dot PNG also contained a C2PA manifest, whereas the corresponding file preserved from the conventional ChatGPT environment did not. Local examination verified the manifest's content binding, all three assertion hashes, the claim signature and the timestamp binding and signature against the available embedded material. External trust-chain anchoring, revocation status and full C2PA conformance were not established. These checks therefore support the documented provenance within their verified scope, rather than establishing the generator instructions or the intention underlying the transparency.

## 02 — Experimental Controls

The four stimuli made it possible to examine transparency independently of the original artifact's visual character. The differences between A, B and C are particularly informative: all three retained the same decoded source RGB values, while the alpha values within the original nonzero support mask were preserved, made opaque or made uniform, respectively. D was constructed independently by code.

<p align="center">
  <img src="_resources/findings/04-stimuli.png" alt="Four controlled stimuli A to D presented over the same neutral matte" width="100%">
</p>
<p align="center"><sub>Figure 04 — The four actual stimuli on a common neutral matte, at equal display scale and with their full image geometry retained. This figure illustrates the stimulus properties; it is not a screenshot of the experimental interface.</sub></p>

The controlled desktop trials produced the following observations:

| Stimulus | Trial | Observed relationship with the conversational backdrop |
|:---|:---:|:---|
| A — Original | 004 | Present through the translucent structure |
| B — Opaque | 002 | Absent within the opaque support region |
| C — Uniform alpha | 003 | Present within the partially transparent region |
| D — Synthetic | 001 | Present through the transparent and partially transparent columns |

<p align="center">
  <img src="_resources/findings/05-desktop-controls.png" alt="Cropped screenshots of the four actual desktop web trials, showing the original, opaque, uniform-alpha and synthetic stimuli" width="100%">
</p>
<p align="center"><sub>Figure 05 — The four stimuli in the conventional desktop web image editor. Equal-sized editorial crops of the recorded captures; native zoom levels are identified individually. The displayed backdrops were not held pixel-identical across trials.</sub></p>

In B, the absence of integration applies specifically to the opaque interior, not to the entire canvas. Fully transparent areas outside the support mask could still reveal the backdrop. In C, visible variations within the partially transparent region were consistent with contributions from the underlying interface.

The synthetic grid D also exhibited the relationship before the attachment was sent. **The display behavior was therefore not restricted to an AI-generated visual artifact, nor did it require a subsequent conversational response to the attachment in the observed condition.** This establishes a distinction between the creative origin of the founding observation and the conditions enabling its visual presentation.

## 03 — Interface-dependent Integration

The synthetic control was subsequently examined in additional presentation environments within the same ChatGPT system. The contrast was not merely between different images, but between the presentation of the same stimulus under different interface conditions.

<p align="center">
  <img src="_resources/findings/06-desktop-contexts.png" alt="Synthetic control D in the conventional and Dot desktop web editors" width="100%">
</p>
<p align="center"><sub>Figure 06 — Pre-send presentation of D in the conventional and agentic desktop web contexts. Both reveal conversational backdrop elements through the synthetic grid. Equal-sized crops preserve the recorded appearance; zoom levels differ.</sub></p>

| Presentation environment | Trial | Conversational integration |
|:---|:---:|:---|
| Conventional desktop web | 001 | Present |
| Dot desktop web | 005 | Present |
| Native Android application | 006 | Absent |
| Mobile web browser | 007 | Present |

The distinction became particularly visible when the Android application and the mobile browser were examined on the same device. In the application, the synthetic image was presented against black, both before and after sending. In the mobile browser, the conversational environment remained perceptible through the transparent and partially transparent columns.

<p align="center">
  <img src="_resources/findings/07-mobile-surfaces.png" alt="The same synthetic control D displayed against black in the native Android application and against conversation elements in the mobile browser" width="100%">
</p>
<p align="center"><sub>Figure 07 — Contrasting presentation surfaces on the same mobile device. The two panels retain equal crop dimensions but different native image scales; the mobile web pre-send state is inferred from the recorded sequence and controls.</sub></p>

The black presentation in the Android application did not imply the absence of transparency. Its displayed colors followed the opacity levels of the grid, as examined quantitatively in Section 05 of this document. What was absent was the visual participation of the conversational backdrop.

**The observed relationship was contingent on the presentation environment, even when the stimulus was held constant.** These comparisons do not isolate a particular internal renderer or establish behavior across untested surfaces.

## 04 — Artifact Integrity Across Transfers

The four files recovered from the conventional desktop web trials were compared with their respective inputs, as described in [Section 04 — Methodology](04-Methodology.md). Across the four image pairs, 6,291,456 pixel positions were examined.

| Stimulus | Byte-identical file | Identical alpha map | Identical quantized premultiplied RGB |
|:---|:---:|:---:|:---:|
| A | No | Yes | Yes |
| B | No | Yes | Yes |
| C | No | Yes | Yes |
| D | Yes | Yes | Yes |

No divergence was found in the alpha maps or in the quantized eight-bit premultiplied RGB channels of any pair. B retained exact RGB values throughout its opaque region. In C, the maximum difference in stored RGB values within the nonzero alpha mask was one intensity level per channel.

The returned A file reproduced the SHA-256 hash of the corresponding file preserved from the initial conventional ChatGPT observation, including the absence of the original C2PA manifest. D, in contrast, retained its complete binary representation, both in the desktop web return and in the separately examined mobile browser return.

The observed transformations are thus distinguishable from changes in the alpha map. Binary identity was not a necessary condition for preservation of the particular premultiplied representation examined here. Neither the stage at which the transformations occurred nor the criterion determining which files were transformed was identified.

## 05 — Quantitative Compositing Results

The two observational models introduced in [Section 04 — Methodology](04-Methodology.md) were compared against recorded regions from Trial 005 and Trial 006. M1 represents blending directly in encoded RGB values; M2 performs blending in linear sRGB before re-encoding.

<p align="center">
  <img src="_resources/findings/08-model-comparison.png" alt="Mean absolute error comparison between encoded RGB and linear sRGB compositing models in Dot desktop web and native Android samples" width="100%">
</p>
<p align="center"><sub>Figure 08 — Mean absolute error for the two models, in eight-bit RGB intensity levels. The plotted values are rounded to two decimal places. Sample counts describe channel residuals, not independent experimental replications.</sub></p>

| Environment | Model | Channel residuals | MAE | RMSE | P95 absolute | Maximum absolute |
|:---|:---|---:|---:|---:|---:|---:|
| Dot desktop web | M1 | 18 | 0.679 | 0.770 | 1.467 | 1.523 |
| Dot desktop web | M2 | 18 | 13.576 | 17.044 | 30.702 | 32.287 |
| Native Android | M1 | 6,000 | 0.000 | 0.000 | 0.000 | 0.000 |
| Native Android | M2 | 6,000 | 18.400 | 27.123 | 54.000 | 64.000 |

<sub>Table values are expressed in RGB intensity levels (0–255), rounded to three decimal places. MAE = mean absolute error; RMSE = root mean squared error; P95 absolute = 95th percentile of absolute residuals.</sub>

M1 produced substantially smaller errors than M2 in both analyzed conditions. In the native Android windows, the encoded RGB predictions matched all 6,000 sampled channel values exactly. In the Dot desktop web regions, agreement remained close under approximate spatial registration of a nonuniform effective backdrop. The mobile web trial was not included in this paired residual analysis because an equivalent backdrop measurement was unavailable.

The attempted prospective acquisition did not meet its geometric quality requirements and remains inconclusive. These numerical results are therefore retrospective, rather than outcomes of that confirmatory protocol.

---

### Convergence of the Findings

The same transparency that allowed the conversational environment to become part of the artifact's visual appearance in one presentation surface did not produce the same relationship in another. Yet the underlying opacity-dependent behavior remained observable.

The preservation of the alpha maps across file transfers, the contrasting behavior of the experimental controls, and the agreement with conventional compositing in the sampled regions converge on a fundamental distinction:

**Transparency is a property of the artifact. Visual integration is a relationship between the artifact and its environment.**

The former can be preserved independently of the latter. What the artifact contains, therefore, does not fully determine what becomes visible through it.

It is this distinction that connects the original observation to the experimental findings and provides the foundation for the discussion that follows.
