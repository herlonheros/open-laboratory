# 03 — Background

Not everything that constitutes the visual appearance of an artifact is necessarily contained within the artifact itself. In the presence of transparency, elements of the surrounding environment may participate in the image as it is perceived. **The distinction between what an artifact contains and what it reveals** provides a starting point for understanding this relationship.

## 01 — Transparency and Alpha Compositing

The distinction begins at the level of representation. In an RGBA PNG, color samples describe the foreground, while the alpha channel determines its degree of opacity. The PNG specification stores color samples independently of alpha. In an eight-bit representation, an alpha value of zero denotes complete transparency, 255 denotes complete opacity, and intermediate values permit contributions from both the foreground and its backdrop. [[1]](https://www.w3.org/TR/2025/REC-png-3-20250624/)

Porter and Duff (1984) established the algebraic foundations for composing digital image elements with alpha. [[2]](https://doi.org/10.1145/800031.808606) The source-over operation, subsequently formalized in the W3C compositing specification, allows the color of an opaque backdrop to contribute to the output according to the complement of the foreground alpha. For ordinary source-over compositing with an opaque backdrop, this relationship can be expressed as: [[3]](https://www.w3.org/TR/2024/CRD-compositing-1-20240321/)

<br>

$$
C = \alpha F + (1 - \alpha)B \qquad\text{(1)}
$$

<br>

Here, $F$ denotes the foreground color, $B$ the backdrop color, $C$ the composite color, and $\alpha$ the foreground opacity normalized to the interval from zero to one. The expression assumes a specified common color representation and ordinary source-over blending; it does not identify the color space or rendering pipeline employed by any particular application.

A change in $B$ can therefore produce a change in $C$ without a change in $F$ or $\alpha$. In this sense, **the portability of transparency is not equivalent to the portability of visual appearance**. An artifact may retain its capacity to reveal a background while the visual composition in which it participates changes from one environment to another.

This distinction also limits the interpretation of a translucent, glass-like appearance. Alpha compositing does not itself establish optical refraction, spatial distortion, or the filtering of a backdrop. The latter is a separate rendering operation, described, for example, in the CSS Filter Effects Level 2 draft. [[4]](https://drafts.csswg.org/filter-effects-2/) The fact that underlying content appears blurred is not sufficient to identify how that blur was produced.

## 02 — Transparency in Interface Design

Although these relationships have an established mathematical basis, their significance is not exclusively mathematical. Once the backdrop is an interface rather than a neutral canvas, the elements made visible through a foreground may themselves carry information relevant to the user's activity.

Bier et al. (1993) explored this relationship through Toolglass and Magic Lenses. Their transparent sheet accommodated movable interaction tools and filters that operated in relation to the application objects beneath them. The background was not merely a surface against which a tool happened to be drawn; the relationship between the two was central to the deliberately designed interaction technique. [[5]](https://www.billbuxton.com/tgml93.html)

Harrison et al. (1995) examined the attentional implications of transparent layered interfaces. [[6]](https://www.billbuxton.com/transparency.html) Cox et al. (1998), in an exploratory study involving eight participants, subsequently investigated a transparent overview superimposed on a workspace viewport. Participants could use information across the two layers, but also occasionally confused objects belonging to different layers. [[7]](https://www.cs.usask.ca/faculty/gutwin/1998/98-Transparency.CHI/report97-609-11.html) Visibility across layers, therefore, does not imply that their contents are necessarily perceived or interpreted as distinct.

Related possibilities also exist in contemporary software outside conversational AI. PureRef, for instance, documents floating image overlays and optional input pass-through. [[8]](https://www.pureref.com/handbook/features/) The latter illustrates a distinction that becomes particularly important when considering possible extensions of visual integration: **being able to perceive what lies behind an artifact does not imply being able to interact with it through the artifact**.

These antecedents establish a design space in which visually related layers can remain functionally distinct. They also establish why transparency alone is an insufficient basis for identifying a new interaction technique.

## 03 — Generative Visual Artifacts

A further dimension enters this relationship when the foreground is not a predetermined interface element or an externally prepared image, but a visual artifact produced during an interaction with a generative system.

Zhang and Agrawala's LayerDiffuse (2024) demonstrates the generation of transparent imagery through a latent representation of transparency, including the production of multiple layers. Its distinction from approaches that extract a matte after image generation is significant: transparency can be incorporated into the generative process itself. [[9]](https://arxiv.org/html/2402.17113v4) The authors also identify a tension between producing independently reusable transparent elements and achieving a visually coherent composite with a particular background; ordinary alpha blending cannot reproduce effects such as light deformation or cast shadows by itself.

This distinction is relevant to the present inquiry because the generation of an artifact and the environment in which it is subsequently presented need not be treated as the same operation. A generative system can produce an asset whose visual relationship with a later backdrop is determined by the conditions of its display. ChatGPT's product documentation establishes support for transparent image backgrounds and image editing, but does not establish how the specific alpha values of an individual artifact were produced or how every native viewer composes them. [[10]](https://help.openai.com/en/articles/11084440-images-in-chatgpt)

It is equally important to distinguish **a generatively produced visual artifact from a generative user interface**. The former concerns the origin of the object; the latter concerns the generation or adaptation of the interface through which interaction takes place. Contemporary HCI work situates generative UI alongside earlier traditions of adaptive and malleable interfaces. [[11]](https://www.microsoft.com/en-us/research/publication/what-does-generative-ui-mean-for-hci-practice/) A generated artifact can participate visually in an existing interface without that interface itself being generatively constructed.

What becomes available through the combination of these capabilities, however, is not necessarily exhausted by their individual descriptions. It is here that the question of discovery through use begins to acquire particular relevance.

## 04 — Artifact–Interface Relationships

There is a distinction between **the possibilities a system makes available and the possibilities that have become apparent** to the person using it. Gaver's (1991) account of technological affordances addresses this difference by distinguishing possibilities for action from the perceptual information through which they become recognizable. His concept of sequential affordances further describes how acting on an available possibility can reveal information about subsequent possibilities. [[12]](https://perso.lisn.upsaclay.fr/mbl/Stanford/CS477/papers/Gaver-CHI1991.pdf)

Norman (1999) likewise differentiates actual from perceived affordances and emphasizes the importance of conventions in graphical interfaces. [[13]](https://perso.lisn.upsaclay.fr/mbl/ENS/DEA-IHM/papers/Norman-Affordances.pdf) Within the present investigation, this distinction prevents an observable visual relationship from being mistaken for an independently established capacity to act on the underlying interface. Perception may initiate an inquiry into what can be done; it cannot, on its own, establish the outcome of that inquiry.

The question then extends from discovery to the ways in which technology becomes incorporated into practice. Dourish (2003) approaches appropriation as the adoption and adaptation of interactive technologies in the context of actual working practices. He also emphasizes the importance of making the consequences of actions intelligible to users. [[14]](https://www.dourish.com/publications/2002/jcscw-appropriation.pdf) Dix (2007) considers how design might accommodate uses that cannot be fully anticipated at the time of its conception. [[15]](https://alandix.com/academic/papers/HCI2007-appropriation/) Neither account requires a newly perceived possibility to originate in a newly implemented mechanism.

The relevance of these perspectives lies in the relationship between **what is available, what becomes perceptible, and what can subsequently be explored**. They provide a basis for investigating a discovery made through creative use without presupposing whether its enabling conditions were intentionally designed for that purpose. They do not establish that a single observation constitutes sustained appropriation, or that the experience is shared by other users.

### Positioning the Inquiry

The literature considered here establishes the technical foundations of transparent imagery, precedents for layered and see-through interfaces, and methods for the generation of transparent visual assets. It also provides conceptual approaches to the discovery and appropriation of technological possibilities. Within the reviewed material, no source was identified that documents the same complete creative-to-display sequence in a native conversational environment. This is a bounded observation concerning the sources reviewed, not an assertion of historical priority.

The present inquiry is situated at the intersection of these bodies of work. Its object is not transparency in isolation, nor the assumption of an exceptional rendering mechanism, but **the relationship between a generated visual artifact, the conversational environment that presents it, and the person through whose use that relationship becomes apparent**.

The question, therefore, is not solely what an image can reveal through its transparency, but what the encounter between an artifact and its environment can reveal about the possibilities of interaction within that environment.

## Working references

[1] W3C. Portable Network Graphics (PNG) Specification, Third Edition. Recommendation, 24 June 2025. https://www.w3.org/TR/2025/REC-png-3-20250624/

[2] Porter, T., & Duff, T. (1984). Compositing Digital Images. SIGGRAPH ’84, 253–259. https://doi.org/10.1145/800031.808606

[3] W3C. Compositing and Blending Level 1. Candidate Recommendation Draft, 21 March 2024, §9.1.4 (Source Over). https://www.w3.org/TR/2024/CRD-compositing-1-20240321/

[4] CSS Working Group. Filter Effects Module Level 2. Working draft (backdrop filtering). https://drafts.csswg.org/filter-effects-2/

[5] Bier, E. A., Stone, M. C., Pier, K., Buxton, W., & DeRose, T. D. (1993). Toolglass and Magic Lenses: The See-Through Interface. SIGGRAPH ’93, 73–80. https://www.billbuxton.com/tgml93.html

[6] Harrison, B. L., Ishii, H., Vicente, K. J., & Buxton, W. A. S. (1995). Transparent Layered User Interfaces: An Evaluation of a Display Design Space to Enhance Focused and Divided Attention. CHI ’95, 317–324. https://www.billbuxton.com/transparency.html

[7] Cox, D. A., Chugh, J. S., Gutwin, C., & Greenberg, S. (1998). The Usability of Transparent Overview Layers. CHI ’98 Summary Proceedings, 301–302. https://www.cs.usask.ca/faculty/gutwin/1998/98-Transparency.CHI/report97-609-11.html

[8] PureRef. Features Handbook. Overlay mode; Transparent to mouse. Accessed 9 December 2026. https://www.pureref.com/handbook/features/

[9] Zhang, L., & Agrawala, M. (2024). Transparent Image Layer Diffusion using Latent Transparency. ACM Transactions on Graphics, 43(4), Article 100. DOI: 10.1145/3658150. Author version, §§2.4, 4.6, 4.12. https://arxiv.org/html/2402.17113v4

[10] OpenAI. Images in ChatGPT. Help Center, accessed 9 December 2026. https://help.openai.com/en/articles/11084440-images-in-chatgpt

[11] Lindley, S., et al. (2026). What does Generative UI mean for HCI Practice? CHI Extended Abstracts (workshop). https://www.microsoft.com/en-us/research/publication/what-does-generative-ui-mean-for-hci-practice/

[12] Gaver, W. W. (1991). Technology Affordances. CHI ’91, 79–84. DOI: 10.1145/108844.108856. Author manuscript, p. 4. https://perso.lisn.upsaclay.fr/mbl/Stanford/CS477/papers/Gaver-CHI1991.pdf

[13] Norman, D. A. (1999). Affordance, Conventions, and Design. Interactions, 6(3), 38–43. https://perso.lisn.upsaclay.fr/mbl/ENS/DEA-IHM/papers/Norman-Affordances.pdf

[14] Dourish, P. (2003). The Appropriation of Interactive Technologies: Some Lessons from Placeless Documents. Computer Supported Cooperative Work, 12, 465–490. DOI: 10.1023/A:1026149119426. Author manuscript, §§1, 6.2. https://www.dourish.com/publications/2002/jcscw-appropriation.pdf

[15] Dix, A. (2007). Designing for Appropriation. HCI 2007. https://alandix.com/academic/papers/HCI2007-appropriation/
