# Promotions

Models that left this drop box for `geneontology/noctua-models` (production
Noctua). One row per model, in the order the drop-box PRs were opened. The
mechanism is being built up as the SOP settles; each batch records exactly what
was done.

## Batch 2026-09-24 (noctua outage, noctua#1134)

Twelve models. All twelve had been built on the Noctua dev server first, so
the production files are the dev server's native minerva Turtle under the
dev-minted ids, not a conversion of the YAML here: the YAML and the Turtle were
compared at the RDF level (activities, terms, causal edges, molecules,
evidence) before the port. Per model, the only change was one added model-level
`rdfs:comment "Created with GO AI HUB."`; `lego:modelstate` stayed
`development` for this first, test batch (visible in production Noctua, not in
production-state release products). Ids were not re-minted. The batch was
added to `noctua-models` as one commit (`ec35b471`) and re-serialised by the
outage's journal flush (`6518788a`); production Noctua serves each id.

| drop-box id | drop-box PR | noctua-models id | modelstate | title |
|---|---|---|---|---|
| `gcdb-1e1025ab-acce-4716-b393-c1fd0bbcc189` | #7 | `gomodel:6a4e740f00000478` | development | Rod opsin (RHO)-transducin coupling in phototransduction (Gb1/g1 adaptor)_Visual Perception (Human) |
| `gcdb-799a43d9-1b4c-4d34-9133-8224d14df6f7` | #8 | `gomodel:6a4e740f00000858` | development | Example for MF guidelines : Foxo1 regulation of G6pc1 in gluconeogenesis (mouse) |
| `gcdb-29b8acbc-087d-46c9-b5f3-43047161761d` | #10 | `gomodel:6a4e740f00001178` | development | Gbeta1-gamma2 (GNB1-GNG2) activation of GIRK2 (KCNJ6) inwardly rectifying potassium channel (Human) |
| `gcdb-40495a6a-7b39-41f1-bcb5-7f83e3547901` | #11 | `gomodel:6a4e740f00000268` | development | FOXO-CDKN1B signaling (HUMAN) |
| `gcdb-30df8e17-5470-4f62-9891-545b13bbe782` | #12 | `gomodel:6a4e740f00001071` | development | PGC-1a -> HNF4A -> G6PC1 gluconeogenesis triple (RAT) |
| `gcdb-a05168c5-ddec-42d4-8f3a-119b67501d0b` | #13 | `gomodel:6a607ed200000038` | development | FOXO-CDKN1B signaling (MOUSE) v2 |
| `gcdb-37f68fe9-33d5-458c-8f97-55eeeb8c320e` | #15 | `gomodel:6a607ed200000208` | development | Cone opsin(OPN1MW)-transducin coupling (Gb3/Gg8 adaptor)_Visual Perception (Human) |
| `gcdb-4052a312-61bb-4e6f-b3fb-dd2d937f136f` | #18 | `gomodel:6a6ba88c00001743` | development | IL-36 signaling in dendritic cell & T cell activation (Mouse) |
| `gcdb-752afd3e-c31e-496a-b8ab-d7dd94069c2b` | #18 | `gomodel:6a6ba88c00002503` | development | Interleukin-36 alpha (IL36A) receptor signaling via IL1RL2-IL1RAP (Human) |
| `gcdb-c6cd4329-d723-4a7f-82a5-a86345b8f02b` | #18 | `gomodel:6a6ba88c00002431` | development | Interleukin-36 gamma (IL36G) receptor signaling via IL1RL2-IL1RAP (Human) |
| `gcdb-eb5fcf46-8451-464c-9731-c3d87868b9ea` | #18 | `gomodel:6a6ba88c00001637` | development | Interleukin-36 signaling in neutrophils (Mouse) |
| `gcdb-9ac3a991-0960-44b7-b2a5-53134c0a56bb` | #22 | `gomodel:6a6ba88c00000472` | development | mGluR6-G(o)(GNAO1/GNB3/GNG13)-TRPM1 ON bipolar cascade_Visual Perception (Human) |

Removed from `models/` here by the batch's removal PR. Later removal from production, if ever,
is an exact-path `git rm` in `noctua-models` (the flush rewrote the files, so
a revert of `ec35b471` conflicts).

## Batch 2026-10-08 (noctua outage, noctua#1136)

Sixteen models, the first batch under the YAML + TTL pair convention
(go-cam-drop-box#25): the TTL in each submission is what was promoted, under
its dev-minted id, with no change to the file. `lego:modelstate` is
`development` for all sixteen. Preflight on the batch: SHA256SUMS verified, no
id collision with `noctua-models`, import + dump clean on the outage's
minerva-cli, `noctua-models` QC battery 0 rows. Added to `noctua-models` as one
commit (`591f99ae`) and re-serialised by the outage's journal flush
(`9619f04a`); production Noctua serves each id (`state=development`). Five of
the sixteen are the legacy recoveries listed below.

| drop-box PR | noctua-models id | modelstate | title |
|---|---|---|---|
| #31 | `gomodel:6ab067da00001730` | development | Endocytosis in IAV entry via TRIM62-WASH (Human-IAV) |
| #32 | `gomodel:6ab067da00001778` | development | TIP39-PTH2R signaling, keratinocyte differentiation (Human) |
| #34 | `gomodel:6ab067da00005685` | development | Autophagosome assembly via ATG2A lipid transfer (Human) |
| #35 | `gomodel:6ab067da00005862` | development | autophagosome assembly via ATG2A phosphatidylserine transfer (Human) |
| #36 | `gomodel:6ab067da00005793` | development | lysosomal membrane repair via PS-stimulated ATG2A lipid transfer (Human) |
| #37 | `gomodel:6ab067da00006156` | development | Restored_Example for MF guidelines : Foxo1 regulation of G6pc1 and Pck1 in gluconeogenesis (mouse) |
| #38 | `gomodel:6ab067da00006193` | development | nsp8 suppression of TRIM4-MDA5 signaling (Human-SARS-CoV-2) |
| #39 | `gomodel:6ab067da00002140` | development | Calcitonin-CTR-Gs/PKA inhibition of osteoclast bone resorption (Human) |
| #40 | `gomodel:6ab067da00006230` | development | Lipid storage via ATG2A-mediated diacylglycerol transfer to DGAT2 on lipid droplets (Human) |
| #42 | `gomodel:6ab067da00001588` | development | Interleukin-36 beta (IL36B) receptor signaling via IL1RL2-IL1RAP (Human) |
| #43 | `gomodel:6ab067da00001660` | development | Intermembrane phospholipid transfer at ER-PM via VPS13A-XK (Human) |
| #44 | `gomodel:6ab067da00001694` | development | DYRK1A phosphorylates CDKL5 to promote its nuclear export and cytoplasmic kinase activity (Hsap, ISS from mouse; PMID:27840050, PMID:30266824) |
| #45 | `gomodel:6ab067da00001712` | development | DYRK1A phosphorylates CDKL5 on Ser-308 to promote its cytoplasmic localization (Mmus, PMID:27840050) |
| #46 | `gomodel:6a6ba88c00001800` | development | IL-36R defense response to Gram-negative bacterium (Mouse) |
| #47 | `gomodel:6ab067da00005631` | development | UTS2-induced vascular SMC proliferation via RHOA-ROCK2 (Human) |
| #48 | `gomodel:6ab067da00006447` | development | ATG2A transfers phosphatidylinositol to ATG9A vesicles for PI3P synthesis in autophagosome assembly (Human) |

## Legacy `gcdb-` recoveries (go-cam-drop-box#29)

Merged legacy YAML-only submissions rebuilt on noctua-dev from the merged YAML,
stored, and re-submitted as YAML + TTL pairs under their dev ids. Content was
verified identical to the merged YAML (activities, terms, causal edges,
molecules, evidence). Promoted in the batch of 2026-10-08 above.

| old drop-box id | drop-box PR | new id | title |
|---|---|---|---|
| `gcdb-8d5b70a7-e685-42d8-b89b-b024b5ac57ec` | #18 | `gomodel:6a6ba88c00001800` | IL-36R defense response to Gram-negative bacterium (Mouse) (existing dev model, refactor replayed) |
| `gcdb-6a3a464f-87d2-40ef-9aae-a0cb309bda69` | #18 | `gomodel:6ab067da00001588` | Interleukin-36 beta (IL36B) receptor signaling via IL1RL2-IL1RAP (Human) |
| `gcdb-8478a448-eed7-44b4-9a9c-fb2100c27b9b` | #19 | `gomodel:6ab067da00001660` | Intermembrane phospholipid transfer at ER-PM via VPS13A-XK (Human) |
| `gcdb-056b6868-99d6-4e80-b88a-cd3b5666929e` | #5 | `gomodel:6ab067da00001694` | DYRK1A phosphorylates CDKL5 to promote its nuclear export and cytoplasmic kinase activity (Hsap, ISS from mouse; PMID:27840050, PMID:30266824) |
| `gcdb-bafd07d4-3d55-41cd-a9bf-1fb1fb5470e9` | #4 | `gomodel:6ab067da00001712` | DYRK1A phosphorylates CDKL5 on Ser-308 to promote its cytoplasmic localization (Mmus, PMID:27840050) |

## Batch 2026-10-22 (noctua outage, noctua#1138)

16 model(s), submitted as id-matched YAML + Turtle pairs (contract of 2026-09-24) and staged from this repo at `dc38690532d2`. The Turtle files were copied into `noctua-models` unchanged (comment and state as set on noctua-dev by the curator), as one commit (`c477b3fb`), then re-serialised by the outage's journal flush (`7534b8ae`). Ids were not re-minted.

| drop-box id | drop-box PR | noctua-models id | modelstate | title |
|---|---|---|---|---|
| `gomodel:6ab067da00000385` | #67 | `gomodel:6ab067da00000385` | development | GOLPH3-dependent intra-Golgi recycling of glycosphingolipid synthases (Human) |
| `gomodel:6ab067da00000473` | #68 | `gomodel:6ab067da00000473` | development | M6P tagging via GOLPH3/GOLPH3L-retained LYSET-GNPT (Human) |
| `gomodel:6ab067da00001060` | #69 | `gomodel:6ab067da00001060` | development | Regulation of GOLPH3-dependent Golgi enzyme retention (Human) |
| `gomodel:6ab067da00001410` | #58 | `gomodel:6ab067da00001410` | development | EGFR signaling pathway via LIN-3/LET-23 (C. elegans) |
| `gomodel:6ab067da00005361` | #62 | `gomodel:6ab067da00005361` | development | Vascular smooth muscle contraction via UTS2-UTS2R-PLCB3 (Human) |
| `gomodel:6ab067da00006525` | #52 | `gomodel:6ab067da00006525` | production | IL-36 signaling in dendritic cell (Human) |
| `gomodel:6ab067da00006587` | #53 | `gomodel:6ab067da00006587` | production | Interleukin-36 signaling in neutrophils (Human) |
| `gomodel:6ab067da00006645` | #54 | `gomodel:6ab067da00006645` | production | IL-36 signaling in T cell activation (Human) |
| `gomodel:6ab067da00006681` | #55 | `gomodel:6ab067da00006681` | production | IL-36R defense response to Gram-negative bacterium (Human) |
| `gomodel:6ab067da00006813` | #56 | `gomodel:6ab067da00006813` | development | Oxyntomodulin-GLP1R stimulated insulin secretion (Human) |
| `gomodel:6ab067da00008005` | #65 | `gomodel:6ab067da00008005` | development | Autophagosome assembly via ER-anchored ATG2B lipid transfer (Human) |
| `gomodel:6ab067da00008083` | #64 | `gomodel:6ab067da00008083` | development | Fatty acid beta-oxidation via PISD-tethered lipid droplet-mitochondrion contacts (Human) |
| `gomodel:6ab067da00008161` | #63 | `gomodel:6ab067da00008161` | development | G-CSF signaling via JAK1-STAT3 in granulopoiesis (Human) |
| `gomodel:6ab067da00008313` | #66 | `gomodel:6ab067da00008313` | development | Negative regulation of gastric emptying by OXM (Human) |
| `gomodel:6ab067da00010184` | #71 | `gomodel:6ab067da00010184` | development | OVOL2 acts upstream of the PRDM16-C/EBPbeta-PGC-1alpha-PPARgamma cascade and CIDEA-LXRalpha derepression controlling UCP1 in brown/beige adipocytes (Human) |
| `gomodel:6ab067da00010281` | #72 | `gomodel:6ab067da00010281` | development | OVOL2 acts upstream of the PRDM16-C/EBPbeta-PGC-1alpha-PPARgamma cascade and CIDEA-LXRalpha derepression controlling UCP1 in brown/beige adipocytes (Mouse) |

Removed from `models/` here by this batch's removal PR. Later removal from production, if ever, is an exact-path `git rm` in `noctua-models` (the flush rewrote the files, so a revert of the port commit conflicts).

## Batch 2026-11-05 (noctua outage, noctua#1144)

24 model(s), submitted as id-matched YAML + Turtle pairs (contract of 2026-09-24) and staged from this repo at `62a1d99f7028`. The Turtle files were copied into `noctua-models` unchanged (comment and state as set on noctua-dev by the curator), as one commit (`197eab8e`), then re-serialised by the outage's journal flush (`62c2a8c6`). Ids were not re-minted.

| drop-box id | drop-box PR | noctua-models id | modelstate | title |
|---|---|---|---|---|
| `gomodel:6ab067da00002482` | #77 | `gomodel:6ab067da00002482` | development | Rod-rod bipolar postsynapse organization via LRIT3_Visual Perception (Human) |
| `gomodel:6ab067da00005098` | #76 | `gomodel:6ab067da00005098` | development | Cone-ON bipolar postsynapse organization via LRIT3_Visual Perception (Human) |
| `gomodel:6ab067da00005438` | #96 | `gomodel:6ab067da00005438` | development | UTS2-induced vascular SMC proliferation via RHOA-ROCK2 (Rat) |
| `gomodel:6ab067da00005905` | #94 | `gomodel:6ab067da00005905` | development | Oxyntomodulin production and secretion by L cells (Human) |
| `gomodel:6ab067da00006950` | #92 | `gomodel:6ab067da00006950` | development | Positive regulation of gluconeogenesis by OXM/GCGR (Human) |
| `gomodel:6ab067da00007187` | #93 | `gomodel:6ab067da00007187` | development | Oxyntomodulin biosynthesis in intestinal L cell (Human) |
| `gomodel:6ab067da00007273` | #90 | `gomodel:6ab067da00007273` | development | Positive regulation of gluconeogenesis by glucagon/GCGR (Human) |
| `gomodel:6ab067da00008260` | #79 | `gomodel:6ab067da00008260` | development | GPR179 and RGS9BP organize RGS7/RGS11-Gbeta5 GAP activity on Galpha-o to enable TRPM1 gating in ON-bipolar cells_Visual Perception (Human) |
| `gomodel:6ab067da00008944` | #91 | `gomodel:6ab067da00008944` | development | Glucagon processing in pancreatic A cell (Human) |
| `gomodel:6ab067da00010366` | #82 | `gomodel:6ab067da00010366` | development | PTEN in excitatory hippocampal synapse long-term depression (Human) |
| `gomodel:6ab067da00010445` | #74 | `gomodel:6ab067da00010445` | development | Negative regulation of Ros1 signaling by Ptpn6 in epididymis (Mouse) |
| `gomodel:6ab067da00010463` | #75 | `gomodel:6ab067da00010463` | development | Negative regulation of ROS1 signaling by PTPN6 in epididymis (Human) |
| `gomodel:6ab067da00010509` | #78 | `gomodel:6ab067da00010509` | development | GPR179 positive regulation of TRPM1 channel gating in ON-bipolar cells_Visual Perception (Human) |
| `gomodel:6ab067da00011241` | #95 | `gomodel:6ab067da00011241` | development | Calcitonin biosynthesis in thyroid C cell (Human) |
| `gomodel:6ab067da00011397` | #80 | `gomodel:6ab067da00011397` | production | Nociceptor-derived Reg3g suppresses the microglial kynurenine pathway and protects neuronal ATP production in endotoxemia (Mouse) |
| `gomodel:6ab067da00011565` | #81 | `gomodel:6ab067da00011565` | production | REG3G-EXTL3 signalling suppresses the kynurenine pathway and protects HK1-dependent glycolysis (Human) |
| `gomodel:6ab067da00011840` | #83 | `gomodel:6ab067da00011840` | development | (CHRNA4)3:(CHRNB2)2 nicotinic acetylcholine receptor in the cholinergic synapse acetylcholine cycle, calcium-potentiated (Human) |
| `gomodel:6ab067da00011841` | #84 | `gomodel:6ab067da00011841` | development | (CHRNA4)2:(CHRNB2)3 nicotinic acetylcholine receptor in the cholinergic synapse acetylcholine cycle (Human) |
| `gomodel:6ab067da00011842` | #85 | `gomodel:6ab067da00011842` | development | (CHRNA7)3:(CHRNB2)2 nicotinic acetylcholine receptor activated by acetylcholine and oligomeric amyloid-beta (Human) |
| `gomodel:6ab067da00012084` | #86 | `gomodel:6ab067da00012084` | development | Slc18a3 and Ache regulate alpha4beta2-type nicotinic acetylcholine receptor activity at cholinergic synapses (Mouse) |
| `gomodel:6ab067da00013382` | #97 | `gomodel:6ab067da00013382` | production | EDA2R-NIK-myomixer signaling in myoblast fusion (Mouse) |
| `gomodel:6ab067da00013825` | #98 | `gomodel:6ab067da00013825` | production | EDA2R-NIK-myomixer signaling in myoblast fusion (Human) |
| `gomodel:6ab067da00013918` | #99 | `gomodel:6ab067da00013918` | production | TWEAK-Fn14 NF-kB signaling in myoblast fusion (Mouse) |
| `gomodel:6ab067da00014102` | #100 | `gomodel:6ab067da00014102` | production | TWEAK-Fn14 NF-kB signaling in myoblast fusion (Human) |

Removed from `models/` here by this batch's removal PR. Later removal from production, if ever, is an exact-path `git rm` in `noctua-models` (the flush rewrote the files, so a revert of the port commit conflicts).

## Batch 2026-11-19 (noctua outage, noctua#1152)

11 model(s), submitted as id-matched YAML + Turtle pairs (contract of 2026-09-24) and staged from this repo at `0652460debc4`. The Turtle files were copied into `noctua-models` unchanged (comment and state as set on noctua-dev by the curator), as one commit (`aee2b9fb`), then re-serialised by the outage's journal flush (`ded3eab2`). Ids were not re-minted.

| drop-box id | drop-box PR | noctua-models id | modelstate | title |
|---|---|---|---|---|
| `gomodel:6ab067da00013093` | #110 | `gomodel:6ab067da00013093` | development | Cholesterol delivery to the plasma membrane by STARD5 and efflux by ABCA1 (Human) |
| `gomodel:6ab067da00013223` | #109 | `gomodel:6ab067da00013223` | development | Fatty acid beta-oxidation via glucagon-AMPK-Acacb (Mouse) |
| `gomodel:6ab067da00014325` | #103 | `gomodel:6ab067da00014325` | development | Negative regulation of IGF1R signaling by STC1 (Human) |
| `gomodel:6ab067da00014326` | #104 | `gomodel:6ab067da00014326` | development | Negative regulation of IGF1R signaling by STC2 (Human) |
| `gomodel:6ab067da00014629` | #102 | `gomodel:6ab067da00014629` | development | Vascular smooth muscle relaxation by CALCB/beta-CGRP (Human) |
| `gomodel:6ab067da00015433` | #105 | `gomodel:6ab067da00015433` | development | In heart, Slc16a1 directly transports lactate into mitochondria for conversion to pyruvate by Ldhb, fueling the electron transport chain (Mouse). |
| `gomodel:6ab067da00015551` | #106 | `gomodel:6ab067da00015551` | development | Lactate is imported into the cytosol by Slc16a1 and then converted into pyruvate by Ldha before import into the mitochondria by Mpc1 (Mouse). |
| `gomodel:6ab067da00015739` | #107 | `gomodel:6ab067da00015739` | development | In heart, SLC16A1 directly transports lactate into mitochondria for conversion to pyruvate by LDHB, fueling the electron transport chain (Human). |
| `gomodel:6ab067da00015846` | #111 | `gomodel:6ab067da00015846` | review | G-CSF regulates neutrophil differentiation (Mouse) |
| `gomodel:6ab067da00016373` | #108 | `gomodel:6ab067da00016373` | development | Fatty acid beta-oxidation via glucagon-AMPK-ACACB (Human) |
| `gomodel:6ab067da00016799` | #112 | `gomodel:6ab067da00016799` | review | G-CSF regulates common myeloid cell proliferation (Mouse) |

Removed from `models/` here by this batch's removal PR. Later removal from production, if ever, is an exact-path `git rm` in `noctua-models` (the flush rewrote the files, so a revert of the port commit conflicts).

## Batch 2026-12-03 (noctua outage, noctua#1154)

20 model(s), submitted as id-matched YAML + Turtle pairs (contract of 2026-09-24) and staged from this repo at `5ce3367a9f59`. The Turtle files were copied into `noctua-models` unchanged (comment and state as set on noctua-dev by the curator), as one commit (`f1e2b99c`), then re-serialised by the outage's journal flush (`fbdf29a2`). Ids were not re-minted.

| drop-box id | drop-box PR | noctua-models id | modelstate | title |
|---|---|---|---|---|
| `gomodel:6ab067da00007169` | #134 | `gomodel:6ab067da00007169` | development | UTS2B inhibits GLP-1 secretion via SSTR5 in small intestine (Human) |
| `gomodel:6ab067da00007403` | #136 | `gomodel:6ab067da00007403` | development | Oxyntomodulin signaling in energy expenditure (Human) |
| `gomodel:6ab067da00008297` | #122 | `gomodel:6ab067da00008297` | development | Negative regulation of appetite by OXM-GLP1R (Human) |
| `gomodel:6ab067da00012590` | #116 | `gomodel:6ab067da00012590` | development | Cav1.4-dependent glutamate release at the rod photoreceptor ribbon synapse_Visual Perception (Human) |
| `gomodel:6ab067da00012618` | #117 | `gomodel:6ab067da00012618` | development | Cav1.4-dependent glutamate release at the cone photoreceptor ribbon synapse_Visual Perception (Human) |
| `gomodel:6ab067da00014277` | #131 | `gomodel:6ab067da00014277` | development | Negative regulation of eating behavior by GLP-1 (Human) |
| `gomodel:6ab067da00014917` | #121 | `gomodel:6ab067da00014917` | development | Osteocalcin-GPR158-Gq signaling via BDNF in cognition (Human) |
| `gomodel:6ab067da00015029` | #124 | `gomodel:6ab067da00015029` | development | Leydig cell testosterone synthesis via osteocalcin-Gprc6a (Mouse) |
| `gomodel:6ab067da00015179` | #125 | `gomodel:6ab067da00015179` | development | Leydig cell testosterone synthesis via osteocalcin-GPRC6A (Human) |
| `gomodel:6ab067da00015329` | #128 | `gomodel:6ab067da00015329` | development | Vitamin D3-induced osteocalcin biosynthesis in osteoblasts (Human) |
| `gomodel:6ab067da00017351` | #126 | `gomodel:6ab067da00017351` | development | vitamin D3 biosynthesis regulated by PTH-SIK-CRTC2 (Mouse) |
| `gomodel:6ab067da00017468` | #127 | `gomodel:6ab067da00017468` | development | vitamin D3 biosynthesis regulated by PTH-SIK-CRTC2 (Human) |
| `gomodel:6b01078700000158` | #123 | `gomodel:6b01078700000158` | production | Dense core granule exocytosis for insulin secretion (Human) |
| `gomodel:6b01078700000212` | #132 | `gomodel:6b01078700000212` | development | Glucose-induced insulin secretion via SIK2-p35-PJA2 (Mouse) |
| `gomodel:6b01078700000272` | #133 | `gomodel:6b01078700000272` | development | Glucose-induced insulin secretion via SIK2-p35-PJA2 (Human) |
| `gomodel:6b01078700000364` | #119 | `gomodel:6b01078700000364` | development | HRD1 ubiquitinates METTL14 for degradation, limiting m6A-mediated decay of DDIT3/CHOP mRNA (Human). |
| `gomodel:6b01078700000430` | #120 | `gomodel:6b01078700000430` | development | CERS2 glucosylceramide synthesis (Human) |
| `gomodel:6b01078700000582` | #129 | `gomodel:6b01078700000582` | development | Osteoblast differentiation via osteocrin-NPR3-CNP (Mouse) |
| `gomodel:6b01078700000652` | #130 | `gomodel:6b01078700000652` | development | Osteoblast differentiation via osteocrin-NPR3-CNP (Human) |
| `gomodel:6b109adb00000001` | #135 | `gomodel:6b109adb00000001` | development | Aldosterone-stimulated sodium reabsorption in kidney collecting duct principal cell (Human) |

Removed from `models/` here by this batch's removal PR. Later removal from production, if ever, is an exact-path `git rm` in `noctua-models` (the flush rewrote the files, so a revert of the port commit conflicts).
