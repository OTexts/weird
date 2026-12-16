# Image chapter rewrite

## Progress

**1. Problem framing**

- [x] Distinguish semantic from low-level anomalies
- [x] Distinguish clean from contaminated training data
- [x] Show that pixel PCA is not shift-invariant

**2. Pretrained embeddings**

- [x] DINOv2 embeddings with Mahalanobis and kNN distances
- [x] Mention standard descriptors, PaDiM and PatchCore
- [x] Surprisals applied to the embeddings
- [x] Move the cached embeddings from `rds/` to **weird** (`fetch_fashion_dinov2()`)
- [ ] Decide whether to replace the seven hand-crafted features with standard descriptors

**3. Defect localisation (VisA chewing gum)**

- [x] Check that CC BY-NC-SA is compatible with **weird**: MVTec AD is non-commercial only, so used VisA (CC BY 4.0) via `fetch_chewing_gum()`
- [x] Residual maps, with thresholds allowing for spatial correlation

**4. Video**

- [x] Say what the anomaly is (the abandoned bag, not the people)
- [x] Low-rank + sparse decomposition (principal component pursuit)
- [x] Abandoned-object rule, using a background estimated from past frames only
- [x] Mention per-pixel mixture models (Stauffer & Grimson)
- [ ] Demonstrate per-pixel mixtures with surprisals (optional)
- [ ] Adaptive online background (running median or exponentially weighted)
- [ ] Evaluate against the CDnet masks (needs the masks added to **weird**)

**5. Comparisons**

- [x] Repeated plantings with AUROC and average precision (200 plantings, cached in `rds/fashion_plantings.rds`)
- [x] `surprisals_prob()` thresholds instead of the top 20 (still used as the cut-off in the shifted embeddings figure)
- [x] Probabilistic PCA link between score and orthogonal distances
- [x] Drop GLOSH (same results as kNN) and use k = 20, as in the distance chapter

**6. Prose**

- [x] Remove the commentary on single-planting results
- [x] Trim the remaining image-by-image commentary (outlier maps)
- [x] Read the whole chapter through for flow

## Original review

1. Fix the problem framing Find anomalies inside an image, not just anomalous images.
   The introduction promises defect inspection and radiology, where the job is to find the scratch on an otherwise normal part, or the lesion on an otherwise normal scan.
   The Fashion-MNIST section only does whole-image detection, and planting other classes is "semantic novelty detection".
   That is a machine-learning benchmark convention, not a typical real task.
   A vision reader notices this straight away.
   At minimum, name the distinction: semantic anomalies (wrong kind of object) versus low-level anomalies (defects, texture flaws).
   Better, add an example where you localise an anomaly within an image (see 3).
   Distinguish clean training data from contaminated data.
   Fashion-MNIST has 6000 training sneakers.
   The usual image setting is to fit on clean normal images and score new ones.
   You fit on the contaminated test set, which is a legitimate setting but a different one, and the chapter doesn't say so.
   Say what pixel vectors cost you.
   Flattening an image discards the spatial structure, and PCA on pixels isn't shift-invariant: a sneaker moved two pixels to the left looks anomalous.
   Fashion-MNIST is pre-centred, which hides this.
   One paragraph, ideally with a small demonstration (shift some sneakers and watch their orthogonal distances jump), plus a mention of registration/alignment as preprocessing, would show you know the issue.
2. Show how image anomaly detection is done now This is the biggest gap, and it plays to the book's strengths.
   The leading industrial methods are your multivariate methods applied to features from a pretrained network:

Rippel et al. (2020): Mahalanobis distance on ImageNet-pretrained CNN features.
PaDiM (Defard et al., 2021): a Gaussian fitted to features at each patch location, scored by Mahalanobis distance, which gives a pixel-level anomaly map.
PatchCore (Roth et al., 2022): kNN distance to a memory bank of normal patch features.
So the statistical step on top of deep features is ch. 6–7 material.
At the moment the chapter mentions this in one paragraph (imagevideo.qmd:686) and stops there.
The text chapter already sets the precedent: it runs a pretrained model via reticulate + transformers (text.qmd:738).
You could do the same with a pretrained vision model (a ResNet, or DINOv2), applying kNN, Mahalanobis and surprisals to the embeddings.
To spare readers the install, cache the embeddings in weird.
I expect this to beat both your PCA and your hand-crafted features on the subtle cases (ankle boot 23, the flat sandals), which would make a better story than the current horse race.

The hand-crafted features (darkness, aspect, …) also read as improvised.
If you keep that section, use standard image descriptors: texture features (Haralick/GLCM, local binary patterns), gradient features (HOG), or wavelet energies.
imager covers most of this in R.

3. Add a defect-localisation example MVTec AD is the standard benchmark: normal training images, test images with defects, and pixel-level ground-truth masks.
   Its licence is CC BY-NC-SA, so you'd probably need a fetch\_\*() function (as with PETS2006) rather than bundling it.
   Please check whether that is compatible with the package licence before committing to it.
   With one category (e.g. carpet or bottle), you can show:

the residual map from a PCA reconstruction, or a patch-level Mahalanobis map; a statistician's take on thresholding the map: per-pixel thresholds ignore multiple testing and spatial correlation.
Smoothing, cluster-size thresholds, scan statistics or random field theory (Worsley's fMRI work) are things a statistician can contribute that most vision papers handle crudely.
This would turn your background into an asset. 4.
Modernise the video section The temporal median background is the most basic method in the field, and a video reviewer will notice the omissions:

Robust PCA as low-rank + sparse (Candès, Li, Ma & Wright, 2011, principal component pursuit).
This is the statistical treatment of surveillance-video background subtraction, and its standard demonstration uses this kind of footage.
Mentioning ROBPCA and calling it "robust PCA" without PCP will look like you don't know the literature.
The CRAN package rpca implements PCP.
The video becomes L (background) + S (people and bag), which is a lovely figure.
Per-pixel mixture models (Stauffer & Grimson, 1999).
Each pixel is a time series with a mixture distribution, so surprisals fit naturally and match the book's probabilistic theme.
Online methods.
The median over all frames uses future frames, so it can't run live.
A running median or exponentially weighted background ties in with the monitoring ideas in the time-series chapter.
Be clear about what the anomaly is.
In surveillance, people walking past are normal.
What you detect with orthogonal distance is change, not anomaly.
The PETS2006 anomaly is the abandoned bag: foreground that stays still for a long time.
A simple rule, "pixels that have been foreground for more than T seconds", is the classic dual-background idea and frames the analysis correctly.
Use the ground truth.
CDnet provides per-frame foreground masks, so you can report precision, recall and F-measure rather than describing frames by eye. 5.
Make the comparisons statistically sound "How many of 10 planted images are in the top 20" from a single planting can't tell 4 apart from 7.
Repeat the planting many times and report AUROC or average precision distributions.
A statistician reviewer would also flag this.
Use the book's own thresholds (surprisals_prob() with the GPD approximation, as in highdim) instead of an arbitrary top-20 cut-off.
Link to probabilistic PCA: under PPCA, the log density is a score Mahalanobis term plus RSS/σ², so score distance and orthogonal distance combine into one surprisal.
That ties the chapter back to the book's theme.
The k = 10 justification (imagevideo.qmd:293-294) reads as tuning to avoid a failure.
Either explain it on its merits or drop GLOSH from the features comparison. 6.
Prose Much of the text explains individual images (image 26 is like X, image 27 has thin straps, …).
Inside a single unreplicated experiment, that reads like an experiment log rather than general lessons.
Once item 5 is done, most of it can go.

Suggested structure Introduction: whole-image vs within-image anomalies; semantic vs low-level; clean vs contaminated training data Images as vectors: PCA, PPCA surprisals, Fashion-MNIST (trimmed, with repeated plantings and AUROC); the shift-invariance caveat Features: standard descriptors, then pretrained embeddings with kNN/Mahalanobis Localising anomalies: patch-level scores and residual maps, thresholding with spatial correlation (MVTec AD) Video: low-rank + sparse decomposition, per-pixel models, online backgrounds, the abandoned-object rule, evaluation against CDnet masks Given your own point about experience, I'd also ask someone from computer vision or industrial inspection to read the revised draft.
The main risk is not technical errors but missing the field's standard reference points, and an insider spots those in minutes.

If you want to start somewhere, items 2 and 4 (pretrained embeddings and low-rank + sparse on PETS2006) do the most to answer the reviewer for the least restructuring.
I can prototype either one.
