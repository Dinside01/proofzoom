---
layout: entry
title: Why \(n^{n-2}\)? Eight Perspectives on Cayley’s Tree Formula
entry_id: entry-0012
primary_area: Graph Theory
primary_subarea: Enumeration of Trees
difficulty: UG-Upper
published: 2026-11-26
updated:
permalink: /entries/entry-0012-cayley-tree-formula/
pdf: /assets/pdfs/entry-0012/entry-0012.pdf
show_pdf_diagram_note: false
rendering_notice: Although the ProofZoom editorial team carefully checks the rendering of the web edition, occasional discrepancies may occur. If you notice any rendering issues, particularly when comparing the web and PDF editions, please let us know.
abstract: Cayley’s remarkable formula states that there are \(n^{n-2}\) trees on \(n\) labeled vertices. We present eight perspectives on this theorem, drawing upon bijections, double counting, linear algebra, probability, recursion, symmetry, and generating polynomials. Several of these perspectives lead to more general enumeration theorems for rooted forests and trees with prescribed or restricted vertex degrees. A concluding synthesis reveals connections among the eight proofs, showing how results obtained from one perspective can be recovered from another. The essay illustrates the mathematical discoveries made possible by approaching a single theorem from different perspectives.
keywords:
- Cayley’s formula
- labeled trees
- rooted forests
- Prüfer sequences
- Matrix–Tree Theorem
- generating functions
description: Eight perspectives on Cayley’s tree formula, with a concluding synthesis and optional PZoom assistance.
---

## Introduction

<a id="essay-contents"></a>

Let $\mathcal T_n$ denote the set of trees whose vertices are labeled $1,2,\ldots,n$, where $n\ge 2$.

**Cayley’s formula.**

$$\boxed{\lvert \mathcal T_n\rvert=n^{n-2}.}$$

The simplicity of this formula is remarkable. We are counting objects whose defining conditions—connectedness and absence of cycles—impose global restrictions on their structure. Yet the answer is the same as the number of words of length $n-2$ over an alphabet of $n$ letters, whose entries can be chosen independently.

Why should this be so?

Prüfer’s celebrated proof answers this question by constructing a bijection between labeled trees and such words. Once we have understood that bijection, we have a complete proof of Cayley’s formula. But have we exhausted the mathematical ideas behind the formula?

A theorem may admit several proofs, each illuminating something that the others leave in the background. A different proof may reveal a more general theorem, an unexpected connection with another branch of mathematics, or a technique whose usefulness extends far beyond the theorem under consideration. Cayley’s formula is an exceptional illustration of this phenomenon.

### Eight perspectives

<ol type="I" style="list-style-type: upper-roman;">
<li><strong><a href="#perspective-1">Prüfer — A bijection between trees and words.</a></strong> Successive leaf deletions encode a tree as a word; a reverse construction recovers the tree.</li>
<li><strong><a href="#perspective-2">Pitman — Counting forest histories.</a></strong> Count the histories of joining components, both forward and backward.</li>
<li><strong><a href="#perspective-3">Kirchhoff — Counting trees with determinants.</a></strong> A determinant distinguishes spanning trees from other selections of edges.</li>
<li><strong><a href="#perspective-4">Joyal — From functions to trees.</a></strong> Transform the cyclic part of a function into a recoverable path.</li>
<li><strong><a href="#perspective-5">Chapuy–Perarnau — A telescoping probability.</a></strong> Explore a random function in rounds and watch the conditional probabilities telescope.</li>
<li><strong><a href="#perspective-6">Riordan–Rényi — Generalize before recursing.</a></strong> Enlarge the family of trees to forests so that deletion yields a useful recurrence.</li>
<li><strong><a href="#perspective-7">Cayley–Rényi — A polynomial determined by symmetry.</a></strong> A specialization, symmetry and low degree determine a polynomial recording the vertex degrees.</li>
<li><strong><a href="#perspective-8">Child positions and generating polynomials.</a></strong> Fill ordered child positions and then forget the ordering to explain factorial weights in tree enumeration.</li>
</ol>

Each perspective can be read independently. Readers are encouraged to pause at the central idea of each proof and explore how far that idea might take them before proceeding to the details. Optional PZoom assistance in the HTML edition invites discovery without being necessary for the main argument.

Reading conventions. Throughout, $[n]=\{1,\ldots,n\}$. The eight perspectives are numbered with Roman numerals; sections, equations and figures within each perspective retain Arabic numbering. Rooted trees have a designated root; when directions are needed, Perspectives II and VIII use arcs away from the root, whereas functional digraphs in Perspectives IV and V point toward their cycles. These are different conventions for the same underlying rooted-tree structure.

Our objective is not simply to prove Cayley’s formula eight times. It is to discover what mathematics becomes visible when we look at the same theorem in eight different ways.

[Concluding synthesis](#concluding-synthesis)

{% raw %}
<style>
#perspective-1{--navy:#173a59;--light:#edf4f8;--accent:#b55a3c;--ink:#1e3447}
#perspective-1 .eyebrow{font:.79rem Arial,sans-serif;letter-spacing:.08em;text-transform:uppercase;color:#6e8798}
#perspective-1 .subtitle{font-size:1.05rem;color:#5a7385;font-style:italic;margin-top:0}
#perspective-1 .theorem{padding:.5rem 1.0rem;border-left:3px solid var(--navy);background:var(--light);margin:1.5rem 0}
#perspective-1 .pzoom{background:var(--light);border:1px solid #b6cad5;border-radius:7px;margin:1.2rem 0;padding:.5rem 1rem}
#perspective-1 .pzoom summary{font:bold .95rem Arial,sans-serif;color:var(--navy);cursor:pointer;padding:.3rem 0}
#perspective-1 .pzoom[open] summary{border-bottom:1px solid #c6d8e2;margin-bottom:.7rem}
#perspective-1 .math{overflow-x:auto;max-width:100%}
#perspective-1 .sequence{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:1rem;margin:1.1rem 0}
#perspective-1 .mirror-sequence{direction:rtl}
#perspective-1 .mirror-sequence .panel{direction:ltr}
#perspective-1 .direction{margin:.4rem 0 .2rem;padding:.15rem .5rem;background:#f3f7fa;border-left:3px solid #afc3d1;color:var(--navy);font:.84rem Arial,sans-serif}
#perspective-1 .panel{margin:0;max-width:100%;text-align:center}
#perspective-1 .panel figcaption{min-height:2.1em;line-height:1.25;font:.83rem Georgia,serif;color:#4e6679}
#perspective-1 .panel svg{width:100%;height:auto;overflow:visible}
#perspective-1 .panel line.plain{stroke:var(--navy);stroke-width:2.6}
#perspective-1 .panel line.hot{stroke:var(--accent);stroke-width:3.7}
#perspective-1 .panel circle{fill:white;stroke:var(--navy);stroke-width:1.9}
#perspective-1 .panel text{font:17px Georgia,serif;text-anchor:middle;dominant-baseline:central;fill:var(--navy)}
#perspective-1 .panel g.ghost circle{stroke:#cfdae1;fill:#f5f8fa}
#perspective-1 .panel g.ghost text{fill:#bac7d0}
#perspective-1 .panel g.marked circle{stroke:var(--accent);fill:#fff7ef}
#perspective-1 .panel g.marked text{fill:var(--accent)}
#perspective-1 table{border-collapse:collapse;margin:1.0rem auto;width:92%;font:.91rem Arial,sans-serif}
#perspective-1 th,#perspective-1 td{border-bottom:1px solid #dce5eb;padding:.35rem .5rem;text-align:center}
#perspective-1 th{color:var(--navy);background:#f1f6f9}
#perspective-1 .note{color:#557487;font:.87rem Arial,sans-serif;margin-top:2rem;border-top:1px solid #d0dfe6;padding-top:1rem}
@media (max-width:660px){#perspective-1 .sequence{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media print{#perspective-1 .pzoom{break-inside:avoid}
#perspective-1 .sequence{break-inside:avoid}}
#perspective-1 .pzoom-ladder{margin:1.15rem 0;border:1px solid #c7d6df;border-left:3px solid #577b98;border-radius:5px;overflow:hidden;background:#fff}
#perspective-1 .pzoom-ladder>.pz-invitation{display:block;list-style:none;margin:0;padding:.67rem .9rem;cursor:pointer;background:#e9f3f9;color:#173a59;font:600 .9rem/1.5 Arial,sans-serif}
#perspective-1 .pzoom-ladder>.pz-invitation::-webkit-details-marker{display:none}
#perspective-1 .pzoom-ladder>.pz-invitation::after{content:"▸";float:right;font:bold 19px/1 Arial,sans-serif;margin-left:10px}
#perspective-1 .pzoom-ladder[open]>.pz-invitation::after{transform:rotate(90deg)}
#perspective-1 .pzoom-ladder>.pz-invitation:focus-visible,#perspective-1 .pzoom-ladder .pz-trigger:focus-visible{outline:3px solid #325c80;outline-offset:-3px}
#perspective-1 .pzoom-ladder .pz-panel{border-top:1px solid #c7d6df}
#perspective-1 .pzoom-ladder .pz-stage{margin:0;border:0;border-bottom:1px solid #dbe3e7}
#perspective-1 .pzoom-ladder .pz-stage:last-child{border-bottom:0}
#perspective-1 .pzoom-ladder .pz-stage-label{font:600 .91rem/1.55 Arial,sans-serif;color:#263f51}
#perspective-1 .pzoom-ladder .pz-think{background:#eef4f8;padding:.7rem 1rem .8rem}
#perspective-1 .pzoom-ladder .pz-think p{margin:.4rem 0 0}
#perspective-1 .pzoom-ladder .pz-hint{background:#fcf2e3}
#perspective-1 .pzoom-ladder .pz-explanation{background:#eff6ec}
#perspective-1 .pzoom-ladder .pz-trigger{box-sizing:border-box;display:flex;align-items:center;justify-content:space-between;gap:12px;list-style:none;width:100%;padding:.72rem 1rem;margin:0;border:0;background:transparent;color:#263f51;cursor:pointer;text-align:left;font:600 .91rem/1.55 Arial,sans-serif}
#perspective-1 .pzoom-ladder summary.pz-trigger::-webkit-details-marker{display:none}
#perspective-1 .pzoom-ladder summary.pz-trigger::after,#perspective-1 .pzoom-ladder button.pz-trigger::after{content:"▸";font:bold 18px/1 Arial,sans-serif;color:#607b8c}
#perspective-1 .pzoom-ladder details[open]>summary.pz-trigger::after,#perspective-1 .pzoom-ladder button.pz-trigger[aria-expanded="true"]::after{transform:rotate(90deg)}
#perspective-1 .pzoom-ladder button.pz-trigger:disabled{color:#607169;cursor:not-allowed;opacity:.75}
#perspective-1 .pzoom-ladder button.pz-trigger:disabled::after{content:"🔒";font-size:14px}
#perspective-1 .pzoom-ladder .pz-body{padding:0 1rem .85rem}
#perspective-1 .pzoom-ladder .pz-body p{margin:.4rem 0 .62rem}
#perspective-1 .pzoom-ladder .pz-sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
@media print{#perspective-1 .pzoom-ladder{display:none}}

@media (max-width:700px){#perspective-1 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-1 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-1 mjx-assistive-mml{max-width:100%!important;}
#perspective-1 .math,#perspective-1 .math-display,#perspective-1 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-1 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-1 article,#perspective-1 details,#perspective-1 figure,#perspective-1 .math,#perspective-1 .pz-panel,#perspective-1 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-1 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-1 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-1 .pz-invite,#perspective-1 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-1 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-1 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-1 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-1 .equation,#perspective-1 .display,#perspective-1 .eq,#perspective-1 .math,#perspective-1 .mathdisplay,#perspective-1 .math-display,#perspective-1 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-1 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-2{--blue:#173A59;--pale:#EDF4F8;--rust:#B55A3C;--green:#4F7942;--ink:#202d36;--line:#d1dce3}
#perspective-2 .brand{color:var(--blue);font:600 13px/1.4 system-ui,sans-serif;letter-spacing:.08em;text-transform:uppercase}
#perspective-2 .subtitle{font-size:19px;font-style:italic;margin:0;color:#53626d}
#perspective-2 .meta{font:13px system-ui,sans-serif;color:#5d7280;margin:12px 0 24px;padding-bottom:16px;border-bottom:2px solid var(--line)}
#perspective-2 .key{font-weight:700;color:var(--blue)}
#perspective-2 .theorem{border-left:4px solid var(--blue);padding:12px 19px;background:#f4f8fb;margin:22px 0}
#perspective-2 .math{overflow-x:auto;margin:16px 0}
#perspective-2 details.pzoom{margin:19px 0;padding:8px 16px 12px;border-left:4px solid var(--blue);background:var(--pale);border-radius:3px}
#perspective-2 details summary{cursor:pointer;color:var(--blue);font-weight:700;line-height:1.4;padding:4px 0}
#perspective-2 details[open] summary{margin-bottom:9px}
#perspective-2 details.pzoom p{margin:10px 0}
#perspective-2 .fact{color:var(--blue);font-weight:bold}
#perspective-2 .histories{margin:23px 0 5px}
#perspective-2 .history{margin:16px 0 20px;padding:12px 7px;border-bottom:1px solid var(--line)}
#perspective-2 .history + .history{margin-top:56px;padding-top:26px;border-top:1px solid var(--line)}
#perspective-2 .history-name{text-align:center;margin:2px 0 10px}
#perspective-2 .step-row{display:flex;gap:23px;align-items:flex-start}
#perspective-2 .step{width:33.333%;margin:0;text-align:center}
#perspective-2 .forest{width:100%;display:block}
#perspective-2 .step figcaption{font:12.5px/1.4 system-ui,sans-serif;color:#42586a;margin-top:2px}
#perspective-2 .sources{font-size:14px;color:#526474;margin-top:32px;padding-top:15px;border-top:1px solid var(--line)}
#perspective-2 .compact{font-size:15px;color:#4f6270}
#perspective-2 .accent{color:var(--rust)}
#perspective-2 .root{color:var(--green)}
@media (max-width:700px){#perspective-2 .step-row{gap:9px}
#perspective-2 .history + .history{margin-top:30px;padding-top:18px}
#perspective-2 .step-row{gap:0}
#perspective-2 .step figcaption{font-size:10px}
#perspective-2 .forest text{font-size:21px}}
@media print{#perspective-2 details.pzoom{break-inside:avoid}
#perspective-2 details:not([open])>*:not(summary){display:block}
#perspective-2 .step-row{break-inside:avoid}}
#perspective-2 .pzoom-ladder{margin:21px 0 23px;border:1px solid #c7d6df;border-left:3px solid #577b98;border-radius:5px;overflow:hidden;background:#fff;font-family:Georgia,"Times New Roman",serif}
#perspective-2 .pzoom-ladder>.pz-invitation{display:block;list-style:none;margin:0!important;padding:12px 16px;cursor:pointer;background:#e9f3f9;color:#173a59;font:600 14px/1.5 system-ui,sans-serif}
#perspective-2 .pzoom-ladder>.pz-invitation::-webkit-details-marker{display:none}
#perspective-2 .pzoom-ladder>.pz-invitation::after{content:"▸";float:right;font:bold 20px/1 system-ui,sans-serif;margin-left:12px;transition:transform .15s ease}
#perspective-2 .pzoom-ladder[open]>.pz-invitation::after{transform:rotate(90deg)}
#perspective-2 .pzoom-ladder>.pz-invitation:focus-visible,#perspective-2 .pzoom-ladder .pz-trigger:focus-visible{outline:3px solid #325c80;outline-offset:-3px}
#perspective-2 .pzoom-ladder .pz-panel{border-top:1px solid #c7d6df}
#perspective-2 .pzoom-ladder .pz-stage{margin:0;border:0;border-bottom:1px solid #dbe3e7}
#perspective-2 .pzoom-ladder .pz-stage:last-child{border-bottom:0}
#perspective-2 .pzoom-ladder .pz-stage-label{font:600 14px/1.55 system-ui,sans-serif;color:#263f51}
#perspective-2 .pzoom-ladder .pz-think{background:#eef4f8;padding:11px 17px 13px}
#perspective-2 .pzoom-ladder .pz-think p{margin:6px 0 0}
#perspective-2 .pzoom-ladder .pz-hint{background:#fcf2e3}
#perspective-2 .pzoom-ladder .pz-explanation{background:#eff6ec}
#perspective-2 .pzoom-ladder .pz-trigger{box-sizing:border-box;display:flex;align-items:center;justify-content:space-between;gap:12px;list-style:none;width:100%;padding:12px 17px;margin:0!important;border:0;background:transparent;color:#263f51;cursor:pointer;text-align:left;font:600 14px/1.55 system-ui,sans-serif}
#perspective-2 .pzoom-ladder summary.pz-trigger::-webkit-details-marker{display:none}
#perspective-2 .pzoom-ladder summary.pz-trigger::after,#perspective-2 .pzoom-ladder button.pz-trigger::after{content:"▸";font:bold 18px/1 system-ui,sans-serif;color:#607b8c;transition:transform .15s ease}
#perspective-2 .pzoom-ladder details[open]>summary.pz-trigger::after,#perspective-2 .pzoom-ladder button.pz-trigger[aria-expanded="true"]::after{transform:rotate(90deg)}
#perspective-2 .pzoom-ladder button.pz-trigger:disabled{color:#607169;cursor:not-allowed;opacity:.72}
#perspective-2 .pzoom-ladder button.pz-trigger:disabled::after{content:"🔒";font-size:14px;transform:none}
#perspective-2 .pzoom-ladder .pz-body{padding:0 17px 13px}
#perspective-2 .pzoom-ladder .pz-body p{margin:7px 0 10px}
#perspective-2 .pzoom-ladder .pz-body .math{margin:10px 0}
#perspective-2 .pzoom-ladder .pz-sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
@media (prefers-reduced-motion:reduce){#perspective-2 .pzoom-ladder .pz-trigger::after,#perspective-2 .pzoom-ladder>.pz-invitation::after{transition:none}}
@media print{#perspective-2 .pzoom-ladder{display:none}}
@media (min-width: 861px){#perspective-2 .history .step-row{
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    column-gap: 84px;
    align-items: start;
  }
#perspective-2 .history .step{ width: 100%; min-width: 0; }
#perspective-2 .history .forest text{ font-size: 22px; }}
@media (max-width: 860px){#perspective-2 .history .step-row{
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 23px;
  }
#perspective-2 .history .step{ width: 100%; max-width: 445px; }
#perspective-2 .history .step figcaption{ font-size: 13px; }
#perspective-2 .history .forest text{ font-size: 20px; }}

@media (max-width:700px){#perspective-2 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-2 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-2 mjx-assistive-mml{max-width:100%!important;}
#perspective-2 .math,#perspective-2 .math-display,#perspective-2 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-2 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-2 article,#perspective-2 details,#perspective-2 figure,#perspective-2 .math,#perspective-2 .pz-panel,#perspective-2 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-2 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-2 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-2 .pz-invite,#perspective-2 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-2 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-2 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-2 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-2 .equation,#perspective-2 .display,#perspective-2 .eq,#perspective-2 .math,#perspective-2 .mathdisplay,#perspective-2 .math-display,#perspective-2 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-2 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-3{--navy:#173a59;--ink:#223744;--muted:#5e7584;--border:#d3dfe6;--pale:#edf4f8;--accent:#b55a3c;--green:#4f7942}
#perspective-3 .tagline{font:small Arial,sans-serif;letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
#perspective-3 .subtitle{font-style:italic;color:var(--muted);margin:.22rem 0 .8rem}
#perspective-3 .date{color:var(--muted);font-size:.83rem}
#perspective-3 .callout{background:var(--pale);border-left:3px solid var(--navy);padding:.82rem 1rem;margin:1.2rem 0}
#perspective-3 .callout p:first-child{margin-top:0}
#perspective-3 .callout p:last-child{margin-bottom:0}
#perspective-3 .eyebrow{color:var(--navy);font-weight:700}
#perspective-3 .math{overflow-x:auto;max-width:100%;padding:0 .1rem}
#perspective-3 .figure-pair{display:grid;grid-template-columns:1fr 1fr;gap:1.25rem;margin:1.3rem 0 .2rem}
#perspective-3 .diagram{margin:0;text-align:center;border:1px solid var(--border);border-radius:8px;padding:.75rem .4rem .8rem;min-width:0}
#perspective-3 .diagram figcaption{font-weight:bold;color:var(--navy);margin-bottom:.45rem}
#perspective-3 .diagram svg{display:block;width:100%;max-height:140px;margin:auto}
#perspective-3 .small{font-size:.88rem}
#perspective-3 .caption{font:.88rem/1.45 Arial,sans-serif;color:var(--muted);margin:.25rem 0 1.1rem}
#perspective-3 .endnote{border-top:1px solid var(--border);padding-top:.9rem;margin-top:1.5rem;font-size:.91rem;color:var(--navy)}
#perspective-3 .editorial{font:.8rem/1.5 Arial,sans-serif;color:var(--muted)}
#perspective-3 .mjx-container[display="true"]{margin:.65em 0!important}
@media (max-width:640px){#perspective-3 .figure-pair{grid-template-columns:1fr}
#perspective-3 .diagram svg{max-width:420px}
#perspective-3 .math{font-size:.93rem}}
@media print{#perspective-3 .diagram,#perspective-3 .callout{break-inside:avoid}}
#perspective-3 .pzoom-ladder{margin:1.1rem 0 1.35rem;border:1px solid #c7d6df;border-left:3px solid #577b98;border-radius:5px;overflow:hidden;background:white}
#perspective-3 .pzoom-ladder>.pz-invitation{display:block;list-style:none;cursor:pointer;padding:11px 15px;background:#e9f3f9;color:#173a59;font:600 14px/1.5 Arial,sans-serif}
#perspective-3 .pzoom-ladder>.pz-invitation::-webkit-details-marker,#perspective-3 .pzoom-ladder summary.pz-trigger::-webkit-details-marker{display:none}
#perspective-3 .pzoom-ladder>.pz-invitation::after{content:"▸";float:right;font:bold 20px/1 Arial,sans-serif;margin-left:12px}
#perspective-3 .pzoom-ladder[open]>.pz-invitation::after{content:"▾"}
#perspective-3 .pzoom-ladder .pz-panel{border-top:1px solid #c7d6df}
#perspective-3 .pzoom-ladder .pz-stage{margin:0;border:0;border-bottom:1px solid #dbe3e7}
#perspective-3 .pzoom-ladder .pz-stage:last-child{border-bottom:0}
#perspective-3 .pzoom-ladder .pz-label{font:600 14px/1.5 Arial,sans-serif;color:#263f51}
#perspective-3 .pzoom-ladder .pz-think{background:#eef4f8;padding:11px 16px 12px}
#perspective-3 .pzoom-ladder .pz-think p{margin:6px 0 0}
#perspective-3 .pzoom-ladder .pz-hint{background:#fcf2e3}
#perspective-3 .pzoom-ladder .pz-explanation{background:#eff6ec}
#perspective-3 .pzoom-ladder .pz-trigger{display:flex;justify-content:space-between;align-items:center;gap:12px;width:100%;list-style:none;padding:11px 16px;margin:0;border:0;background:transparent;cursor:pointer;color:#263f51;text-align:left;font:600 14px/1.5 Arial,sans-serif}
#perspective-3 .pzoom-ladder summary.pz-trigger::after,#perspective-3 .pzoom-ladder button.pz-trigger::after{content:"▸";font:bold 18px/1 Arial,sans-serif;color:#607b8c}
#perspective-3 .pzoom-ladder details[open]>summary.pz-trigger::after,#perspective-3 .pzoom-ladder button.pz-trigger[aria-expanded="true"]::after{content:"▾"}
#perspective-3 .pzoom-ladder button.pz-trigger:disabled{opacity:.7;cursor:not-allowed}
#perspective-3 .pzoom-ladder button.pz-trigger:disabled::after{content:"🔒";font-size:14px}
#perspective-3 .pzoom-ladder .pz-body{padding:0 16px 12px}
#perspective-3 .pzoom-ladder .pz-body p{margin:7px 0 10px}
#perspective-3 .pzoom-ladder .pz-sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
#perspective-3 .pzoom-ladder>.pz-invitation:focus-visible,#perspective-3 .pzoom-ladder .pz-trigger:focus-visible{outline:3px solid #325c80;outline-offset:-3px}
@media print{#perspective-3 .pzoom-ladder{display:none}}
#perspective-3 .application{font-size:.93rem;line-height:1.55;margin:.85rem 0 0;padding:.8rem .95rem;background:#f7fafc;border-left:3px solid #92adbc}

@media (max-width:700px){#perspective-3 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-3 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-3 mjx-assistive-mml{max-width:100%!important;}
#perspective-3 .math,#perspective-3 .math-display,#perspective-3 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-3 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-3 article,#perspective-3 details,#perspective-3 figure,#perspective-3 .math,#perspective-3 .pz-panel,#perspective-3 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-3 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-3 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-3 .pz-invite,#perspective-3 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-3 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-3 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-3 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-3 .equation,#perspective-3 .display,#perspective-3 .eq,#perspective-3 .math,#perspective-3 .mathdisplay,#perspective-3 .math-display,#perspective-3 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-3 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-4{--navy:#173a59;--ink:#233746;--muted:#657a8c;--line:#d7e3ec;--pale:#f1f7fa;--green:#437a59;--orange:#b55a3c}
#perspective-4 .brand,#perspective-4 .eyebrow{font:600 12px/1.5 system-ui,sans-serif;color:var(--navy);letter-spacing:.08em;text-transform:uppercase}
#perspective-4 .eyebrow{margin-top:10px;letter-spacing:0;color:var(--muted);text-transform:none;font-weight:400}
#perspective-4 .subtitle{font-size:19px;font-style:italic;margin:0;color:#4c6579}
#perspective-4 .lead{font-size:17.5px}
#perspective-4 .theorem{padding:12px 18px;background:#f2f7fa;border-left:4px solid var(--navy);margin:20px 0}
#perspective-4 .emkey{font-weight:bold;color:var(--navy)}
#perspective-4 .mathscroll{overflow-x:auto;overflow-y:hidden}
#perspective-4 .mini-note{color:var(--muted);font-size:14px}
#perspective-4 figure{margin:24px auto 22px;max-width:100%;text-align:center}
#perspective-4 svg{max-width:100%;height:auto;display:block;margin:auto}
#perspective-4 figcaption{font-size:14px;line-height:1.5;color:var(--muted);font-style:italic;margin:4px auto 0}
#perspective-4 .svg-node{fill:white;stroke:var(--navy);stroke-width:2}
#perspective-4 .svg-label{font:17px Georgia,serif;fill:var(--navy);text-anchor:middle;dominant-baseline:middle}
#perspective-4 .svg-caption{font:14px Georgia,serif;fill:var(--muted);text-anchor:middle}
#perspective-4 .svg-edge{stroke:var(--navy);stroke-width:2.7;fill:none}
#perspective-4 .svg-branch{stroke:var(--green);stroke-width:2.4;fill:none}
#perspective-4 .svg-first{fill:#e3f2e9;stroke:var(--green);stroke-width:2.2}
#perspective-4 .svg-last{fill:#fff0e8;stroke:var(--orange);stroke-width:2.2}
#perspective-4 .pz-invite{appearance:none;width:100%;text-align:left;background:#eaf5fc;border:1px solid #bcd8ea;border-radius:7px;color:#164b76;padding:12px 16px;font:600 15px/1.45 system-ui,sans-serif;cursor:pointer;margin:9px 0}
#perspective-4 .pz-invite:hover{background:#dff0fa}
#perspective-4 .pz-invite:focus-visible,#perspective-4 .pz-full-btn:focus-visible{outline:3px solid #267fba;outline-offset:3px}
#perspective-4 .pz-panel{border:1px solid #dbe6ec;border-radius:10px;padding:12px;margin-bottom:18px;background:#fbfdfe}
#perspective-4 .pz-band{border-radius:6px;padding:13px 16px;margin:7px 0}
#perspective-4 .pz-band h3{font:700 14px system-ui,sans-serif;margin:0 0 5px}
#perspective-4 .pz-band p{margin:6px 0}
#perspective-4 .pz-blue{background:#e8f3fc}
#perspective-4 .pz-orange{background:#fff1e2}
#perspective-4 .pz-green{background:#e7f6e9}
#perspective-4 .pz-panel details summary{font:700 14px system-ui,sans-serif;cursor:pointer}
#perspective-4 .pz-full-btn{border:0;padding:0;background:transparent;font:700 14px system-ui,sans-serif;color:#24613e;cursor:pointer}
#perspective-4 .pz-full-btn:disabled{opacity:.48;cursor:not-allowed}
#perspective-4 .pz-answer[hidden]{display:none}
#perspective-4 .references ol{padding-left:1.5em;font-size:15px;line-height:1.5}
#perspective-4 .references li{margin:8px 0}
#perspective-4 .references a,#perspective-4 .mini-note a{color:#1a5885}
#perspective-4 table{border-collapse:collapse;margin:13px auto;font-size:16px;max-width:100%}
#perspective-4 td,#perspective-4 th{padding:5px 9px;text-align:center;border-bottom:1px solid #b7c8d2}
#perspective-4 tr:first-child th,#perspective-4 tr:first-child td{border-top:1px solid #b7c8d2}
#perspective-4 th:first-child{border-right:1px solid #b7c8d2;color:var(--navy)}
@media (max-width:680px){#perspective-4 .brand{font-size:11px}
#perspective-4 table{font-size:13px}
#perspective-4 td,#perspective-4 th{padding:5px 6px}}

@media (max-width:700px){#perspective-4 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-4 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-4 mjx-assistive-mml{max-width:100%!important;}
#perspective-4 .math,#perspective-4 .math-display,#perspective-4 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-4 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-4 article,#perspective-4 details,#perspective-4 figure,#perspective-4 .math,#perspective-4 .pz-panel,#perspective-4 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-4 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-4 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-4 .pz-invite,#perspective-4 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-4 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-4 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-4 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-4 .equation,#perspective-4 .display,#perspective-4 .eq,#perspective-4 .math,#perspective-4 .mathdisplay,#perspective-4 .math-display,#perspective-4 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-4 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-5{--navy:#173a59;--ink:#233746;--muted:#657a8c;--line:#d7e3ec;--pale:#f1f7fa;--green:#437a59;--orange:#b55a3c}
#perspective-5 .brand,#perspective-5 .eyebrow{font:600 12px/1.5 system-ui,sans-serif;color:var(--navy);letter-spacing:.08em;text-transform:uppercase}
#perspective-5 .eyebrow{margin-top:10px;letter-spacing:0;color:var(--muted);text-transform:none;font-weight:400}
#perspective-5 .subtitle{font-size:19px;font-style:italic;margin:0;color:#4c6579}
#perspective-5 .lead{font-size:17.5px}
#perspective-5 .theorem{padding:12px 18px;background:#f2f7fa;border-left:4px solid var(--navy);margin:20px 0}
#perspective-5 .emkey{font-weight:bold;color:var(--navy)}
#perspective-5 .mathscroll{overflow-x:auto;overflow-y:hidden}
#perspective-5 .mini-note{color:var(--muted);font-size:14px}
#perspective-5 figure{margin:24px auto 22px;max-width:100%;text-align:center}
#perspective-5 svg{max-width:100%;height:auto;display:block;margin:auto}
#perspective-5 figcaption{font-size:14px;line-height:1.5;color:var(--muted);font-style:italic;margin:4px auto 0}
#perspective-5 .svg-node{fill:white;stroke:var(--navy);stroke-width:2}
#perspective-5 .svg-label{font:17px Georgia,serif;fill:var(--navy);text-anchor:middle;dominant-baseline:middle}
#perspective-5 .svg-caption{font:14px Georgia,serif;fill:var(--muted);text-anchor:middle}
#perspective-5 .svg-edge{stroke:var(--navy);stroke-width:2.7;fill:none}
#perspective-5 .svg-branch{stroke:var(--green);stroke-width:2.4;fill:none}
#perspective-5 .svg-first{fill:#e3f2e9;stroke:var(--green);stroke-width:2.2}
#perspective-5 .svg-last{fill:#fff0e8;stroke:var(--orange);stroke-width:2.2}
#perspective-5 .pz-invite{appearance:none;width:100%;text-align:left;background:#eaf5fc;border:1px solid #bcd8ea;border-radius:7px;color:#164b76;padding:12px 16px;font:600 15px/1.45 system-ui,sans-serif;cursor:pointer;margin:9px 0}
#perspective-5 .pz-invite:hover{background:#dff0fa}
#perspective-5 .pz-invite:focus-visible,#perspective-5 .pz-full-btn:focus-visible{outline:3px solid #267fba;outline-offset:3px}
#perspective-5 .pz-panel{border:1px solid #dbe6ec;border-radius:10px;padding:12px;margin-bottom:18px;background:#fbfdfe}
#perspective-5 .pz-band{border-radius:6px;padding:13px 16px;margin:7px 0}
#perspective-5 .pz-band h3{font:700 14px system-ui,sans-serif;margin:0 0 5px}
#perspective-5 .pz-band p{margin:6px 0}
#perspective-5 .pz-blue{background:#e8f3fc}
#perspective-5 .pz-orange{background:#fff1e2}
#perspective-5 .pz-green{background:#e7f6e9}
#perspective-5 .pz-panel details summary{font:700 14px system-ui,sans-serif;cursor:pointer}
#perspective-5 .pz-full-btn{border:0;padding:0;background:transparent;font:700 14px system-ui,sans-serif;color:#24613e;cursor:pointer}
#perspective-5 .pz-full-btn:disabled{opacity:.48;cursor:not-allowed}
#perspective-5 .pz-answer[hidden]{display:none}
#perspective-5 .references ol{padding-left:1.5em;font-size:15px;line-height:1.5}
#perspective-5 .references li{margin:8px 0}
#perspective-5 .references a,#perspective-5 .mini-note a{color:#1a5885}
#perspective-5 table{border-collapse:collapse;margin:13px auto;font-size:16px;max-width:100%}
#perspective-5 td,#perspective-5 th{padding:5px 9px;text-align:center;border-bottom:1px solid #b7c8d2}
#perspective-5 tr:first-child th,#perspective-5 tr:first-child td{border-top:1px solid #b7c8d2}
#perspective-5 th:first-child{border-right:1px solid #b7c8d2;color:var(--navy)}
@media (max-width:680px){#perspective-5 .brand{font-size:11px}
#perspective-5 table{font-size:13px}
#perspective-5 td,#perspective-5 th{padding:5px 6px}}
#perspective-5 .table-wrap{overflow-x:auto}
#perspective-5 table{width:auto}
#perspective-5 td,#perspective-5 th{vertical-align:top}
#perspective-5 .choice-figure text{font-family:Georgia,serif}
#perspective-5 .badge{font:600 11px system-ui,sans-serif;text-transform:uppercase;letter-spacing:.07em;color:#657a8c}
#perspective-5 .two-diagrams,#perspective-5 .four-cases{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px 16px;align-items:start;margin:14px auto}
#perspective-5 .mini-case{border:1px solid #dce7ee;border-radius:7px;padding:9px 6px 5px;background:#fcfdfe;text-align:center;min-width:0}
#perspective-5 .mini-case>strong{font:600 14px system-ui,sans-serif;color:var(--navy);display:block}
#perspective-5 .mini-case svg{width:100%;height:auto;max-width:330px;overflow:visible}
#perspective-5 .case-result{display:block;margin-top:-6px;margin-bottom:3px;font:600 12px system-ui,sans-serif}
#perspective-5 .case-result.safe{color:#437a59}
#perspective-5 .case-result.newcycle{color:#b55a3c}
#perspective-5 .skeleton-figure figcaption,#perspective-5 .four-figure figcaption{max-width:720px;margin:10px auto 0}
@media (max-width:500px){#perspective-5 .two-diagrams,#perspective-5 .four-cases{grid-template-columns:1fr}
#perspective-5 .mini-case svg{max-width:355px}}

@media (max-width:700px){#perspective-5 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-5 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-5 mjx-assistive-mml{max-width:100%!important;}
#perspective-5 .math,#perspective-5 .math-display,#perspective-5 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-5 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-5 article,#perspective-5 details,#perspective-5 figure,#perspective-5 .math,#perspective-5 .pz-panel,#perspective-5 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-5 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-5 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-5 .pz-invite,#perspective-5 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-5 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-5 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-5 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-5 .equation,#perspective-5 .display,#perspective-5 .eq,#perspective-5 .math,#perspective-5 .mathdisplay,#perspective-5 .math-display,#perspective-5 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-5 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-6{--navy:#173a59;--ink:#182733;--muted:#657a8c;--blue:#e8f3fc;--orange:#fff0df;--green:#edf7eb;--border:#d8e2e9}
#perspective-6 .topline{font:12px/1.4 system-ui,Arial,sans-serif;color:var(--navy);border-bottom:1px solid var(--border);padding-bottom:10px;display:flex;justify-content:space-between;gap:15px}
#perspective-6 .title{font-size:2.14rem;line-height:1.18;color:var(--navy);margin:24px 0 6px;font-weight:bold}
#perspective-6 .subtitle{font-size:1.11rem;font-style:italic;margin:0}
#perspective-6 .meta{font:12px system-ui,sans-serif;color:var(--muted);margin:11px 0 19px;padding-bottom:14px;border-bottom:2px solid var(--navy)}
#perspective-6 .emkey{color:var(--navy);font-weight:700}
#perspective-6 .theorem{border-left:4px solid var(--navy);background:#f4f9fd;padding:13px 21px;margin:20px 0}
#perspective-6 .eq{overflow-x:auto;padding:2px 0}
#perspective-6 table{border-collapse:collapse;margin:14px auto;text-align:center;min-width:390px}
#perspective-6 td,#perspective-6 th{padding:6px 12px;border-bottom:1px solid #d8e2e9}
#perspective-6 th{color:var(--navy)}
#perspective-6 figure{margin:28px auto;text-align:center}
#perspective-6 figure svg{width:100%;height:auto;max-width:860px}
#perspective-6 figcaption{font-size:.88rem;color:var(--muted);font-style:italic;line-height:1.48}
#perspective-6 .refs{border-top:1px solid var(--border);margin-top:35px;padding-top:16px;color:#3a4a58;font-size:.91rem}
#perspective-6 .refs h2{font-size:1.16rem;margin-top:6px}
#perspective-6 .pz-invite{display:block;width:100%;border:1px solid #9ac7e6;border-radius:6px;background:var(--blue);text-align:left;color:#154c77;padding:13px 16px;margin:17px 0 6px;font:600 15px/1.5 system-ui,Arial,sans-serif;cursor:pointer}
#perspective-6 .pz-panel[hidden]{display:none}
#perspective-6 .pz-panel{border:1px solid #c8d8e4;border-radius:8px;overflow:hidden;margin:0 0 18px}
#perspective-6 .pz-band{padding:14px 19px;border-bottom:2px solid #fff}
#perspective-6 .pz-band h3{font:700 14px/1.4 system-ui,sans-serif;margin:0 0 7px}
#perspective-6 .pz-band p{margin:7px 0}
#perspective-6 .pz-blue{background:var(--blue)}
#perspective-6 .pz-orange{background:var(--orange)}
#perspective-6 .pz-green{background:var(--green)}
#perspective-6 details summary{cursor:pointer;font:700 14px/1.4 system-ui,sans-serif}
#perspective-6 .pz-full-btn{font:700 14px/1.4 system-ui,sans-serif;border:0;padding:5px 0;background:transparent;text-align:left;cursor:pointer;color:#17623d}
#perspective-6 .pz-full-btn:disabled{cursor:not-allowed;color:#79877b}
@media (max-width:650px){#perspective-6 .title{font-size:1.71rem}
#perspective-6 .topline{font-size:10px}
#perspective-6 table{min-width:0;width:100%}
#perspective-6 td,#perspective-6 th{padding:5px}}
@media print{#perspective-6 .pz-invite,#perspective-6 .pz-panel{display:none!important}}

@media (max-width:700px){#perspective-6 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-6 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-6 mjx-assistive-mml{max-width:100%!important;}
#perspective-6 .math,#perspective-6 .math-display,#perspective-6 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-6 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-6 article,#perspective-6 details,#perspective-6 figure,#perspective-6 .math,#perspective-6 .pz-panel,#perspective-6 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-6 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-6 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-6 .pz-invite,#perspective-6 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-6 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-6 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-6 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-6 .equation,#perspective-6 .display,#perspective-6 .eq,#perspective-6 .math,#perspective-6 .mathdisplay,#perspective-6 .math-display,#perspective-6 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-6 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-7{--navy:#173a59;--ink:#233746;--muted:#657a8c;--line:#d7e3ec;--pale:#f1f7fa;--green:#437a59;--orange:#b55a3c}
#perspective-7 .brand,#perspective-7 .eyebrow{font:600 12px/1.5 system-ui,sans-serif;color:var(--navy);letter-spacing:.08em;text-transform:uppercase}
#perspective-7 .eyebrow{margin-top:10px;letter-spacing:0;color:var(--muted);text-transform:none;font-weight:400}
#perspective-7 .subtitle{font-size:19px;font-style:italic;margin:0;color:#4c6579}
#perspective-7 .lead{font-size:17.5px}
#perspective-7 .theorem,#perspective-7 .lemma{padding:12px 18px;background:#f2f7fa;border-left:4px solid var(--navy);margin:20px 0}
#perspective-7 .lemma{border-color:var(--green);background:#f5faf7}
#perspective-7 .emkey{font-weight:bold;color:var(--navy)}
#perspective-7 .mini-note{color:var(--muted);font-size:14px}
#perspective-7 figure{margin:24px auto 22px;max-width:100%;text-align:center}
#perspective-7 figure > svg{max-width:100%;height:auto;display:block;margin:auto}
#perspective-7 figcaption{font-size:14px;line-height:1.5;color:var(--muted);font-style:italic;margin:6px auto 0}
#perspective-7 .pz-invite{appearance:none;width:100%;text-align:left;background:#eaf5fc;border:1px solid #bcd8ea;border-radius:7px;color:#164b76;padding:12px 16px;font:600 15px/1.45 system-ui,sans-serif;cursor:pointer;margin:14px 0 9px}
#perspective-7 .pz-invite:hover{background:#dff0fa}
#perspective-7 .pz-invite:focus-visible,#perspective-7 .pz-full-btn:focus-visible{outline:3px solid #267fba;outline-offset:3px}
#perspective-7 .pz-panel{border:1px solid #dbe6ec;border-radius:10px;padding:12px;margin-bottom:18px;background:#fbfdfe}
#perspective-7 .pz-band{border-radius:6px;padding:13px 16px;margin:7px 0}
#perspective-7 .pz-band h3{font:700 14px system-ui,sans-serif;margin:0 0 5px}
#perspective-7 .pz-band p{margin:6px 0}
#perspective-7 .pz-blue{background:#e8f3fc}
#perspective-7 .pz-orange{background:#fff1e2}
#perspective-7 .pz-green{background:#e7f6e9}
#perspective-7 .pz-panel details summary{font:700 14px system-ui,sans-serif;cursor:pointer}
#perspective-7 .pz-full-btn{border:0;padding:0;background:transparent;font:700 14px system-ui,sans-serif;color:#24613e;cursor:pointer}
#perspective-7 .pz-full-btn:disabled{opacity:.48;cursor:not-allowed}
#perspective-7 .pz-answer[hidden],#perspective-7 .pz-panel[hidden]{display:none}
#perspective-7 .references ol{padding-left:1.5em;font-size:15px;line-height:1.5}
#perspective-7 .references li{margin:8px 0}
#perspective-7 .references a,#perspective-7 .mini-note a{color:#1a5885}
#perspective-7 .mathscroll{overflow-x:auto;overflow-y:hidden}
@media (max-width:680px){#perspective-7 .brand{font-size:11px}}

@media (max-width:700px){#perspective-7 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-7 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-7 mjx-assistive-mml{max-width:100%!important;}
#perspective-7 .math,#perspective-7 .math-display,#perspective-7 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-7 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-7 article,#perspective-7 details,#perspective-7 figure,#perspective-7 .math,#perspective-7 .pz-panel,#perspective-7 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-7 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-7 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-7 .pz-invite,#perspective-7 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-7 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-7 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-7 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-7 .equation,#perspective-7 .display,#perspective-7 .eq,#perspective-7 .math,#perspective-7 .mathdisplay,#perspective-7 .math-display,#perspective-7 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-7 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
#perspective-8{--navy:#173a59;--ink:#253a49;--muted:#657b8b;--line:#d7e3ec;--pale:#f1f7fa;--orange:#a75e33}
#perspective-8 .brand,#perspective-8 .eyebrow{font:600 12px/1.5 system-ui,sans-serif;color:var(--navy);letter-spacing:.08em;text-transform:uppercase}
#perspective-8 .eyebrow{margin-top:10px;color:var(--muted);text-transform:none;letter-spacing:0;font-weight:400}
#perspective-8 .subtitle{font-size:18.5px;font-style:italic;color:#526b7c;margin:0}
#perspective-8 .lead{font-size:17.4px}
#perspective-8 .emkey{font-weight:bold;color:var(--navy)}
#perspective-8 .theorem{border-left:4px solid var(--navy);background:var(--pale);padding:13px 17px;margin:20px 0}
#perspective-8 figure{margin:24px auto;text-align:center}
#perspective-8 figure>svg{max-width:100%;width:100%;height:auto;display:block}
#perspective-8 figcaption{font-size:14px;line-height:1.6;color:var(--muted);margin-top:9px}
#perspective-8 .pz-invite{display:block;width:100%;text-align:left;cursor:pointer;border:1px solid #b7d2e2;background:#eaf4fa;border-radius:7px;color:#164d78;padding:13px 17px;font:600 15px/1.6 system-ui,sans-serif;margin:19px 0 8px}
#perspective-8 .pz-invite:hover,#perspective-8 .pz-invite:focus-visible{background:#dceefa;outline:2px solid #8bbbd8;outline-offset:2px}
#perspective-8 .pz-panel{border:1px solid #cbdce7;border-radius:8px;overflow:hidden;margin-bottom:18px}
#perspective-8 .pz-panel[hidden]{display:none}
#perspective-8 .pz-band{padding:12px 16px}
#perspective-8 .pz-blue{background:#eaf4fa;border-left:5px solid #287ab2}
#perspective-8 .pz-orange{background:#fff1e3;border-top:1px solid #f3d4b6;border-left:5px solid var(--orange)}
#perspective-8 .pz-band h3{font:700 14px/1.4 system-ui,sans-serif}
#perspective-8 .pz-band p{margin:7px 0;font-size:15.5px}
#perspective-8 .pz-band summary{cursor:pointer;font:700 14px/1.5 system-ui,sans-serif;color:#82440d}
#perspective-8 .references ol{padding-left:25px;font-size:15px}
#perspective-8 .math-centered{text-align:center}
@media (max-width:680px){#perspective-8 .pz-invite{font-size:14px}
#perspective-8 mjx-container[display="true"]{overflow-x:auto;overflow-y:hidden;padding:4px 0}}

@media (max-width:700px){#perspective-8 mjx-container[display="true"]{display:block!important;width:100%!important;max-width:100%!important;overflow-x:auto!important;overflow-y:hidden!important;box-sizing:border-box;min-width:0;}
#perspective-8 mjx-container:not([display="true"]){max-width:100%;overflow-x:auto;overflow-y:hidden;vertical-align:middle;}
#perspective-8 mjx-assistive-mml{max-width:100%!important;}
#perspective-8 .math,#perspective-8 .math-display,#perspective-8 .math-centered{overflow-x:auto;max-width:100%;}
#perspective-8 mjx-container:not([display="true"]){display:inline-block!important;}
#perspective-8 article,#perspective-8 details,#perspective-8 figure,#perspective-8 .math,#perspective-8 .pz-panel,#perspective-8 .pz-body{min-width:0;max-width:100%;box-sizing:border-box;}
#perspective-8 table{display:block;max-width:100%;overflow-x:auto;}
#perspective-8 svg:not(mjx-container svg){max-width:100%;height:auto;}
#perspective-8 .pz-invite,#perspective-8 .pz-invitation{max-width:100%;white-space:normal;overflow-wrap:anywhere;}}
@media (max-width:700px){#perspective-8 mjx-container{min-width:0!important;max-width:100%!important;box-sizing:border-box!important;}
#perspective-8 mjx-container[display="true"]{min-width:0!important;max-width:100%!important;width:100%!important;overflow:auto!important;}
#perspective-8 mjx-container:not([display="true"]){min-width:0!important;max-width:100%!important;overflow:auto!important;}
#perspective-8 .equation,#perspective-8 .display,#perspective-8 .eq,#perspective-8 .math,#perspective-8 .mathdisplay,#perspective-8 .math-display,#perspective-8 .math-centered{min-width:0!important;max-width:100%!important;overflow-x:auto!important;}
#perspective-8 mjx-assistive-mml{min-width:0!important;max-width:100%!important;}}
.cayley-perspective{margin-top:3rem;scroll-margin-top:1rem}.cayley-perspective h2{border-top:1px solid #ddd;padding-top:1rem}.cayley-perspective svg{max-width:100%;height:auto}.cayley-perspective [hidden]{display:none!important}.cayley-perspective .math,.cayley-perspective mjx-container[display="true"]{overflow-x:auto;max-width:100%}.cayley-perspective table{max-width:100%}.cayley-back{text-align:right;font-size:.9em}.cayley-perspective .table-wrap{overflow-x:auto}.cayley-perspective figure{max-width:100%}.cayley-perspective button{max-width:100%;white-space:normal}.cayley-perspective .theorem,.cayley-perspective .callout,.cayley-perspective .lemma{background:transparent;border-left:3px solid #d3d3d3;padding:.6em 1em}.cayley-perspective h3{margin-top:1.6em}.cayley-perspective .references ol{overflow-wrap:anywhere}

/* Entry-0012: two consistent emphasis colors across all eight perspectives.
   Formal mathematical statements: greenboard. Other emphasis: light gray.
   The three-stage PZoom palette and diagram markings are unchanged. */
:is(#perspective-1,#perspective-2,#perspective-3,#perspective-4,#perspective-5,#perspective-6,#perspective-7,#perspective-8) :is(.theorem,.lemma,.callout) {
  background-color:#41675A;
  border-left:4px solid #678E78;
  color:#FAFAF5;
  color-scheme:dark;
}
:is(#perspective-1,#perspective-2,#perspective-3,#perspective-4,#perspective-5,#perspective-6,#perspective-7,#perspective-8) :is(.theorem,.lemma,.callout) :is(strong,em,p,div,mjx-container) {
  color:inherit!important;
}

:is(#perspective-1,#perspective-2,#perspective-3,#perspective-4,#perspective-5,#perspective-6,#perspective-7,#perspective-8) :is(.direction,.application) {
  background-color:#f2f2f2;
  border-left:4px solid #858585;
}
:is(#perspective-1,#perspective-2,#perspective-3,#perspective-4,#perspective-5,#perspective-6,#perspective-7,#perspective-8) .mini-case {
  background-color:#f2f2f2;
  border-color:#c8c8c8;
}

/* Entry-0012 mathematics: natural height, one horizontal scroll area when needed.
   Padding accommodates the height and depth of MathJax glyphs and equation tags. */
body:has(#perspective-1) .cayley-perspective :is(.math,.mathscroll,.equation,.display,.eq,.mathdisplay,.math-display,.math-centered) {
  height:auto!important;
  max-height:none!important;
  min-height:0!important;
  max-width:100%;
  overflow:visible!important;
}
body:has(#perspective-1) mjx-container[display="true"] {
  display:block!important;
  height:auto!important;
  max-height:none!important;
  min-height:0!important;
  max-width:100%!important;
  min-width:0!important;
  overflow-x:auto!important;
  overflow-y:hidden!important;
  box-sizing:border-box!important;
  padding-block:.5em!important;
}
body:has(#perspective-1) mjx-container:not([display="true"]) {
  overflow:visible!important;
  max-height:none!important;
}
</style>

<section class="cayley-perspective" id="perspective-1" markdown="0">
<h2>I. Prüfer sequences: a bijective proof</h2>
<div class="theorem"><strong>Theorem (Cayley–Prüfer).</strong> For $n\ge 2$, the number of labeled trees on $[n]=\{1,\ldots,n\}$ is $$\boxed{|\mathcal T_n|=n^{n-2}}.$$</div>
<p>We construct two explicit maps and prove that each is an inverse of the other. For any finite ordered vertex set $V$, put</p>
$$\mathcal T(V)=\{\text{trees on }V\},\qquad \mathcal W(V)=V^{|V|-2}.$$
<p><strong>Encoding $f_V:\mathcal T(V)\to\mathcal W(V)$.</strong> Repeatedly delete the smallest leaf, recording its neighbor. Stop when two vertices remain. The sequence of $|V|-2$ recorded labels forms $f_V(T)$.</p>
<p>For a word $P=(a_1,\ldots,a_r)$, define its support by</p>$$\boxed{\operatorname{supp}(P)=\{a_1,\ldots,a_r\},\qquad\operatorname{supp}(())=\varnothing.}$$<p><strong>Decoding $g_V:\mathcal W(V)\to\mathcal T(V)$.</strong> Given $P=(a_1,\ldots,a_{m-2})$, where $m=|V|$, initialize $V_1=V$, $E_0=\varnothing$, and, for $i=1,\dots,m-2$, set</p>
$$\boxed{\begin{aligned}P_i&amp;=(a_i,\ldots,a_{m-2}),\\ v_i&amp;=\min(V_i\setminus\operatorname{supp}(P_i)),\\ E_i&amp;=E_{i-1}\cup\{\{v_i,a_i\}\},\\ V_{i+1}&amp;=V_i\setminus\{v_i\}.\end{aligned}}$$
<div><p>Join the final two vertices; denote the resulting graph by $g_V(P)$.</p><details aria-label="PZoom graduated discovery" class="pzoom-ladder" id="cayley-1-pz-decoding">
<summary class="pz-invitation">PZoom · Can the decoding algorithm ever get stuck?</summary>
<div class="pz-panel"><section class="pz-stage pz-think"><div class="pz-stage-label">1 · Pause and think</div><p>At each decoding step, we select $v_i=\min(V_i\setminus\operatorname{supp}(P_i))$. Why must this set be nonempty?</p><p>Can we also be sure that the edge $\{v_i,a_i\}$ has two distinct endpoints?</p></section>
<details class="pz-stage pz-hint" id="cayley-1-pz-decoding-hint"><summary class="pz-trigger"><span>2 · Optional hint</span></summary><div class="pz-body"><p>Compare the number of available vertices with the length of the remaining word. How many available vertices must be absent from the word?</p></div></details>
<section class="pz-stage pz-explanation"><button aria-controls="cayley-1-pz-decoding-full" aria-describedby="cayley-1-pz-decoding-unlock" aria-expanded="false" class="pz-trigger" disabled="" id="cayley-1-pz-decoding-full-toggle" type="button"><span>3 · Full explanation</span></button>
<span class="pz-sr-only" id="cayley-1-pz-decoding-unlock">Open the optional hint before viewing the full explanation.</span><div class="pz-body" hidden="" id="cayley-1-pz-decoding-full"><p>The invariant $\operatorname{supp}(P_i)\subseteq V_i$ is true initially and persists: the chosen $v_i$ does not occur in $P_i$, hence does not occur in the suffix $P_{i+1}$.</p><p>Since $|P_i|=|V_i|-2$, at least two labels of $V_i$ are absent from $P_i$. Consequently, $v_i$ exists. Also $a_i\in\operatorname{supp}(P_i)$ whereas $v_i\notin\operatorname{supp}(P_i)$, so $a_i\ne v_i$. The decoder can proceed to the final pair.</p></div></section></div></details><p>The construction is well-defined because at each step</p>$$\operatorname{supp}(P_i)\subseteq V_i,\quad |P_i|=|V_i|-2\quad\Longrightarrow\quad |V_i\setminus\operatorname{supp}(P_i)|\ge2.$$<p>Thus $v_i$ exists and $a_i\ne v_i$ remains available. Each selected vertex is joined to a vertex that survives longer; the final pair is joined. The graph is connected with $m-1$ edges, hence is a tree.</p></div>
<p><strong>Degree lemma (encoding).</strong> With $\nu_x(P)=|\{i:a_i=x\}|$,</p>
$$\boxed{\deg_T(x)=1+\nu_x(f_V(T))}\tag{1}$$
<p>Every time a neighboring leaf is removed, $x$ is recorded and its degree drops by one. This continues until $x$ has degree one, at its own deletion or as a member of the last pair.</p>
<p><strong>Degree lemma (decoding).</strong> For every $P\in\mathcal W(V)$ and $x\in V$,</p>$$\boxed{\deg_{g_V(P)}(x)=1+\nu_x(P)}\tag{2}$$
<p>Indeed, each occurrence of $x=a_i$ creates one edge incident to $x$. One additional incident edge is created when $x=v_i$, or when $x$ belongs to the final pair. Since a vertex is removed at most once and cannot be used after its removal, these edges are distinct and account for all edges incident to $x$.</p>
<h3>Encoding and decoding, in diagrams</h3>
<p>Take the tree $T$ on $[6]$ with $E(T)=\{14,34,42,26,56\}$, where $ij:=\{i,j\}$. The two diagram sequences mirror each other: encoding is read left to right, decoding right to left, continuing to the next row. The diagrams keep the same vertex positions; the highlighted edge is the edge currently removed or inserted.</p>
<h4>Encoding → erase a leaf and record its neighbor</h4><p class="direction">Read left → right in each row, then proceed to the next row.</p>
<div class="sequence"><figure class="panel"><figcaption>Start: the complete tree</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="plain" x1="34" x2="88" y1="28" y2="72"></line>
<line class="plain" x1="34" x2="88" y1="116" y2="72"></line>
<line class="plain" x1="88" x2="151" y1="72" y2="72"></line>
<line class="plain" x1="151" x2="214" y1="72" y2="72"></line>
<line class="plain" x1="214" x2="277" y1="72" y2="72"></line>
<g class="alive"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="alive"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 1: erase 1; write 4</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="hot" x1="34" x2="88" y1="28" y2="72"></line>
<line class="plain" x1="34" x2="88" y1="116" y2="72"></line>
<line class="plain" x1="88" x2="151" y1="72" y2="72"></line>
<line class="plain" x1="151" x2="214" y1="72" y2="72"></line>
<line class="plain" x1="214" x2="277" y1="72" y2="72"></line>
<g class="marked"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="marked"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 2: erase 3; write 4</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="hot" x1="34" x2="88" y1="116" y2="72"></line>
<line class="plain" x1="88" x2="151" y1="72" y2="72"></line>
<line class="plain" x1="151" x2="214" y1="72" y2="72"></line>
<line class="plain" x1="214" x2="277" y1="72" y2="72"></line>
<g class="ghost"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="marked"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="marked"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 3: erase 4; write 2</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="hot" x1="88" x2="151" y1="72" y2="72"></line>
<line class="plain" x1="151" x2="214" y1="72" y2="72"></line>
<line class="plain" x1="214" x2="277" y1="72" y2="72"></line>
<g class="ghost"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="ghost"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="marked"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="marked"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 4: erase 2; write 6</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="hot" x1="151" x2="214" y1="72" y2="72"></line>
<line class="plain" x1="214" x2="277" y1="72" y2="72"></line>
<g class="ghost"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="ghost"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="ghost"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="marked"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="marked"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Finish: vertices 5 and 6 remain</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="plain" x1="214" x2="277" y1="72" y2="72"></line>
<g class="ghost"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="ghost"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="ghost"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="ghost"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
</div>
<table><thead><tr><th>Step</th><th>Leaf erased</th><th>Label recorded</th><th>Word recorded so far</th></tr></thead><tbody><tr><td>1</td><td>1</td><td>4</td><td>$(4)$</td></tr><tr><td>2</td><td>3</td><td>4</td><td>$(4,4)$</td></tr><tr><td>3</td><td>4</td><td>2</td><td>$(4,4,2)$</td></tr><tr><td>4</td><td>2</td><td>6</td><td>$(4,4,2,6)$</td></tr></tbody></table>
$$\boxed{f_{[6]}(T)=(4,4,2,6).}$$
<h4>← Decoding: insert edges in the same order</h4><p class="direction">Read right ← left in each row, then proceed to the next row.</p>
<div class="sequence mirror-sequence">
<figure class="panel"><figcaption>Start: no edges</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<g class="alive"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="alive"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 1: add 14</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="hot" x1="34" x2="88" y1="28" y2="72"></line>
<g class="marked"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="marked"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 2: add 34</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="plain" x1="34" x2="88" y1="28" y2="72"></line>
<line class="hot" x1="34" x2="88" y1="116" y2="72"></line>
<g class="alive"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="marked"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="marked"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 3: add 42</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="plain" x1="34" x2="88" y1="28" y2="72"></line>
<line class="plain" x1="34" x2="88" y1="116" y2="72"></line>
<line class="hot" x1="88" x2="151" y1="72" y2="72"></line>
<g class="alive"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="marked"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="marked"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="alive"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Step 4: add 26</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="plain" x1="34" x2="88" y1="28" y2="72"></line>
<line class="plain" x1="34" x2="88" y1="116" y2="72"></line>
<line class="plain" x1="88" x2="151" y1="72" y2="72"></line>
<line class="hot" x1="151" x2="214" y1="72" y2="72"></line>
<g class="alive"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="alive"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="marked"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="marked"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="alive"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
<figure class="panel"><figcaption>Finish: join 5 and 6</figcaption><svg aria-hidden="true" role="img" viewbox="0 0 315 147">
<line class="plain" x1="34" x2="88" y1="28" y2="72"></line>
<line class="plain" x1="34" x2="88" y1="116" y2="72"></line>
<line class="plain" x1="88" x2="151" y1="72" y2="72"></line>
<line class="plain" x1="151" x2="214" y1="72" y2="72"></line>
<line class="hot" x1="214" x2="277" y1="72" y2="72"></line>
<g class="alive"><circle cx="34" cy="28" r="16"></circle><text x="34" y="28">1</text></g>
<g class="alive"><circle cx="34" cy="116" r="16"></circle><text x="34" y="116">3</text></g>
<g class="alive"><circle cx="88" cy="72" r="16"></circle><text x="88" y="72">4</text></g>
<g class="alive"><circle cx="151" cy="72" r="16"></circle><text x="151" y="72">2</text></g>
<g class="marked"><circle cx="214" cy="72" r="16"></circle><text x="214" y="72">6</text></g>
<g class="marked"><circle cx="277" cy="72" r="16"></circle><text x="277" y="72">5</text></g>
</svg></figure>
</div>
<div style="overflow-x:auto"><table><thead><tr><th>Step</th><th>Current word (CW)</th><th>Labels absent from CW</th><th>Chosen $v_i$</th><th>Edge added</th></tr></thead><tbody><tr><td>1</td><td>$(4,4,2,6)$</td><td>1, 3, 5</td><td>1</td><td>14</td></tr><tr><td>2</td><td>$(4,2,6)$</td><td>3, 5</td><td>3</td><td>34</td></tr><tr><td>3</td><td>$(2,6)$</td><td>4, 5</td><td>4</td><td>42</td></tr><tr><td>4</td><td>$(6)$</td><td>2, 5</td><td>2</td><td>26</td></tr><tr><td>Final</td><td>$()$</td><td>5, 6</td><td>—</td><td>56</td></tr></tbody></table></div><p style="font-size:.85rem;color:#557487">Absent labels are taken from the vertices still available. At the final step, the word is empty and the two remaining vertices are joined.</p>
<h3>Proof that the two maps are inverses</h3>
<p>Equations (1) and (2) give the common mechanism:</p>
$$\boxed{\begin{aligned}\operatorname{Leaves}(T)&amp;=V\setminus\operatorname{supp}(f_V(T)),\\\operatorname{Leaves}(g_V(P))&amp;=V\setminus\operatorname{supp}(P).\end{aligned}}\tag{3}$$
<p>Induct on $m=|V|$. For $m=2$, both maps associate the unique edge and the empty word.</p>
<h4>Left inverse: $g_V\circ f_V=\operatorname{id}_{\mathcal T(V)}$</h4>
<p>Let $T\in\mathcal T(V)$, $P=f_V(T)=(a_1,P')$. By (3),</p>
$$v=\min(V\setminus\operatorname{supp}(P)).$$
<p>The first encoding step removes $v$ and records its neighbor $a_1$. Deleting $v$ produces the tree $T-v$ on $V'=V\setminus\{v\}$. Hence $f_V(T)=(a_1,f_{V'}(T-v))$. Decoding reconstructs that edge and then decodes the suffix. By induction,</p>$$\begin{aligned}E\bigl(g_V(f_V(T))\bigr)&amp;=\{\{v,a_1\}\}\cup E\bigl(g_{V'}(f_{V'}(T-v))\bigr)\\&amp;=\{\{v,a_1\}\}\cup E(T-v)=E(T).\end{aligned}\tag{4}$$<p>Both trees have vertex set $V$, so $g_V(f_V(T))=T$.</p><h4>Right inverse: $f_V\circ g_V=\operatorname{id}_{\mathcal W(V)}$</h4>
<p>Let $P=(a_1,P')$, $T=g_V(P)$, $v=\min(V\setminus\operatorname{supp}(P))$. By (3), $v$ is the smallest leaf of $T$. Its neighbor is $a_1$, and $T-v=g_{V'}(P')$. By induction,</p>
$$\begin{aligned}f_V(g_V(P))&amp;=(a_1,f_{V'}(g_{V'}(P')))\\&amp;=(a_1,P')=P.\end{aligned}\tag{5}$$
<p>The two identities prove the bijection:</p>
$$\boxed{g_V\circ f_V=\operatorname{id}_{\mathcal T(V)},\qquad f_V\circ g_V=\operatorname{id}_{\mathcal W(V)}.}$$
$$\boxed{|\mathcal T_n|=|[n]^{n-2}|=n^{n-2}.}$$
<details aria-label="PZoom graduated discovery" class="pzoom-ladder" id="cayley-1-pz-order">
<summary class="pz-invitation">PZoom · How much information is lost when we forget the order of a Prüfer word?</summary>
<div class="pz-panel"><section class="pz-stage pz-think"><div class="pz-stage-label">1 · Pause and think</div><p>Consider $P=(4,4,2,6)$ and $Q=(4,2,4,6)$. They have the same label multiplicities. What can you conclude about the degrees of the corresponding trees? Are the trees necessarily identical?</p><p>Try decoding both words.</p></section>
<details class="pz-stage pz-hint" id="cayley-1-pz-order-hint"><summary class="pz-trigger"><span>2 · Optional hint</span></summary><div class="pz-body"><p>The degree formula determines the degrees from multiplicities, but the decoding algorithm reads labels in order. Compare the first two decoding steps.</p></div></details>
<section class="pz-stage pz-explanation"><button aria-controls="cayley-1-pz-order-full" aria-describedby="cayley-1-pz-order-unlock" aria-expanded="false" class="pz-trigger" disabled="" id="cayley-1-pz-order-full-toggle" type="button"><span>3 · Full explanation</span></button>
<span class="pz-sr-only" id="cayley-1-pz-order-unlock">Open the optional hint before viewing the full explanation.</span><div class="pz-body" hidden="" id="cayley-1-pz-order-full"><p>Both words give the same degree vector $(1,2,1,3,1,2)$, but their trees have different edges:</p><div class="math">$$\begin{aligned}E(g_{[6]}(P))&amp;=\{14,34,24,26,56\},\\E(g_{[6]}(Q))&amp;=\{14,23,24,46,56\}.\end{aligned}$$</div><p>The second decoding edge is $34$ for $P$, but $23$ for $Q$. <strong>The insight:</strong> multiplicities fix vertex degrees; the complete ordered word fixes the tree.</p></div></section></div></details>
<details aria-label="PZoom graduated discovery" class="pzoom-ladder" id="cayley-1-pz-degrees">
<summary class="pz-invitation">PZoom · Can Prüfer’s bijection count trees with prescribed vertex degrees?</summary>
<div class="pz-panel"><section class="pz-stage pz-think"><div class="pz-stage-label">1 · Pause and think</div><p>Suppose the degrees of a labeled tree are prescribed as $d_1,\ldots,d_n$, with $d_i\ge1$ and $\sum_i d_i=2n-2$. What must the corresponding Prüfer word look like?</p><p>How many such words, and therefore trees, are possible?</p></section>
<details class="pz-stage pz-hint" id="cayley-1-pz-degrees-hint"><summary class="pz-trigger"><span>2 · Optional hint</span></summary><div class="pz-body"><p>The label $i$ occurs exactly $d_i-1$ times. How many distinct arrangements are there of a word with those repeated labels?</p></div></details>
<section class="pz-stage pz-explanation"><button aria-controls="cayley-1-pz-degrees-full" aria-describedby="cayley-1-pz-degrees-unlock" aria-expanded="false" class="pz-trigger" disabled="" id="cayley-1-pz-degrees-full-toggle" type="button"><span>3 · Full explanation</span></button>
<span class="pz-sr-only" id="cayley-1-pz-degrees-unlock">Open the optional hint before viewing the full explanation.</span><div class="pz-body" hidden="" id="cayley-1-pz-degrees-full"><p>The Prüfer word has length $n-2$, and label $i$ must occur exactly $d_i-1$ times. Indeed, $\sum_i(d_i-1)=n-2$. The multinomial count of distinct words is</p><div class="math">$$\boxed{\#\{T:\deg_T(i)=d_i\ (1\le i\le n)\}=\frac{(n-2)!}{\prod_{i=1}^n(d_i-1)!}.}$$</div><p>Because encoding is a bijection, this is precisely the number of labeled trees with the prescribed degrees. <strong>The insight:</strong> a structural problem about trees becomes a word-arrangement problem. For $(1,2,1,3,1,2)$, the formula gives $4!/(2!)=12$ trees.</p></div></section></div></details>
<p class="note">Editorial note. The complete proof and both diagram sequences are shared with the PDF. The optional HTML-only PZoom features encourage discovery without supplying any logically necessary step. Proofs, with the reasons behind each step.</p>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-2" markdown="0">
<h2>II. Pitman: grow a rooted forest</h2>
<p><span class="key">Central idea.</span> Rather than count trees directly, count the <em>histories</em> by which one rooted forest grows into a rooted tree. Every terminal tree turns out to have the same number of histories.</p>
<p><span class="key">Double counting.</span> A fundamental method of combinatorial enumeration is to count the same finite set of objects in two different ways and equate the results. Pitman’s proof illustrates this method by counting construction histories in two ways: first by successively adding arcs to a given rooted forest, and then by deleting arcs from rooted spanning trees to recover that forest.</p>
<div class="theorem"><strong>Theorem (Pitman’s rooted-forest extension identity).</strong> Let $F_k$ be a rooted forest on $[n]=\{1,\ldots,n\}$ with $k$ components. Let $N(F_k)$ be the number of rooted spanning trees on $[n]$ that extend $F_k$, preserving its arcs. Then
<div class="math">$$\boxed{N(F_k)=n^{k-1}.}$$</div>
In particular, the number of unrooted labeled trees is $n^{n-2}$ for $n\ge2$.</div>
<p><span class="key">Convention.</span> Orient every edge <em>away from its component root</em>. A root has indegree $0$ and every other vertex has indegree $1$. Let $A(G)$ denote the arcs (directed edges) of a rooted forest $G$, and define</p>
<div class="math">$$\mathcal R(F_k)=\{R:\;R\text{ is a rooted spanning tree on }[n],\ A(F_k)\subseteq A(R)\},\quad N(F_k)=|\mathcal R(F_k)|.$$</div>
<p>The numbers of arcs in $R$ and $F_k$ are $n-1$ and $(n-1)-(k-1)=n-k$, respectively. Write $\mathcal T_n$ for the set of unrooted labeled trees on $[n]$.</p>
<h3>1. Count construction histories forward</h3>
<p>A <em>history</em> is a chain</p>
<div class="math">$$F_k\longrightarrow F_{k-1}\longrightarrow\cdots\longrightarrow F_1=R,\qquad F_j\text{ has }j\text{ rooted components},$$</div>
<p>where $F_k$ is fixed, while intermediate $F_j$ may vary, and an insertion consists of choosing $u\in[n]$, then choosing the root $v$ of a component $C\ne C(u)$, and inserting $u\to v$:</p>
<div class="math">$$\boxed{u\in[n],\quad v=\operatorname{root}(C),\ C\ne C(u),\quad\text{insert }u\to v.}\tag{1}$$</div>
<p>The edge joins different components, so no cycle arises. The head $v$ ceases to be a root; the root of $C(u)$ becomes the root of the merged component. Thus every such insertion is valid.</p>
<p>With $j$ components, there are $j-1$ possible target roots for each of the $n$ choices of $u$:</p>
<div class="math">$$\boxed{\#\{\text{admissible insertions from }F_j\}=n(j-1).}\tag{2}$$</div>
<p>Hence the number of histories starting from $F_k$ is</p>
<div class="math">$$\boxed{|\mathcal H(F_k)|=\prod_{j=2}^{k}n(j-1)=n^{k-1}(k-1)!.}\tag{3}$$</div>
<details class="pzoom"><summary>PZoom: Why does the count not depend on the component sizes?</summary><p>If the components have sizes $s_1,\ldots,s_j$, there are $s_i(j-1)$ choices with $u$ in component $i$. Summing gives</p><div class="math">$$\sum_{i=1}^j s_i(j-1)=(j-1)\sum_{i=1}^j s_i=n(j-1).$$</div><p>Neither component sizes nor shapes enter the count.</p></details>
<h3>2. Count the same histories from their terminal tree</h3>
<p>Fix a terminal rooted tree $R\in\mathcal R(F_k)$. The additional arcs are</p>
<div class="math">$$B_R:=A(R)\setminus A(F_k),\qquad |B_R|=(n-1)-(n-k)=k-1.\tag{4}$$</div>
<details aria-label="PZoom: How many construction histories lead to a fixed rooted tree?" class="pzoom-ladder" id="cayley-2-pz-factorial">
<summary class="pz-invitation">PZoom · Can you discover how many histories lead to a fixed terminal tree $R$?</summary>
<div class="pz-panel">
<section aria-labelledby="cayley-2-pz-factorial-think" class="pz-stage pz-think">
<div class="pz-stage-label" id="cayley-2-pz-factorial-think">1 · Pause and think</div>
<p>The fixed terminal tree $R$ contains exactly $k-1$ arcs not in $F_k$. How many different construction histories lead from $F_k$ to $R$?</p>
<p>Try working <em>backward</em> from $R$.</p>
</section>
<details class="pz-stage pz-hint" id="cayley-2-pz-factorial-hint">
<summary class="pz-trigger"><span>2 · Optional hint</span></summary>
<div class="pz-body">
<p>Suppose you delete an arc $u\to v$ belonging to $B_R$. Which vertex becomes the root of the separated component?</p>
<p><strong>Could you have chosen a different arc of $B_R$ to delete first?</strong></p>
</div>
</details>
<section aria-label="Full explanation" class="pz-stage pz-explanation">
<button aria-controls="cayley-2-pz-factorial-full" aria-describedby="cayley-2-pz-factorial-unlock" aria-expanded="false" class="pz-trigger" disabled="" id="cayley-2-pz-factorial-full-toggle" type="button"><span>3 · Full explanation</span></button>
<span class="pz-sr-only" id="cayley-2-pz-factorial-unlock">Open the optional hint to make the full explanation available.</span>
<div class="pz-body" hidden="" id="cayley-2-pz-factorial-full">
<p>Deleting $u\to v$ from a rooted tree oriented away from its root produces two rooted trees. The component containing $u$ retains the original root; $v$ becomes the root of the detached component.</p>
<p>Thus the $k-1$ arcs of $B_R$ can be deleted <em>in any order</em>. The resulting forests all retain the arcs of $F_k$, and deleting all of $B_R$ leaves exactly $F_k$. Reversing any deletion order yields a valid construction history from $F_k$ to $R$.</p>
<p>Every history ending at $R$ determines a unique ordering of these added arcs, and distinct orderings give distinct histories. Therefore</p>
<div class="math">$$\boxed{\bigl|\operatorname{end}^{-1}(R)\bigr|=(k-1)!.}$$</div>
<p><strong>The insight:</strong> The final tree fixes <em>which</em> arcs were added, but it does not fix <em>their order</em>; every ordering is possible.</p>
</div>
</section>
</div>
</details>
<p><span class="fact">Key observation.</span> Deleting an arc $u\to v$ from a rooted tree whose edges point away from its root produces <em>two rooted trees</em>: the component containing $u$ retains the original root, while the component containing $v$ has root $v$.</p>
<p>Indeed, each nonroot vertex has indegree 1 (exactly one arc directed into it). Deleting $u\to v$ changes only the indegree of $v$ from 1 to 0; the remaining edge directions are unchanged.</p>
<p>We may therefore delete the $k-1$ arcs of $B_R$ <em>in any order</em>. Every intermediate graph is a rooted forest containing all the arcs of $F_k$. After deleting every arc outside $F_k$, the resulting forest is precisely $F_k$.</p>
<p>Reversing the deletions gives a valid construction history: each reinserted arc $u\to v$ joins two components, with $v$ the root of the component it enters. Conversely, every history ending at $R$ gives an order of deletions. Therefore</p>
<div class="math">$$\boxed{|\{H\in\mathcal H(F_k):\operatorname{end}(H)=R\}|=(k-1)!.}\tag{5}$$</div>
<p>Counting all construction histories ending at the $N(F_k)$ rooted trees $R$ extending $F_k$,</p>
<div class="math">$$|\mathcal H(F_k)|=\sum_{R\in\mathcal R(F_k)}(k-1)!=N(F_k)(k-1)!,\tag{6}$$</div>
<figure class="diagram-fibers" style="margin:22px auto 14px;max-width:830px">
<svg aria-label="One initial rooted forest F sub k at the bottom, all terminal rooted trees at the top. Parallel curved arrows show many histories to each terminal; every endpoint has factorial k minus one histories." role="img" viewbox="0 0 850 300" width="100%" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="cayley-2-fibArrowV2" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3.5"><path d="M0 0 L7 3.5 L0 7 Z" fill="#567994"></path></marker></defs>
<text fill="#173A59" font-family="Georgia,serif" font-size="19" text-anchor="middle" x="420" y="23">Terminal rooted trees: R(Fk)</text>
<g fill="#edf4f8" stroke="#173A59" stroke-width="1.2"><rect height="34" rx="4" width="66" x="50" y="48"></rect><rect height="34" rx="4" width="66" x="205" y="48"></rect><rect height="34" rx="4" width="66" x="363" y="48"></rect><rect height="34" rx="4" width="66" x="522" y="48"></rect><rect height="34" rx="4" width="110" x="713" y="48"></rect><rect height="34" rx="4" width="66" x="390" y="239"></rect></g>
<g fill="#173A59" font-family="Georgia,serif" font-size="19" text-anchor="middle"><text x="83" y="71">R<tspan baseline-shift="sub" font-size="12">1</tspan></text><text x="238" y="71">R<tspan baseline-shift="sub" font-size="12">2</tspan></text><text x="396" y="71">R<tspan baseline-shift="sub" font-size="12">3</tspan></text><text x="555" y="71">R<tspan baseline-shift="sub" font-size="12">4</tspan></text><text x="768" y="71">R<tspan baseline-shift="sub" font-size="11">N(Fk)</tspan></text><text x="423" y="262">F<tspan baseline-shift="sub" font-size="12">k</tspan></text></g>
<g fill="none" marker-end="url(#cayley-2-fibArrowV2)" stroke="#567994" stroke-width="1.5">
<path d="M406 239 C265 178 120 145 74 85"></path><path d="M418 239 C288 175 160 133 98 85"></path>
<path d="M413 239 C308 188 235 128 226 85"></path><path d="M425 239 C347 177 256 126 253 85"></path>
<path d="M415 239 C392 188 380 137 385 85"></path><path d="M428 239 C441 188 410 136 408 85"></path>
<path d="M422 239 C489 181 526 132 538 85"></path><path d="M434 239 C529 188 582 132 562 85"></path>
<path d="M429 239 C601 179 744 135 741 85"></path><path d="M440 239 C626 183 801 133 787 85"></path>
</g>
<!-- Three tiny circles between the two full arrows to each terminal tree. -->
<g fill="#567994">
<circle cx="151.8" cy="122.8" r="1.7"></circle><circle cx="151.8" cy="128.8" r="1.7"></circle><circle cx="151.8" cy="134.8" r="1.7"></circle>
<circle cx="262.3" cy="118.6" r="1.7"></circle><circle cx="262.3" cy="124.6" r="1.7"></circle><circle cx="262.3" cy="130.6" r="1.7"></circle>
<circle cx="400.0" cy="123.8" r="1.7"></circle><circle cx="400.0" cy="129.8" r="1.7"></circle><circle cx="400.0" cy="135.8" r="1.7"></circle>
<circle cx="541.4" cy="121.2" r="1.7"></circle><circle cx="541.4" cy="127.2" r="1.7"></circle><circle cx="541.4" cy="133.2" r="1.7"></circle>
<circle cx="732.7" cy="121.4" r="1.7"></circle><circle cx="732.7" cy="127.4" r="1.7"></circle><circle cx="732.7" cy="133.4" r="1.7"></circle>
<circle cx="650" cy="66" r="1.8"></circle><circle cx="658" cy="66" r="1.8"></circle><circle cx="666" cy="66" r="1.8"></circle>
</g>
<!-- These are SHORT leader arrows to the long curves, not construction histories. -->
<defs><marker id="cayley-2-leaderArrowPitman" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3.5"><path d="M0 0 L7 3.5 L0 7 Z" fill="#B55A3C"></path></marker></defs>
<g fill="#B55A3C" font-family="Georgia,serif" font-size="17">
<text x="110" y="169">H<tspan baseline-shift="sub" font-size="12">1</tspan></text>
<text font-size="17" x="184" y="213">H<tspan baseline-shift="sub" font-size="12">(k−1)!</tspan></text>
</g>
<g fill="none" marker-end="url(#cayley-2-leaderArrowPitman)" stroke="#B55A3C" stroke-width="1.5">
<path d="M133 164 Q145 157 167 149"></path>
<path d="M246 208 Q256 186 265 177"></path>
</g>
<text fill="#173A59" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="423" y="294">Histories originating at the fixed Fk</text>
</svg>
<figcaption class="compact" style="text-align:center">The histories are grouped by their terminal trees. Each curved arrow represents an <em>entire construction history</em>, not one added arc. Each pair of full-length arrows is separated by three dots indicating further histories. Short orange leader arrows identify $H_1$ and $H_{(k-1)!}$ among the histories to $R_1$. Every terminal tree has exactly $(k-1)!$ histories.</figcaption>
</figure>
<p>Combining (6) with (3),</p>
<div class="math">$$\boxed{N(F_k)(k-1)!=n^{k-1}(k-1)!\quad\Longrightarrow\quad N(F_k)=n^{k-1}.}$$</div>
<h3>3. The same completed tree, two different histories</h3>
<p>Let $n=8$. Begin with the three-component forest rooted at $2,5,7$:</p>
<div class="math">$$A(F_3)=\{2\to1,2\to3,5\to4,5\to6,7\to8\}.$$</div>
<p>The three rooted components are shown in separate dashed regions. Its terminal tree $R$ will contain the additional arcs $1\to5$ and $6\to7$. The two orders are drawn below. Vertex positions are fixed; <span class="accent">orange arrows</span> are added arcs and <span class="root">green circles</span> identify the current component roots.</p>
<div class="history"><p class="history-name"><strong>History A</strong>: first $1\to5$, then $6\to7$</p>
<div class="step-row">
<figure class="step"><svg aria-label="Eight-vertex rooted forest with 3 components" class="forest" role="img" viewbox="20 0 465 127" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="cayley-2-A0-base" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#173A59"></path></marker>
<marker id="cayley-2-A0-extra" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#B55A3C"></path></marker>
</defs>
<g fill="none" stroke="#a8b8c5" stroke-dasharray="5 4" stroke-width="1.6">
<rect height="107" rx="5" width="105" x="26" y="7"></rect>
<rect height="107" rx="5" width="137" x="199" y="7"></rect>
<rect height="107" rx="5" width="51" x="422" y="7"></rect>
</g>
<line marker-end="url(#cayley-2-A0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="107.0" x2="107.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-A0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="94.6" x2="63.8" y1="41.1" y2="66.0"></line>
<line marker-end="url(#cayley-2-A0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="256.9" x2="234.8" y1="44.2" y2="76.4"></line>
<line marker-end="url(#cayley-2-A0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="276.0" x2="300.1" y1="43.5" y2="73.2"></line>
<line marker-end="url(#cayley-2-A0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="448.0" x2="448.0" y1="47.0" y2="73.0"></line>
<circle cx="107" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="98">1</text>
<circle cx="107" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="37">2</text>
<circle cx="49" cy="78" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="49" y="84">3</text>
<circle cx="224" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="224" y="98">4</text>
<circle cx="266" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="266" y="37">5</text>
<circle cx="312" cy="88" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="312" y="94">6</text>
<circle cx="448" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="37">7</text>
<circle cx="448" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="98">8</text>
</svg><figcaption>$F_3$: roots $2,5,7$</figcaption></figure>
<figure class="step"><svg aria-label="Eight-vertex rooted forest with 2 components" class="forest" role="img" viewbox="20 0 465 127" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="cayley-2-A1-base" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#173A59"></path></marker>
<marker id="cayley-2-A1-extra" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#B55A3C"></path></marker>
</defs>
<line marker-end="url(#cayley-2-A1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="107.0" x2="107.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-A1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="94.6" x2="63.8" y1="41.1" y2="66.0"></line>
<line marker-end="url(#cayley-2-A1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="256.9" x2="234.8" y1="44.2" y2="76.4"></line>
<line marker-end="url(#cayley-2-A1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="276.0" x2="300.1" y1="43.5" y2="73.2"></line>
<line marker-end="url(#cayley-2-A1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="448.0" x2="448.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-A1-extra)" stroke="#B55A3C" stroke-linecap="round" stroke-width="3.1" x1="121.9" x2="248.3" y1="86.3" y2="37.8"></line>
<circle cx="107" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="98">1</text>
<circle cx="107" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="37">2</text>
<circle cx="49" cy="78" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="49" y="84">3</text>
<circle cx="224" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="224" y="98">4</text>
<circle cx="266" cy="31" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="266" y="37">5</text>
<circle cx="312" cy="88" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="312" y="94">6</text>
<circle cx="448" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="37">7</text>
<circle cx="448" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="98">8</text>
</svg><figcaption>$F_2^{(A)}$: roots $2,7$</figcaption></figure>
<figure class="step"><svg aria-label="Eight-vertex rooted forest with 1 components" class="forest" role="img" viewbox="20 0 465 127" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="cayley-2-A2-base" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#173A59"></path></marker>
<marker id="cayley-2-A2-extra" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#B55A3C"></path></marker>
</defs>
<line marker-end="url(#cayley-2-A2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="107.0" x2="107.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-A2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="94.6" x2="63.8" y1="41.1" y2="66.0"></line>
<line marker-end="url(#cayley-2-A2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="256.9" x2="234.8" y1="44.2" y2="76.4"></line>
<line marker-end="url(#cayley-2-A2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="276.0" x2="300.1" y1="43.5" y2="73.2"></line>
<line marker-end="url(#cayley-2-A2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="448.0" x2="448.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-A2-extra)" stroke="#B55A3C" stroke-linecap="round" stroke-width="3.1" x1="121.9" x2="248.3" y1="86.3" y2="37.8"></line>
<line marker-end="url(#cayley-2-A2-extra)" stroke="#B55A3C" stroke-linecap="round" stroke-width="3.1" x1="326.8" x2="430.5" y1="81.8" y2="38.3"></line>
<circle cx="107" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="98">1</text>
<circle cx="107" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="37">2</text>
<circle cx="49" cy="78" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="49" y="84">3</text>
<circle cx="224" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="224" y="98">4</text>
<circle cx="266" cy="31" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="266" y="37">5</text>
<circle cx="312" cy="88" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="312" y="94">6</text>
<circle cx="448" cy="31" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="37">7</text>
<circle cx="448" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="98">8</text>
</svg><figcaption>$R$: root $2$</figcaption></figure>
</div></div><div class="history"><p class="history-name"><strong>History B</strong>: first $6\to7$, then $1\to5$</p>
<div class="step-row">
<figure class="step"><svg aria-label="Eight-vertex rooted forest with 3 components" class="forest" role="img" viewbox="20 0 465 127" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="cayley-2-B0-base" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#173A59"></path></marker>
<marker id="cayley-2-B0-extra" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#B55A3C"></path></marker>
</defs>
<g fill="none" stroke="#a8b8c5" stroke-dasharray="5 4" stroke-width="1.6">
<rect height="107" rx="5" width="105" x="26" y="7"></rect>
<rect height="107" rx="5" width="137" x="199" y="7"></rect>
<rect height="107" rx="5" width="51" x="422" y="7"></rect>
</g>
<line marker-end="url(#cayley-2-B0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="107.0" x2="107.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-B0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="94.6" x2="63.8" y1="41.1" y2="66.0"></line>
<line marker-end="url(#cayley-2-B0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="256.9" x2="234.8" y1="44.2" y2="76.4"></line>
<line marker-end="url(#cayley-2-B0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="276.0" x2="300.1" y1="43.5" y2="73.2"></line>
<line marker-end="url(#cayley-2-B0-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="448.0" x2="448.0" y1="47.0" y2="73.0"></line>
<circle cx="107" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="98">1</text>
<circle cx="107" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="37">2</text>
<circle cx="49" cy="78" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="49" y="84">3</text>
<circle cx="224" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="224" y="98">4</text>
<circle cx="266" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="266" y="37">5</text>
<circle cx="312" cy="88" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="312" y="94">6</text>
<circle cx="448" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="37">7</text>
<circle cx="448" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="98">8</text>
</svg><figcaption>$F_3$: roots $2,5,7$</figcaption></figure>
<figure class="step"><svg aria-label="Eight-vertex rooted forest with 2 components" class="forest" role="img" viewbox="20 0 465 127" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="cayley-2-B1-base" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#173A59"></path></marker>
<marker id="cayley-2-B1-extra" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#B55A3C"></path></marker>
</defs>
<line marker-end="url(#cayley-2-B1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="107.0" x2="107.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-B1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="94.6" x2="63.8" y1="41.1" y2="66.0"></line>
<line marker-end="url(#cayley-2-B1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="256.9" x2="234.8" y1="44.2" y2="76.4"></line>
<line marker-end="url(#cayley-2-B1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="276.0" x2="300.1" y1="43.5" y2="73.2"></line>
<line marker-end="url(#cayley-2-B1-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="448.0" x2="448.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-B1-extra)" stroke="#B55A3C" stroke-linecap="round" stroke-width="3.1" x1="326.8" x2="430.5" y1="81.8" y2="38.3"></line>
<circle cx="107" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="98">1</text>
<circle cx="107" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="37">2</text>
<circle cx="49" cy="78" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="49" y="84">3</text>
<circle cx="224" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="224" y="98">4</text>
<circle cx="266" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="266" y="37">5</text>
<circle cx="312" cy="88" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="312" y="94">6</text>
<circle cx="448" cy="31" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="37">7</text>
<circle cx="448" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="98">8</text>
</svg><figcaption>$F_2^{(B)}$: roots $2,5$</figcaption></figure>
<figure class="step"><svg aria-label="Eight-vertex rooted forest with 1 components" class="forest" role="img" viewbox="20 0 465 127" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="cayley-2-B2-base" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#173A59"></path></marker>
<marker id="cayley-2-B2-extra" markerheight="4" markerwidth="4" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10 z" fill="#B55A3C"></path></marker>
</defs>
<line marker-end="url(#cayley-2-B2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="107.0" x2="107.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-B2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="94.6" x2="63.8" y1="41.1" y2="66.0"></line>
<line marker-end="url(#cayley-2-B2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="256.9" x2="234.8" y1="44.2" y2="76.4"></line>
<line marker-end="url(#cayley-2-B2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="276.0" x2="300.1" y1="43.5" y2="73.2"></line>
<line marker-end="url(#cayley-2-B2-base)" stroke="#173A59" stroke-linecap="round" stroke-width="2.0" x1="448.0" x2="448.0" y1="47.0" y2="73.0"></line>
<line marker-end="url(#cayley-2-B2-extra)" stroke="#B55A3C" stroke-linecap="round" stroke-width="3.1" x1="121.9" x2="248.3" y1="86.3" y2="37.8"></line>
<line marker-end="url(#cayley-2-B2-extra)" stroke="#B55A3C" stroke-linecap="round" stroke-width="3.1" x1="326.8" x2="430.5" y1="81.8" y2="38.3"></line>
<circle cx="107" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="98">1</text>
<circle cx="107" cy="31" fill="#eef6e9" r="16" stroke="#4F7942" stroke-width="2"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="107" y="37">2</text>
<circle cx="49" cy="78" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="49" y="84">3</text>
<circle cx="224" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="224" y="98">4</text>
<circle cx="266" cy="31" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="266" y="37">5</text>
<circle cx="312" cy="88" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="312" y="94">6</text>
<circle cx="448" cy="31" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="37">7</text>
<circle cx="448" cy="92" fill="#ffffff" r="16" stroke="#173A59" stroke-width="1.6"></circle>
<text fill="#172b39" font-family="Georgia,serif" font-size="20" text-anchor="middle" x="448" y="98">8</text>
</svg><figcaption>$R$: root $2$</figcaption></figure>
</div></div>
<p>The two histories differ at the intermediate stage but have the same endpoint. Numerically,</p>
<div class="math">$$8(3-1)\cdot8(2-1)=128\text{ histories},\qquad\frac{128}{2!}=64=8^2\text{ extensions of }F_3.$$</div>
<h3>4. Cayley’s formula and what survives beyond it</h3>
<p>Take $F_n$ to consist of $n$ isolated rooted vertices. Every rooted spanning tree extends $F_n$, giving $n^{n-1}$ rooted labeled trees. Each unrooted labeled tree has $n$ choices of root:</p>
<div class="math">$$\boxed{n|\mathcal T_n|=n^{n-1}\quad\Longrightarrow\quad |\mathcal T_n|=n^{n-2}.}$$</div>
<p><span class="key">A probabilistic consequence.</span> Suppose we start with any fixed $F_k$ and at each step choose uniformly from the $n(j-1)$ admissible insertions. Every history has probability $1/[n^{k-1}(k-1)!]$; each terminal tree has $(k-1)!$ histories. Hence</p>
<div class="math">$$\boxed{\Pr\{\text{terminal tree}=R\mid F_k\}=\frac{(k-1)!}{n^{k-1}(k-1)!}=\frac1{n^{k-1}}.}\tag{7}$$</div>
<p><strong>Thus the growth rule is also an exact uniform sampler of rooted-tree extensions.</strong></p>
<p><span class="key">Why “coalescent”?</span> At a stage with $j$ components, fix two of sizes $a$ and $b$. An admissible arc can run from any of the $a$ vertices of the first component to the root of the second, or from any of the $b$ vertices of the second to the root of the first. Thus, under the uniform insertion rule,</p>
<div class="math">$$\boxed{\Pr\{\text{these components merge next}\mid F_j\}=\frac{a+b}{n(j-1)}.}\tag{8}$$</div>
<p>The merger probability is proportional to $a+b$, the characteristic rule of the <em>additive coalescent</em>. Thus Pitman’s enumeration also describes a random-clustering process.</p>
<details class="pzoom"><summary>PZoom: A surprising probability for a fixed directed forest</summary><p>Let $F_n$ be the forest of $n$ isolated vertices. Then $N(F_n)=n^{n-1}$, so a uniformly selected rooted labeled tree contains a prescribed outward-oriented rooted forest $F_k$ with probability</p><div class="math">$$\Pr\{A(F_k)\subseteq A(R)\}=\frac{N(F_k)}{n^{n-1}}=n^{k-n}.$$</div><p>The value depends only on the number $n-k$ of arcs, not their shape or arrangement.</p></details>
<p class="sources"><strong>References.</strong> J. Pitman, “Coalescent Random Forests,” <em>Journal of Combinatorial Theory, Series A</em> <strong>85</strong> (1999), 165–193; M. Aigner and G. M. Ziegler, <em>Proofs from THE BOOK</em>, 4th ed. (Springer, 2010), “Cayley’s formula for the number of trees,” pp. 201–206. Independent exposition and original diagrams; not copied from either source.</p>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-3" markdown="0">
<h2>III. Kirchhoff: counting trees with determinants</h2>
<p><strong class="eyebrow">Central idea.</strong> Select $n-1$ edges. Their reduced incidence matrix has determinant $0$ if they do not form a tree, and determinant $\pm1$ if they do. A determinant identity then sums the squares of these numbers, so that <em>each spanning tree contributes exactly one</em>.</p>
<div class="callout"><strong>Kirchhoff's Matrix–Tree Theorem.</strong> Let $G=(V,E)$ be a finite simple undirected graph on $n\ge2$ vertices. Let $L$ be its Laplacian (diagonal entries $\deg(v)$, and off-diagonal entry $-1$ for adjacent vertices, $0$ otherwise). For any $r\in V$, delete row and column $r$ from $L$, obtaining $L^{(r)}$. Then
<div class="math">$$\boxed{\tau(G)=\det L^{(r)},}$$</div>
where $\tau(G)$ is the number of spanning trees of $G$.</div>
<section><h3>1. From a graph to a determinant</h3>
<p>Give each edge an arbitrary orientation. Form the <em>incidence matrix</em> $D$, with one row for each vertex and one column for each edge:</p>
<div class="math">$$D_{ve}=\begin{cases}+1,&amp;e\text{ enters }v,\\-1,&amp;e\text{ leaves }v,\\0,&amp;\text{otherwise.}\end{cases}$$</div>
<p>Remove row $r$ and call the resulting $(n-1)\times |E|$ matrix $B$.</p>
<details aria-label="PZoom: Discover the reduced Laplacian" class="pzoom-ladder" id="cayley-3-pz-laplacian">
<summary class="pz-invitation">PZoom · Can you discover why $BB^{\mathsf T}$ is the reduced graph Laplacian?</summary>
<div class="pz-panel">
<section aria-labelledby="cayley-3-pz-laplacian-think" class="pz-stage pz-think">
<div class="pz-label" id="cayley-3-pz-laplacian-think">1 · Pause and think</div>
<p>Consider the entry $ (BB^{\mathsf T})_{uv}=\sum_{e\in E}B_{ue}B_{ve}$.</p>
<p>What does this sum count when $u=v$? What can it equal when $u\ne v$?</p>
</section>
<details class="pz-stage pz-hint" id="cayley-3-pz-laplacian-hint">
<summary class="pz-trigger"><span>2 · Optional hint</span></summary>
<div class="pz-body">
<p>For $u=v$, look at the edges incident with $u$. What is the square of each nonzero entry in that row?</p>
<p>For $u\ne v$, which edge, if any, can give a nonzero product in both rows? What are its endpoint signs?</p>
</div>
</details>
<section aria-label="Full explanation" class="pz-stage pz-explanation">
<button aria-controls="cayley-3-pz-laplacian-full" aria-describedby="cayley-3-pz-laplacian-unlock" aria-expanded="false" class="pz-trigger" disabled="" id="cayley-3-pz-laplacian-full-toggle" type="button"><span>3 · Full explanation</span></button>
<span class="pz-sr-only" id="cayley-3-pz-laplacian-unlock">Open the optional hint to make the full explanation available.</span>
<div class="pz-body" hidden="" id="cayley-3-pz-laplacian-full">
<p>Every edge incident with $u$ contributes $B_{ue}^{2}=1$; every other edge contributes $0$. Thus</p>
<div class="math">$$(BB^{\mathsf T})_{uu}=\sum_{e\in E}B_{ue}^{2}=\deg_G(u).$$</div>
<p>For distinct vertices $u,v$, only an edge joining them can contribute; its opposite incidence signs multiply to $-1$. In a simple graph there is at most one such edge. Consequently,</p>
<div class="math">$$(BB^{\mathsf T})_{uv}=\begin{cases}\deg_G(u),&amp;u=v,\\-1,&amp;u\ne v,\ \{u,v\}\in E,\\0,&amp;\text{otherwise.}\end{cases}$$</div>
<p>These are precisely the entries of $L^{(r)}$, independent of how the edges were oriented.</p>
</div>
</section>
</div>
</details>
<p>Each column of $D$ contains exactly one $+1$ and one $-1$. The inner product of row $u$ of $B$ with itself is $\deg_G(u)$, while the inner product of two distinct rows $u,v$ is $-1$ if they correspond to adjacent vertices, and $0$ otherwise. Hence</p>
<div class="math">$$\boxed{BB^{\mathsf T}=L^{(r)}.}\tag{1}$$</div>
<p>These products are independent of the arbitrary edge orientations.</p></section>
<section><h3>2. Why the selected-edge determinants are $0$ or $\pm1$</h3>
<p>Fix $S\subseteq E$ with $|S|=n-1$, and write $B_S$ for the square matrix consisting of the corresponding columns of $B$ (in any fixed order).</p>
<div class="callout"><strong>The determinant test for a tree.</strong>
<div class="math">$$\boxed{\det B_S=\begin{cases}\pm1,&amp;(V,S)\text{ is a spanning tree},\\0,&amp;(V,S)\text{ is not a spanning tree}.\end{cases}}\tag{2}$$</div></div>
<p><strong class="eyebrow">A cycle forces zero.</strong> An acyclic graph on $n$ vertices with $n-1$ edges is a tree. Hence, if $(V,S)$ is not a tree, it contains a cycle $C$. Traverse $C$ in either direction and assign $\varepsilon_e=1$ when the assigned orientation agrees with the traversal, $-1$ otherwise. The signed incidence columns cancel at each vertex of the cycle:</p>
<div class="math">$$\sum_{e\in C}\varepsilon_eD_e=0,\qquad\varepsilon_e\in\{-1,1\}.$$</div>
<p>Since the signed sum is zero in every row, deleting row $r$ preserves the relation. Hence $\sum_{e\in C}\varepsilon_e B_e=0$. Since $C\subseteq S$, this is a nontrivial linear dependence among the columns of $B_S$. Therefore $\det B_S=0$.</p>
<p><strong class="eyebrow">A tree gives $\pm1$.</strong> If $(V,S)$ is a tree, choose a leaf $v\ne r$ (a tree with at least two vertices has at least two leaves). Row $v$ of $B_S$ contains just one nonzero entry, $+1$ or $-1$. Expansion along that row gives $\det B_S=\pm\det B_{S'}$, where $B_{S'}$ is the reduced incidence matrix of the smaller tree obtained by deleting $v$ and its edge, still with row $r$ removed. Continue until one edge remains. Its reduced incidence matrix is $(1)$ or $(-1)$, so $|\det B_S|=1$. This proves (2).</p>
<div class="figure-pair">
<figure class="diagram"><figcaption>Three edges forming a path</figcaption>
<svg aria-label="A path of three directed edges from vertices 1 to 2 to 3 to 4; vertex 4 is the distinguished vertex r." role="img" viewbox="0 0 340 112"><defs><marker id="cayley-3-arr-path" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10Z" fill="#173a59"></path></marker></defs><g fill="none" marker-end="url(#cayley-3-arr-path)" stroke="#173a59" stroke-width="2.2"><path d="M61 56H100"></path><path d="M138 56H183"></path><path d="M219 56H265"></path></g><g dominant-baseline="middle" font-family="Georgia,serif" font-size="18" text-anchor="middle"><circle cx="43" cy="56" fill="white" r="18" stroke="#173a59" stroke-width="2"></circle><text fill="#173a59" x="43" y="56">1</text><circle cx="120" cy="56" fill="white" r="18" stroke="#173a59" stroke-width="2"></circle><text fill="#173a59" x="120" y="56">2</text><circle cx="201" cy="56" fill="white" r="18" stroke="#173a59" stroke-width="2"></circle><text fill="#173a59" x="201" y="56">3</text><circle cx="284" cy="56" fill="#eef7ea" r="18" stroke="#4f7942" stroke-width="2"></circle><text fill="#173a59" x="284" y="56">4</text></g></svg>
<div class="math small">$$ B_S=\begin{pmatrix}-1&amp;0&amp;0\\1&amp;-1&amp;0\\0&amp;1&amp;-1\end{pmatrix},\quad\det B_S=-1.$$</div>
</figure>
<figure class="diagram"><figcaption>Three edges forming a cycle</figcaption>
<svg aria-label="Vertices 1,2,3 form a directed triangle, while distinguished vertex 4 is isolated." role="img" viewbox="0 0 340 140"><defs><marker id="cayley-3-arr-cycle" markerheight="6" markerwidth="6" orient="auto-start-reverse" refx="9" refy="5" viewbox="0 0 10 10"><path d="M0 0 L10 5 L0 10Z" fill="#b55a3c"></path></marker></defs><g fill="none" marker-end="url(#cayley-3-arr-cycle)" stroke="#b55a3c" stroke-width="2.2"><path d="M75 107H177"></path><path d="M190 86L150 35"></path><path d="M123 35L70 88"></path></g><g dominant-baseline="middle" font-family="Georgia,serif" font-size="18" text-anchor="middle"><circle cx="60" cy="107" fill="white" r="18" stroke="#173a59" stroke-width="2"></circle><text fill="#173a59" x="60" y="107">1</text><circle cx="194" cy="107" fill="white" r="18" stroke="#173a59" stroke-width="2"></circle><text fill="#173a59" x="194" y="107">2</text><circle cx="138" cy="22" fill="white" r="18" stroke="#173a59" stroke-width="2"></circle><text fill="#173a59" x="138" y="22">3</text><circle cx="284" cy="65" fill="#eef7ea" r="18" stroke="#4f7942" stroke-width="2"></circle><text fill="#173a59" x="284" y="65">4</text></g></svg>
<div class="math small">$$ B_S=\begin{pmatrix}-1&amp;0&amp;1\\1&amp;-1&amp;0\\0&amp;1&amp;-1\end{pmatrix},\quad\det B_S=0.$$</div>
</figure></div>
<p class="caption">Figure 1. Two selections of three edges on four vertices, with the row of vertex $r=4$ deleted. The green vertex marks $r$; orange arrows highlight a cycle. Each column corresponding to a cycle edge is nonzero; it is their signed sum that is zero.</p></section>
<section><h3>3. Cauchy–Binet, starting from permutations</h3>
<p>For a square $m\times m$ matrix $A=(a_{ij})$, the determinant is defined by</p>
<div class="math">$$\boxed{\det A=\sum_{\sigma\in S_m}\operatorname{sgn}(\sigma)\prod_{i=1}^{m}a_{i,\sigma(i)}.}\tag{3}$$</div>
<p>Here $S_m$ is the set of permutations of $\{1,\dots,m\}$, and $\operatorname{sgn}(\sigma)$ is $+1$ or $-1$ according to the parity of $\sigma$. Since each summand uses one entry from each row, (3) makes the determinant <em>multilinear in its rows</em>. Relabeling permutations after swapping two rows changes every sign: the determinant is <em>alternating</em>, so equal rows give determinant $0$. The same properties hold for columns. Also, replacing $\sigma$ by $\sigma^{-1}$ proves $\det A^{\mathsf T}=\det A$.</p>
<p><strong class="eyebrow">A glimpse at $2\times3$.</strong> For $B=\begin{pmatrix}a&amp;b&amp;c\\d&amp;e&amp;f\end{pmatrix}$, direct expansion gives</p>
<div class="math">$$\begin{aligned}\det(BB^{\mathsf T})&amp;=(a^2+b^2+c^2)(d^2+e^2+f^2)-(ad+be+cf)^2\\&amp;=(ae-bd)^2+(af-cd)^2+(bf-ce)^2.\end{aligned}\tag{4}$$</div>
<p>The three squares are the squares of the determinants of the three $2\times2$ column selections. Why must this happen in every dimension?</p>
<div class="callout"><strong>Cauchy–Binet, in the form we need.</strong> If $B$ is an $m\times q$ matrix with $q\ge m$ and $B_S$ denotes its $m\times m$ submatrix with columns indexed by the $m$-element subset $S$, in increasing order, then
<div class="math">$$\boxed{\det(BB^{\mathsf T})=\sum_{\substack{S\subseteq\{1,\dots,q\}\\|S|=m}}(\det B_S)^2.}\tag{5}$$</div></div>
<p><strong class="eyebrow">Proof.</strong> Write $b_e$ for column $e$ of $B$ and $b_{ie}$ for its entry in row $i$. The $i$th row of $BB^{\mathsf T}$ is $\sum_{e=1}^{q}b_{ie}\,b_e^{\mathsf T}$. By multilinearity in rows and $\det C^{\mathsf T}=\det C$,</p>
<div class="math">$$\begin{aligned}\det(BB^{\mathsf T})&amp;=\sum_{e_1,\dots,e_m=1}^{q}\left(\prod_{i=1}^{m}b_{i e_i}\right)\det\begin{pmatrix}b_{e_1}^{\mathsf T}\\[-2pt]\vdots\\[-2pt]b_{e_m}^{\mathsf T}\end{pmatrix}\\&amp;=\sum_{e_1,\dots,e_m=1}^{q}\left(\prod_{i=1}^{m}b_{i e_i}\right)\det\bigl(b_{e_1},\dots,b_{e_m}\bigr).\end{aligned}\tag{6}$$</div>
<p>If two indices $e_i$ coincide, the last determinant has identical columns and vanishes. Therefore only <em>distinct</em> column indices matter.</p>
<p>Fix a set $S=\{s_1&lt;\cdots&lt;s_m\}$. Every ordering of its columns has the form $(s_{\pi(1)},\dots,s_{\pi(m)})$, for some $\pi\in S_m$. Rearranging the columns multiplies their determinant by $\operatorname{sgn}(\pi)$. The total contribution of this one set $S$ to (6) is</p>
<div class="math">$$\begin{aligned}&amp;\sum_{\pi\in S_m}\left(\prod_{i=1}^{m}b_{i,s_{\pi(i)}}\right)\det\bigl(b_{s_{\pi(1)}},\dots,b_{s_{\pi(m)}}\bigr)\\&amp;\quad=\det(B_S)\sum_{\pi\in S_m}\operatorname{sgn}(\pi)\prod_{i=1}^{m}b_{i,s_{\pi(i)}}\\&amp;\quad=\det(B_S)\det(B_S)=(\det B_S)^2.\end{aligned}\tag{7}$$</div>
<p>Here the second determinant is <em>exactly the permutation sum</em> (3). Summing (7) over all $m$-element column sets proves (5). $\square$</p></section>
<section><h3>4. Each spanning tree contributes one</h3>
<p>Apply (5) to the reduced incidence matrix $B$, with $m=n-1$. By (2),</p>
<div class="math">$$\begin{aligned}\det L^{(r)}&amp;=\det(BB^{\mathsf T})=\sum_{\substack{S\subseteq E\\|S|=n-1}}(\det B_S)^2\\&amp;=\sum_{\substack{S\subseteq E\$V,S)\text{ spanning tree}}}1=\tau(G).\end{aligned}\tag{8}$$</div>
<p>If $|E|&lt;n-1$, the graph has no spanning tree and $BB^{\mathsf T}$ has rank less than $n-1$, so both sides are $0$. Thus the theorem holds without assuming that $G$ is connected.</p></section>
<section><h3>5. For the complete graph, the determinant collapses</h3>
<p>The Laplacian of a graph is $L=\Delta-A$, where $\Delta$ is the diagonal matrix of vertex degrees and $A$ is the adjacency matrix.</p>
<p>Every vertex of $K_n$ has degree $n-1$, and every pair of distinct vertices is adjacent. Hence its Laplacian has diagonal entries $n-1$ and off-diagonal entries $-1$. Therefore</p>
<div class="math">$$\boxed{L=nI_n-J_n,}$$</div>
<p>where $J_n$ is the $n\times n$ matrix of all ones. Put $m=n-1$; then</p>
<div class="math">$$L^{(r)}=nI_m-J_m.$$</div>
<p>Every row of this $m\times m$ matrix sums to $n-m=1$. Add rows $2,\dots,m$ to row $1$, so its first row becomes $(1,1,\dots,1)$. Subtract column $1$ from every other column. Neither operation changes the determinant, and the resulting matrix is</p>
<div class="math">$$\begin{pmatrix}1&amp;0&amp;\cdots&amp;0\\-1&amp;n&amp;\cdots&amp;0\\\vdots&amp;\vdots&amp;\ddots&amp;\vdots\\-1&amp;0&amp;\cdots&amp;n\end{pmatrix}.$$</div>
<p>It is lower triangular, so</p>
<div class="math">$$\boxed{\tau(K_n)=\det L^{(r)}=n^{m-1}=n^{n-2}.}\tag{9}$$</div>
<p>Every labeled tree on $[n]$ is a spanning tree of $K_n$. Hence $|\mathcal T_n|=n^{n-2}$: <em>Cayley's formula</em>. $\square$</p></section>
<p class="endnote"><strong>Perspective.</strong> Prüfer constructs a bijection; Pitman counts histories; Kirchhoff turns each candidate edge set into an algebraic $0$ or $1$ and adds those indicators.</p>
<p class="application"><strong>Beyond the proof: squared rectangles.</strong> A rectangle dissected into squares gives an electrical network: maximal horizontal segments become vertices, and each small square becomes an edge of unit resistance. Potential differences represent square heights, while currents represent widths. Kirchhoff’s equations involve the graph Laplacian, whose reduced determinant counts spanning trees. A <em>perfect squared square</em> additionally requires a square outer boundary and pairwise distinct constituent square sizes.</p>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-4" markdown="0">
<h2>IV. Joyal: from functions to doubly rooted trees</h2>
<p class="lead"><strong class="emkey">Central idea.</strong> Given a function $f:[n]\to[n]$, its <strong>functional digraph</strong> has vertex set $[n]$ and one directed arc $v\to f(v)$ for each vertex $v$. The vertices on directed cycles form a set on which the function acts as a permutation. Joyal turns this permutation into a path, then uses two distinguished vertices to make the path recoverable. The remaining edges become branches of a tree.</p>
<p class="mini-note">Interactive HTML only: <a href="#cayley-4-pz-open">PZoom discovery in Section 3</a> · <a href="#cayley-4-pz-open-2">PZoom discovery in Section 5</a>.</p>
<div class="theorem"><strong>Joyal's bijection.</strong> Let $\mathcal F_n$ be the set of functions $f:[n]\to[n]$, and let
$$\mathcal D_n=\{(T,a,b):T\text{ is a labeled tree on }[n],\ a,b\in[n]\}.$$
The pair $(a,b)$ is <em>ordered</em>; its entries may coincide. There is a bijection $\mathcal F_n\longleftrightarrow\mathcal D_n$.</div>
<p>For a fixed $T$, there are $n^2$ ordered choices of $(a,b)$. Consequently,</p>
$$|\mathcal F_n|=n^n,\qquad |\mathcal D_n|=n^2|\mathcal T_n|.$$
<p>Constructing the bijection will prove Cayley's formula.</p>
<section><h3>1. Cycles and the cyclic set</h3>
<p>In a functional digraph, every vertex has exactly one outgoing arc, though it may have many incoming arcs. Loops are allowed: $f(v)=v$ is a directed cycle of length one.</p>
<p>Starting from any $v$, repeatedly follow the outgoing arcs:</p>
$$v,\ f(v),\ f^2(v),\ldots.$$
<p>The process never stops. Since there are only $n$ vertices, at least one vertex repeats among the first $n+1$ terms. The section between its first and second visits is a directed cycle; thereafter the sequence repeats that cycle.</p>
<p><strong class="emkey">Why exactly one cycle per component of the function's digraph?</strong> If $u\to v$ is an arc, the sequences starting at $u$ and at $v$ reach the same cycle: the first is just the second preceded by $u$. For example,</p>
$$3\to2\to1\to4\to2\to\cdots,\qquad 2\to1\to4\to2\to\cdots$$
<p>both reach the cycle $2\to1\to4\to2$. This agreement propagates along paths when directions are ignored. Thus each connected component of the underlying undirected graph has exactly one directed cycle, with other vertices feeding toward it.</p>
<p>Let $M\subseteq[n]$ consist of <em>all vertices on directed cycles</em>. Since $f$ rotates the vertices of each cycle, $f|_M:M\to M$ is a permutation. Moreover, it is the <em>unique largest</em> subset on which $f$ acts as a permutation: if $f|_S:S\to S$ is a permutation on some $S\subseteq[n]$, every vertex of $S$ belongs to a cycle of that finite permutation. Hence</p>
$$\boxed{S\subseteq M.}$$
</section>
<section><h3>2. An eight-vertex example</h3>
<p>Consider</p>
<table aria-label="Definition of the eight-vertex function"><tr><th>$x$</th><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td></tr>
<tr><th>$f(x)$</th><td>4</td><td>1</td><td>2</td><td>2</td><td>7</td><td>5</td><td>5</td><td>8</td></tr></table>
<p>Its directed cycles are $(4\,2\,1)$, $(7\,5)$, and $(8)$. The noncycle arcs are $3\to2$ and $6\to5$.</p>
<figure><svg aria-label="Three functional digraph components: directed cycle 4 to 2 to 1 to 4 with 3 pointing to 2; cycle 7 to 5 to 7 with 6 pointing to 5; loop at 8" role="img" viewbox="0 0 960 285">
<defs><marker id="cayley-4-arrow" markerheight="9" markerwidth="9" orient="auto" refx="8" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#173a59"></path></marker><marker id="cayley-4-arrgreen" markerheight="9" markerwidth="9" orient="auto" refx="8" refy="4.5"><path d="M0,0 L9,4.5 L0,9 Z" fill="#437a59"></path></marker></defs>
<g class="svg-edge" marker-end="url(#cayley-4-arrow)"><path d="M95 150 L240 150"></path><path d="M255 132 L179 62"></path><path d="M155 64 L88 132"></path><path d="M490 139 Q567 90 644 139"></path><path d="M640 161 Q563 210 486 161"></path><path d="M818 120 C785 30 885 30 853 120"></path></g>
<g class="svg-branch" marker-end="url(#cayley-4-arrgreen)"><path d="M255 220 L255 175"></path><path d="M662 220 L662 175"></path></g>
<g><circle class="svg-node" cx="75" cy="150" r="21"></circle><text class="svg-label" x="75" y="151">4</text><circle class="svg-node" cx="255" cy="150" r="21"></circle><text class="svg-label" x="255" y="151">2</text><circle class="svg-node" cx="170" cy="45" r="21"></circle><text class="svg-label" x="170" y="46">1</text><circle class="svg-node" cx="255" cy="241" r="21"></circle><text class="svg-label" x="255" y="242">3</text><circle class="svg-node" cx="470" cy="150" r="21"></circle><text class="svg-label" x="470" y="151">7</text><circle class="svg-node" cx="662" cy="150" r="21"></circle><text class="svg-label" x="662" y="151">5</text><circle class="svg-node" cx="662" cy="241" r="21"></circle><text class="svg-label" x="662" y="242">6</text><circle class="svg-node" cx="834" cy="150" r="21"></circle><text class="svg-label" x="834" y="151">8</text></g>
<text class="svg-caption" x="164" y="279">cycle (4 2 1)</text><text class="svg-caption" x="562" y="279">cycle (7 5)</text><text class="svg-caption" x="839" y="279">loop (8)</text>
</svg><figcaption>Figure 1. The functional digraph. Each of its three components has one directed cycle; green arcs lead toward cycles.</figcaption></figure>
<p>The cyclic set and its increasing order are</p>
$$M=\{1,2,4,5,7,8\},\qquad m_1&lt;\cdots&lt;m_6:\quad 1,2,4,5,7,8.$$
<p>The corresponding images, in that order, are</p>
$$\boxed{f(m_1),\ldots,f(m_6)=4,1,2,7,5,8.}$$
</section>
<section><h3>3. From a function to a doubly rooted tree</h3>
<p>For an arbitrary $f$, list its cyclic vertices as $m_1&lt;\cdots&lt;m_k$ and set</p>
$$p_i=f(m_i)\qquad(1\le i\le k).$$
<p>Because $f|_M$ is a permutation, $(p_1,\ldots,p_k)$ lists each vertex of $M$ exactly once. <em>Remove every cycle arc</em>, retain the noncycle edges without directions, and join consecutive vertices in the ordered list to make a path</p>
$$p_1-p_2-\cdots-p_k.$$
<p>Deleting the cycle arcs leaves a forest of $k$ trees, one rooted at each vertex of $M$: every other vertex has a unique forward route to its eventual cyclic vertex. Joining these $k$ roots by one path makes the whole graph a tree $T$.</p>
<button aria-controls="cayley-4-pz-panel" aria-expanded="false" class="pz-invite" id="cayley-4-pz-open" type="button">PZoom ▸ How can a tree remember which path came from the cyclic vertices?</button>
<div class="pz-panel" hidden="" id="cayley-4-pz-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>We have replaced the cycles by one path inside a tree. Suppose only the resulting <em>unmarked</em> tree is given. What extra information would allow us to identify that path and read it in the correct order?</p></div>
<div class="pz-band pz-orange"><details id="cayley-4-pz-hint"><summary>Optional hint</summary><p>Think about a basic property of trees: how many paths join two specified vertices? Does the order in which the vertices are specified matter?</p></details></div>
<div class="pz-band pz-green"><button aria-controls="cayley-4-pz-answer" aria-expanded="false" class="pz-full-btn" disabled="" id="cayley-4-pz-full" type="button">Full explanation 🔒 — open the hint first</button><div class="pz-answer" hidden="" id="cayley-4-pz-answer"><p>Mark the first and last vertices of the inserted path, in that order. The unique path joining them in the tree is exactly the one we inserted. Reading it from the first marked vertex to the second recovers the ordered image list $p_1,\ldots,p_k$. If the path consists of one vertex, the two marks coincide.</p></div></div>
</div>
<p><strong class="emkey">Why two distinguished vertices?</strong> An unmarked tree need not tell us which path was inserted. But <em>between any two vertices of a tree there is exactly one path</em>. Mark its endpoints in order,</p>
$$\boxed{a=p_1,\qquad b=p_k.}$$
<p>Then $(a,b)$ specifies both the path and the direction in which to read it. The endpoints may coincide when $k=1$, and they need not be leaves of $T$.</p>
<p>For our example, this gives the path $4-1-2-7-5-8$, with the edges $3-2$ and $6-5$ attached:</p>
<figure><svg aria-label="Joyal's doubly rooted tree with ordered distinguished path 4-1-2-7-5-8, 3 attached to 2 and 6 attached to 5, endpoints a=4 b=8" role="img" viewbox="0 0 960 245">
<g class="svg-edge"><path d="M97 121H217 M257 121H377 M417 121H537 M577 121H697 M737 121H857"></path><path d="M397 102V65 M717 141V178"></path></g>
<g><circle class="svg-first" cx="77" cy="121" r="21"></circle><circle class="svg-node" cx="237" cy="121" r="21"></circle><circle class="svg-node" cx="397" cy="121" r="21"></circle><circle class="svg-node" cx="557" cy="121" r="21"></circle><circle class="svg-node" cx="717" cy="121" r="21"></circle><circle class="svg-last" cx="877" cy="121" r="21"></circle><circle class="svg-node" cx="397" cy="45" r="21"></circle><circle class="svg-node" cx="717" cy="198" r="21"></circle></g>
<g><text class="svg-label" x="77" y="122">4</text><text class="svg-label" x="237" y="122">1</text><text class="svg-label" x="397" y="122">2</text><text class="svg-label" x="557" y="122">7</text><text class="svg-label" x="717" y="122">5</text><text class="svg-label" x="877" y="122">8</text><text class="svg-label" x="397" y="46">3</text><text class="svg-label" x="717" y="199">6</text></g>
<text fill="#437a59" font-family="Georgia,serif" font-size="17" text-anchor="middle" x="77" y="165">a = 4</text><text fill="#b55a3c" font-family="Georgia,serif" font-size="17" text-anchor="middle" x="877" y="165">b = 8</text>
</svg><figcaption>Figure 2. The doubly rooted tree. Green and orange vertices mark the ordered endpoints of the distinguished path.</figcaption></figure>
</section>
<section><h3>4. The inverse construction</h3>
<p>Start with <em>any</em> labeled tree $T$ and choose an ordered pair $(a,b)$ of its vertices, possibly with $a=b$. Follow the unique path from $a$ to $b$ in that direction:</p>
$$p_1=a,\ p_2,\ldots,p_k=b.$$
<p>Let its vertex set be $M$, and arrange the same vertices increasingly as $m_1&lt;\cdots&lt;m_k$. Define</p>
$$\boxed{f(m_i)=p_i\qquad(1\le i\le k).}$$
<p>This is a permutation of $M$. For each vertex $v\notin M$, there is exactly one adjacent vertex along the unique route from $v$ to the distinguished path. <em>Define $f(v)$ to be that neighbor.</em> Thus all other edges point toward the path. In Figure 2, the path $4,1,2,7,5,8$ yields</p>
<table aria-label="Inverse mapping on cyclic vertices"><tr><th>$m_i$</th><td>1</td><td>2</td><td>4</td><td>5</td><td>7</td><td>8</td></tr><tr><th>$p_i=f(m_i)$</th><td>4</td><td>1</td><td>2</td><td>7</td><td>5</td><td>8</td></tr></table>
<p>and the branches give $f(3)=2$, $f(6)=5$. We recover the original eight-vertex function.</p>
</section>
<section><h3>5. Why the constructions are inverses</h3>
<p><strong class="emkey">From a function to a doubly rooted tree—and back.</strong> Every vertex outside $M$ follows a unique chain of noncycle arcs toward $M$; these are exactly the edges retained as branches of the tree. The ordered vertices $a=p_1$ and $b=p_k$ recover the inserted path, because a tree has a unique path between any two vertices. Reading this path from $a$ to $b$ recovers $(p_1,\ldots,p_k)$ and hence $f(m_i)=p_i$, where $m_1&lt;\cdots&lt;m_k$ are its vertices in increasing order. Directing the branches toward the path recovers $f(v)$ for every $v\notin M$.</p>
<button aria-controls="cayley-4-pz-panel-2" aria-expanded="false" class="pz-invite" id="cayley-4-pz-open-2" type="button">PZoom ▸ Can the reconstructed function have a cycle outside the distinguished path?</button>
<div class="pz-panel" hidden="" id="cayley-4-pz-panel-2">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>The vertices of the distinguished path form a set $M$, and the reconstructed function permutes $M$. Could some vertex outside that path also lie on a directed cycle?</p></div>
<div class="pz-band pz-orange"><details id="cayley-4-pz-hint-2"><summary>Optional hint</summary><p>Track the distance of a vertex to the path as you repeatedly apply $f$. Once the path is reached, can the iterates leave it?</p></details></div>
<div class="pz-band pz-green"><button aria-controls="cayley-4-pz-answer-2" aria-expanded="false" class="pz-full-btn" disabled="" id="cayley-4-pz-full-2" type="button">Full explanation 🔒 — open the hint first</button><div class="pz-answer" hidden="" id="cayley-4-pz-answer-2"><p>Every vertex outside $M$ moves one edge closer to the path under $f$, so its iterates eventually enter $M$. As $f(M)=M$, they never leave. Therefore such a vertex cannot return to itself and is not cyclic. Since the restriction of $f$ to $M$ is a permutation, the cyclic set is exactly $M$.</p></div></div>
</div>
<p><strong class="emkey">From a tree to a function—and back.</strong> Begin with any labeled tree $T$ and an ordered choice of vertices $(a,b)$. Their unique path from $a$ to $b$ has vertex set $M$. The reconstructed function satisfies $f(m_i)=p_i$, so it permutes $M$; hence every vertex of $M$ is cyclic. If $v\notin M$, each application of $f$ moves it one step closer to the path until it reaches $M$. Thereafter it cannot leave $M$, since $f$ permutes $M$. Thus $v$ can never return to itself and is not cyclic. The cyclic set of $f$ is therefore exactly $M$. Applying the forward construction now recovers the same ordered path, retains all original branches, and marks the same vertices $a,b$.</p>
<p>Thus the constructions give inverse bijections, and</p>
$$\boxed{n^n=|\mathcal F_n|=|\mathcal D_n|=n^2|\mathcal T_n|\quad\Longrightarrow\quad |\mathcal T_n|=n^{\,n-2}.}$$
<p>The bijection also works for $n=1$, when $a=b$.</p>
<p><strong class="emkey">Boundary cases.</strong> If $f$ is the identity, then $M=[n]$ and the path is $1-2-\cdots-n$, with $(a,b)=(1,n)$. If $f(v)=r$ for every $v$, then $M=\{r\}$, $T$ is the star centered at $r$, and $(a,b)=(r,r)$.</p>
<p><strong class="emkey">What this perspective adds.</strong> Prüfer's bijection encodes a tree by removing leaves. Joyal instead exploits the structure of a function: its cyclic vertices form a set on which it acts as a permutation, and that permutation becomes an ordered path. The unique-path property of trees explains why two distinguished vertices suffice to recover the path; the remaining branches recover all other function values.</p>
<p>The bijection also has a probabilistic consequence. If $M$ is the cyclic set of $f$ and $(T,a,b)$ is its corresponding doubly rooted tree, then the distinguished path has exactly the vertices of $M$. Hence</p>
$$\boxed{|M|=d_T(a,b)+1,}$$
<p>where $d_T(a,b)$ is the number of edges on the unique path. Thus the number of cyclic vertices of a uniformly random function has the same distribution as $d_T(a,b)+1$ for a uniformly random labeled tree $T$ and two independently uniform vertices $a,b$. This connects random mappings with distances in random trees. Pitman explores probabilistic consequences of such correspondences; Heilman uses a tree–endofunction bijection to obtain concentration inequalities for random-tree statistics.</p>
</section>
<section class="references"><h3>References and further reading</h3>
<ol>
<li>A. Joyal, “Une théorie combinatoire des séries formelles,” <em>Advances in Mathematics</em> <strong>42</strong> (1981), 1–82. <a href="https://doi.org/10.1016/0001-8708(81)90052-9">DOI</a>.</li>
<li>M. Aigner and G. M. Ziegler, <em>Proofs from THE BOOK</em>, “Cayley's formula for the number of trees,” chapter on Cayley’s formula.</li>
<li>J. Pitman, “Random mappings, forests, and subsets associated with Abel–Cayley–Hurwitz multinomial expansions,” <em>Séminaire Lotharingien de Combinatoire</em> <strong>46</strong> (2001), Article B46h, 45 pp. <a href="https://statistics.berkeley.edu/tech-reports/593">Paper</a>.</li>
<li>S. Heilman, “Tree/Endofunction Bijections and Concentration Inequalities,” <em>Electronic Journal of Combinatorics</em> <strong>29</strong>(2) (2022), #P2.33. <a href="https://doi.org/10.37236/10560">DOI</a>.</li>
</ol></section>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-5" markdown="0">
<h2>V. Chapuy–Perarnau: a telescoping proof</h2>
<p class="lead"><strong class="emkey">Central idea.</strong> Functions $f:[n]\to[n]$ whose functional digraphs have exactly one vertex belonging to a directed cycle are in bijection with rooted trees on $[n]$. Chapuy and Perarnau compute the probability of this event by exploring a random function in rounds: the conditional probabilities telescope.</p>
<section><h3>1. From functions to rooted trees</h3>
<p>Let $[n]=\{1,\dots,n\}$, and choose $f:[n]\to[n]$ uniformly from the $n^n$ functions. Thus the values $f(v)$ are independent and uniform on $[n]$. The <em>functional digraph</em> has an arc $v\to f(v)$ for every vertex $v$; loops are allowed. A vertex is <em>cyclic</em> if it belongs to a directed cycle.</p>
<p>If $f$ has exactly one cyclic vertex $r$, its only cycle is the loop $r\to r$. Every other vertex eventually reaches $r$. Delete the loop, discard directions, and obtain a tree rooted at $r$. Conversely, orient each edge of a rooted tree toward its root and add a loop there. Hence</p>
$$\boxed{\bigl\{f:\text{exactly one cyclic vertex}\bigr\}\ \longleftrightarrow\ \bigl\{\text{rooted labeled trees}\bigr\}.}$$
<p>There are $n$ ways to root each labeled tree, so if $\mathcal T_n$ is the set of labeled trees on $[n]$, then</p>
$$\Pr(f\text{ has exactly one cyclic vertex})=\frac{n\,|\mathcal T_n|}{n^n}.$$
<div class="theorem"><strong>The probability identity (Chapuy–Perarnau).</strong> For a uniformly random function $f:[n]\to[n]$,
$$\boxed{\Pr(f\text{ has exactly one cyclic vertex})=\frac1n.}\tag{1}$$</div>
<p>Equation (1) immediately yields $|\mathcal T_n|=n^{n-2}$.</p></section>
<section><h3>2. Reveal the function in rounds</h3>
<p>Initially none of the outgoing arcs is known. An arc is <em>revealed</em> when we learn its destination; a vertex is <em>explored</em> when its outgoing arc has been revealed. Choose the smallest unexplored vertex, reveal its outgoing arc, then continue from the vertex reached. <em>End the round</em> when the newly revealed arc reaches a vertex whose outgoing arc is now already known (possibly the vertex from which that arc just left).</p>
<p>If unexplored vertices remain, start a new round at the smallest such vertex. Continue until every outgoing arc has been revealed. Let $K$ be the number of rounds and</p>
$$0=T_0\lt T_1\lt\cdots\lt T_K=n,$$
<p>where $T_i$ is the total number of explored vertices after round $i$. The $T_i$ and $K$ are random.</p>
<p><strong class="emkey">Example ($n=7$).</strong> Consider</p>
$$\begin{array}{c|ccccccc}v&amp;1&amp;2&amp;3&amp;4&amp;5&amp;6&amp;7\\\hline f(v)&amp;2&amp;2&amp;4&amp;2&amp;6&amp;3&amp;6\end{array}.$$
<p>The successive rounds are:</p><div class="table-wrap"><table><thead><tr><th>Round</th><th>Newly revealed arcs</th><th>Final destination</th><th>$T_i$</th></tr></thead><tbody>
<tr><td>1</td><td>$1\to2,\;2\to2$</td><td>$2$ (loop)</td><td>2</td></tr>
<tr><td>2</td><td>$3\to4,\;4\to2$</td><td>$2$ (earlier round)</td><td>4</td></tr>
<tr><td>3</td><td>$5\to6,\;6\to3$</td><td>$3$ (earlier round)</td><td>6</td></tr>
<tr><td>4</td><td>$7\to6$</td><td>$6$ (earlier round)</td><td>7</td></tr></tbody></table></div>
<p class="mini-note">Table 1. The closing arc in each round has a destination among the vertices visited by that time.</p>
<p>Each round after the first has attached to an earlier one, so this function has just one cyclic vertex, namely $2$.</p></section>
<section><h3>3. Why are all possible closing destinations equally likely?</h3>
<p><strong class="emkey">A distinction worth making.</strong> Just before a prospective closing arc of round $i$ is revealed, let $x_i$ be its source and $S_i$ the <em>set</em> of vertices visited so far, including $x_i$. On the event that this arc ends round $i$, $|S_i|=T_i$. Its destination $f(x_i)$ is a previously unrevealed function value.</p>
<p>Given the history before this reveal, the destination $f(x_i)$ is equally likely to be any vertex of $[n]$. The round ends precisely if this arc points into $S_i$, an event of probability $T_i/n$. Therefore, for each $w\in S_i$,</p>
$$\Pr\bigl(f(x_i)=w\mid f(x_i)\in S_i,\ \text{history before this reveal}\bigr)=\frac{1/n}{T_i/n}=\boxed{\frac1{T_i}}.\tag{2}$$
<p>Knowing <em>that</em> the round ends does not tell us <em>which</em> vertex of $S_i$ the closing arc reaches.</p>
<p><strong class="emkey">Why may we also condition on all the exploration sizes?</strong> Fix the <em>exploration skeleton</em>: the start of each round, its successive new vertices, all nonclosing arcs, and the point at which each round ends, but <em>not the destinations of the closing arcs</em>. Changing any closing destination to another vertex already visited in that round still ends the round at the same step. It changes neither the explored vertex set nor any later choice of starting vertex. Hence the skeleton, and in particular $(T_1,\ldots,T_K;K)$, carry no information favoring one allowed closing destination over another.</p>
<figure class="skeleton-figure"><div class="two-diagrams"><div class="mini-case"><strong>(a) $4\to2$</strong><svg aria-label="Edges one to two, two to two, three to four, and dashed closing arc four to 2." role="img" viewbox="0 0 360 150">
<defs><marker id="cayley-5-skel-a-arr" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#364e5f"></path></marker>
<marker id="cayley-5-skel-a-arr-close" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#ba6534"></path></marker></defs>
<g fill="none" stroke="#364e5f" stroke-linecap="round" stroke-width="2.3"><path d="M 39 64 L 104 64" marker-end="url(#cayley-5-skel-a-arr)"></path><path d="M 240 64 L 306 64" marker-end="url(#cayley-5-skel-a-arr)"></path><path d="M 108 60 C 85 12, 138 10, 115 60" marker-end="url(#cayley-5-skel-a-arr)"></path></g>
<g fill="none" stroke="#ba6534" stroke-dasharray="5 4" stroke-linecap="round" stroke-width="2.3"><path class="close-arrow" d="M 310 70 Q 212.0 150 114 71" marker-end="url(#cayley-5-skel-a-arr-close)"></path></g>
<circle cx="34" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="34" y="49">1</text><circle cx="111" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="111" y="49">2</text><circle cx="235" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="235" y="49">3</text><circle cx="313" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="313" y="49">4</text>
</svg></div><div class="mini-case"><strong>(b) $4\to3$</strong><svg aria-label="Edges one to two, two to two, three to four, and dashed closing arc four to 3." role="img" viewbox="0 0 360 150">
<defs><marker id="cayley-5-skel-b-arr" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#364e5f"></path></marker>
<marker id="cayley-5-skel-b-arr-close" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#ba6534"></path></marker></defs>
<g fill="none" stroke="#364e5f" stroke-linecap="round" stroke-width="2.3"><path d="M 39 64 L 104 64" marker-end="url(#cayley-5-skel-b-arr)"></path><path d="M 240 64 L 306 64" marker-end="url(#cayley-5-skel-b-arr)"></path><path d="M 108 60 C 85 12, 138 10, 115 60" marker-end="url(#cayley-5-skel-b-arr)"></path></g>
<g fill="none" stroke="#ba6534" stroke-dasharray="5 4" stroke-linecap="round" stroke-width="2.3"><path class="close-arrow" d="M 310 70 Q 274.0 139 238 71" marker-end="url(#cayley-5-skel-b-arr-close)"></path></g>
<circle cx="34" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="34" y="49">1</text><circle cx="111" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="111" y="49">2</text><circle cx="235" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="235" y="49">3</text><circle cx="313" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="313" y="49">4</text>
</svg></div></div><figcaption>Figure 1. Two completions of the same exploration skeleton. The dashed closing arc changes from $4\to2$ to $4\to3$. Both have $T_1=2, T_2=4$, although their numbers of cycles differ.</figcaption></figure>
<button aria-controls="cayley-5-pz2-panel" aria-expanded="false" class="pz-invite" id="cayley-5-pz2-open" type="button">PZoom ▸ Why does fixing the exploration skeleton preserve independence?</button>
<div class="pz-panel" hidden="" id="cayley-5-pz2-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>Suppose the start of each round, every continuation arc, and each stopping point are fixed. Could changing one closing destination to another already-visited vertex alter the skeleton or restrict another round's closing destination?</p></div>
<div class="pz-band pz-orange"><details id="cayley-5-pz2-hint"><summary>Optional hint</summary><p>The values $f(1),\ldots,f(n)$ are independent. Each closing arc comes from a different source and is restricted only to its own set $S_i$. Are these restrictions linked across rounds?</p></details></div>
<div class="pz-band pz-green"><button aria-controls="cayley-5-pz2-answer" aria-expanded="false" class="pz-full-btn" disabled="" id="cayley-5-pz2-full" type="button">Full explanation 🔒 — open the hint first</button><div class="pz-answer" hidden="" id="cayley-5-pz2-answer"><p>Fixing the skeleton specifies the continuation arcs and, for each closing source, the condition $f(x_i)\in S_i$. Changing its destination within $S_i$ does not affect the skeleton or the allowed destinations of other rounds. The restrictions concern distinct independent function values, so the closing destinations remain conditionally independent and equally likely within their respective sets. Hence events determined separately by these choices have probabilities that may be multiplied.</p></div></div></div>
<p>The skeleton fixes the continuation arcs and restricts each closing destination separately to $S_i$; it imposes no relation between different closing destinations. Since these arcs originate at distinct vertices whose function values were chosen independently, their destinations remain independent and equally likely over their respective sets $S_i$, even after the skeleton is fixed.</p><p>The conditions required for exactly one cyclic vertex depend separately on these closing destinations. They are therefore conditionally independent, so their probabilities may be multiplied.</p></section>
<section><h3>4. Which closing arcs give exactly one cyclic vertex?</h3>
<p><strong class="emkey">Round 1.</strong> Its closing arc necessarily creates a directed cycle. Let $x_1$ be the source of that arc. The cycle has length one precisely when $f(x_1)=x_1$. Since $x_1$ is one of the $T_1$ possible destinations, exactly one choice produces a loop. Hence</p>
$$\Pr(\text{first cycle is a loop}\mid\text{skeleton})=\boxed{\frac1{T_1}}.\tag{3}$$
<p><strong class="emkey">Round $i\ge2$.</strong> Exactly $T_{i-1}$ of the $T_i$ potential closing destinations lie in <em>previous</em> rounds. Choosing one of them attaches the new chain to an existing component and produces no new cycle. Any destination within the current round closes a new cycle. Thus</p>
$$\Pr(\text{no new cycle in round }i\mid\text{skeleton})=\boxed{\frac{T_{i-1}}{T_i}}.\tag{4}$$
<p>For example, suppose Round 1 reveals $1\to2$ and $2\to2$, and Round 2 begins with $3\to4$. Conditional on Round 2 ending with the outgoing arc of vertex $4$, its destination may be any of $1,2,3,4$, each with probability $1/4$.</p>
<figure class="four-figure"><div class="four-cases"><div class="mini-case"><strong>$f(4)=1$</strong><svg aria-label="Edges one to two, two to two, three to four, and dashed closing arc four to 1." role="img" viewbox="0 0 360 150">
<defs><marker id="cayley-5-four-1-arr" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#364e5f"></path></marker>
<marker id="cayley-5-four-1-arr-close" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#ba6534"></path></marker></defs>
<g fill="none" stroke="#364e5f" stroke-linecap="round" stroke-width="2.3"><path d="M 39 64 L 104 64" marker-end="url(#cayley-5-four-1-arr)"></path><path d="M 240 64 L 306 64" marker-end="url(#cayley-5-four-1-arr)"></path><path d="M 108 60 C 85 12, 138 10, 115 60" marker-end="url(#cayley-5-four-1-arr)"></path></g>
<g fill="none" stroke="#ba6534" stroke-dasharray="5 4" stroke-linecap="round" stroke-width="2.3"><path class="close-arrow" d="M 310 70 Q 173.5 150 37 71" marker-end="url(#cayley-5-four-1-arr-close)"></path></g>
<circle cx="34" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="34" y="49">1</text><circle cx="111" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="111" y="49">2</text><circle cx="235" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="235" y="49">3</text><circle cx="313" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="313" y="49">4</text>
</svg><span class="case-result safe">no new cycle</span></div><div class="mini-case"><strong>$f(4)=2$</strong><svg aria-label="Edges one to two, two to two, three to four, and dashed closing arc four to 2." role="img" viewbox="0 0 360 150">
<defs><marker id="cayley-5-four-2-arr" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#364e5f"></path></marker>
<marker id="cayley-5-four-2-arr-close" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#ba6534"></path></marker></defs>
<g fill="none" stroke="#364e5f" stroke-linecap="round" stroke-width="2.3"><path d="M 39 64 L 104 64" marker-end="url(#cayley-5-four-2-arr)"></path><path d="M 240 64 L 306 64" marker-end="url(#cayley-5-four-2-arr)"></path><path d="M 108 60 C 85 12, 138 10, 115 60" marker-end="url(#cayley-5-four-2-arr)"></path></g>
<g fill="none" stroke="#ba6534" stroke-dasharray="5 4" stroke-linecap="round" stroke-width="2.3"><path class="close-arrow" d="M 310 70 Q 212.0 150 114 71" marker-end="url(#cayley-5-four-2-arr-close)"></path></g>
<circle cx="34" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="34" y="49">1</text><circle cx="111" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="111" y="49">2</text><circle cx="235" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="235" y="49">3</text><circle cx="313" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="313" y="49">4</text>
</svg><span class="case-result safe">no new cycle</span></div><div class="mini-case"><strong>$f(4)=3$</strong><svg aria-label="Edges one to two, two to two, three to four, and dashed closing arc four to 3." role="img" viewbox="0 0 360 150">
<defs><marker id="cayley-5-four-3-arr" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#364e5f"></path></marker>
<marker id="cayley-5-four-3-arr-close" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#ba6534"></path></marker></defs>
<g fill="none" stroke="#364e5f" stroke-linecap="round" stroke-width="2.3"><path d="M 39 64 L 104 64" marker-end="url(#cayley-5-four-3-arr)"></path><path d="M 240 64 L 306 64" marker-end="url(#cayley-5-four-3-arr)"></path><path d="M 108 60 C 85 12, 138 10, 115 60" marker-end="url(#cayley-5-four-3-arr)"></path></g>
<g fill="none" stroke="#ba6534" stroke-dasharray="5 4" stroke-linecap="round" stroke-width="2.3"><path class="close-arrow" d="M 310 70 Q 274.0 139 238 71" marker-end="url(#cayley-5-four-3-arr-close)"></path></g>
<circle cx="34" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="34" y="49">1</text><circle cx="111" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="111" y="49">2</text><circle cx="235" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="235" y="49">3</text><circle cx="313" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="313" y="49">4</text>
</svg><span class="case-result newcycle">new cycle</span></div><div class="mini-case"><strong>$f(4)=4$</strong><svg aria-label="Edges one to two, two to two, three to four, and dashed closing arc four to 4." role="img" viewbox="0 0 360 150">
<defs><marker id="cayley-5-four-4-arr" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#364e5f"></path></marker>
<marker id="cayley-5-four-4-arr-close" markerheight="7" markerwidth="7" orient="auto" refx="6" refy="3"><path d="M0,0 L6,3 L0,6 Z" fill="#ba6534"></path></marker></defs>
<g fill="none" stroke="#364e5f" stroke-linecap="round" stroke-width="2.3"><path d="M 39 64 L 104 64" marker-end="url(#cayley-5-four-4-arr)"></path><path d="M 240 64 L 306 64" marker-end="url(#cayley-5-four-4-arr)"></path><path d="M 108 60 C 85 12, 138 10, 115 60" marker-end="url(#cayley-5-four-4-arr)"></path></g>
<g fill="none" stroke="#ba6534" stroke-dasharray="5 4" stroke-linecap="round" stroke-width="2.3"><path class="close-arrow" d="M 317 67 C 359 77, 351 122, 314 69" marker-end="url(#cayley-5-four-4-arr-close)"></path></g>
<circle cx="34" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="34" y="49">1</text><circle cx="111" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="111" y="49">2</text><circle cx="235" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="235" y="49">3</text><circle cx="313" cy="64" fill="#191919" r="4.6"></circle><text fill="#222" font-family="Georgia,serif" font-size="16" text-anchor="middle" x="313" y="49">4</text>
</svg><span class="case-result newcycle">new cycle</span></div></div><figcaption>Figure 2. Conditional on Round 2 closing from vertex $4$, the four equally likely destinations are $f(4)=1,2,3,$ or $4$. The choices $1,2$ avoid a new cycle, while $3,4$ create one. Hence the probability of avoiding a new cycle is $T_1/T_2=2/4$.</figcaption></figure>
</section>
<section><h3>5. The telescoping product</h3>
<button aria-controls="cayley-5-pz-panel" aria-expanded="false" class="pz-invite" id="cayley-5-pz-open" type="button">PZoom ▸ Can you discover the probability of having exactly one cyclic vertex?</button>
<div class="pz-panel" hidden="" id="cayley-5-pz-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>The first-round loop has probability $1/T_1$; in subsequent rounds the probabilities of avoiding a new cycle are $T_{i-1}/T_i$. What happens when you multiply them, knowing $T_K=n$?</p></div>
<div class="pz-band pz-orange"><details id="cayley-5-pz-hint"><summary>Optional hint</summary><p>Start by multiplying only the first two factors: $(1/T_1)(T_1/T_2)$. Then include the next factor. Which terms survive?</p></details></div>
<div class="pz-band pz-green"><button aria-controls="cayley-5-pz-answer" aria-expanded="false" class="pz-full-btn" disabled="" id="cayley-5-pz-full" type="button">Full explanation 🔒 — open the hint first</button><div class="pz-answer" hidden="" id="cayley-5-pz-answer"><p>Every intermediate factor cancels:
$$\frac1{T_1}\frac{T_1}{T_2}\frac{T_2}{T_3}\cdots\frac{T_{K-1}}{T_K}=\frac1{T_K}=\frac1n.$$
The result is the same for every possible exploration skeleton, so it remains $1/n$ after averaging over them.</p></div></div></div>
<p>A function has exactly one cyclic vertex if and only if the first round closes in a loop and every later round attaches to an earlier round. Conditional on the exploration skeleton, equations (3)–(4) and the independence of closing choices give</p>
$$\begin{aligned}\Pr(\text{exactly one cyclic vertex}\mid\text{skeleton})&amp;=\frac1{T_1}\cdot\frac{T_1}{T_2}\cdot\frac{T_2}{T_3}\cdots\frac{T_{K-1}}{T_K}\\[4pt]&amp;=\frac1{T_K}=\boxed{\frac1n}.\end{aligned}\tag{5}$$
<p>The probability is $1/n$ for <em>every</em> exploration skeleton. Averaging over these skeletons proves (1), and therefore</p>
$$\boxed{|\mathcal T_n|=n^{\,n-2}.}$$
<p><strong class="emkey">What this perspective adds.</strong> Joyal reorganizes the cycles of a function into a recoverable path; Chapuy and Perarnau instead reveal the function progressively. The same functional digraph leads to a counting proof through conditional probabilities. Its striking feature is that the randomness of the exploration lengths disappears in the telescoping product.</p></section>
<section class="references"><h3>Reference</h3><ol><li>G. Chapuy and G. Perarnau, “A Telescopic Proof of Cayley's Formula,” <em>American Mathematical Monthly</em> <strong>131</strong> (2024), no. 10, 899–902. <a href="https://doi.org/10.1080/00029890.2024.2396774">DOI</a> · <a href="https://arxiv.org/abs/2306.12918">Free preprint</a>.</li></ol></section>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-6" markdown="0">
<h2>VI. Riordan–Rényi: a recursion for labeled forests</h2>
<p><strong class="emkey">Central idea.</strong> Rather than count labeled trees directly, count forests whose components are rooted trees, with their roots forming a prescribed set. Deleting one of these roots gives a reversible decomposition and a recurrence. The resulting formula contains Cayley's theorem as the case of a single component.</p>
<div class="theorem"><strong>Forest-counting theorem.</strong> Let $A\subseteq[n]$ have $k$ vertices. Let $T_{n,k}$ be the number of forests on $[n]$ consisting of exactly $k$ rooted trees, with $A$ as the set of their roots. Then, for $1\le k\le n$,
$$\boxed{T_{n,k}=k\,n^{\,n-k-1}.}\tag{1}$$</div>
<p>Here a root is simply a designated vertex of its component; we do not orient the edges. By relabeling, take $A=\{1,\ldots,k\}$. When $k=1$, a forest counted by $T_{n,1}$ is just a labeled tree, and (1) becomes Cayley's formula.</p>
<section><h3>1. What happens when we delete vertex 1?</h3>
<p>Choose a forest $F$ counted by $T_{n,k}$, and suppose $\deg_F(1)=i$. Because no other vertex of $A$ lies in the component containing $1$, its $i$ neighbors lie in $[n]\setminus A$.</p>
<p>Deleting vertex $1$ breaks its component into $i$ components: two of its neighbors cannot remain connected after the deletion, for otherwise $F$ would have contained a cycle. The other $k-1$ components are unchanged. Thus the new forest has</p>
$$\boxed{(k-1)+i\text{ components}.}\tag{2}$$
<p>Together, the $i$ former neighbors of $1$ and the vertices $2,\ldots,k$ lie in pairwise distinct components of the new forest.</p>
<figure><svg aria-label="Schematic forest before and after deleting root 1. Before: root 1 has i neighbors u1, u2, through ui; other roots 2 through k have short descending edges. After: the i neighbors become roots of separate trees and the other k minus 1 rooted trees remain unchanged." role="img" viewbox="0 0 980 235">
<defs><marker id="cayley-6-arr" markerheight="8" markerwidth="8" orient="auto" refx="6.7" refy="3.1"><path d="M0 0 L7 3.1 L0 6.2 Z" fill="#111"></path></marker></defs>
<g fill="#111" font-family="Georgia,serif" text-anchor="middle"><text font-size="19" font-weight="bold" x="226" y="27">Before deletion</text><text font-size="19" font-weight="bold" x="738" y="27">After deletion</text></g>
<g fill="none" stroke="#111" stroke-linecap="round" stroke-width="1.4"><path d="M100 76L36 166 M100 76L88 166 M100 76L208 166"></path><path d="M309 76L309 119 M444 76L444 119"></path><path d="M759 76L759 119 M900 76L900 119"></path></g>
<g fill="#fff" stroke="#111" stroke-width="1.4"><circle cx="36" cy="166" r="3"></circle><circle cx="88" cy="166" r="3"></circle><circle cx="208" cy="166" r="3"></circle></g>
<g fill="#111" stroke="#111"><circle cx="100" cy="76" r="3"></circle><circle cx="309" cy="76" r="3"></circle><circle cx="444" cy="76" r="3"></circle><circle cx="544" cy="166" r="3"></circle><circle cx="603" cy="166" r="3"></circle><circle cx="699" cy="166" r="3"></circle><circle cx="759" cy="76" r="3"></circle><circle cx="900" cy="76" r="3"></circle></g>
<g fill="#111" font-family="Georgia,serif" font-size="17" text-anchor="middle">
<text x="100" y="60">1</text><text x="309" y="59">2</text><text x="444" y="59">k</text><text x="375" y="82">⋯</text>
<text x="36" y="190">u₁</text><text x="88" y="190">u₂</text><text x="151" y="171">⋯</text><text x="208" y="190">uᵢ</text>
<text x="544" y="145">u₁</text><text x="603" y="145">u₂</text><text x="650" y="169">⋯</text><text x="699" y="145">uᵢ</text><text x="759" y="59">2</text><text x="900" y="59">k</text><text x="831" y="82">⋯</text>
<text font-size="15" x="125" y="216">i neighbors of 1</text><text font-size="15" x="373" y="216">k−1 other roots</text><text font-size="15" x="622" y="216">i new roots</text><text font-size="15" x="830" y="216">k−1 unchanged roots</text></g>
<path d="M471 121 L514 121" fill="none" marker-end="url(#cayley-6-arr)" stroke="#111" stroke-width="1.4"></path><text font-family="Georgia,serif" font-size="14" text-anchor="middle" x="493" y="105">delete 1</text>
</svg><figcaption>Figure 1. Deleting root $1$ of degree $i$ separates its component into $i$ rooted trees, whose roots are its former neighbors $u_1,\ldots,u_i$. The other $k-1$ rooted trees remain unchanged; short downward edges indicate unshown portions of those components. Thus $k$ components become $k-1+i$.</figcaption></figure>
</section>
<section><h3>2. The reversible decomposition and its recurrence</h3>
<p>Let $B\subseteq[n]\setminus A$ be the set of the $i$ neighbors of $1$. There are $\binom{n-k}{i}$ choices for $B$. Deleting $1$ gives a forest on $[n]\setminus\{1\}$ with $k-1+i$ components, each containing exactly one member of</p>
$$A'=\{2,\ldots,k\}\cup B.$$
<p>For each fixed $B$, the number of such forests is $T_{n-1,k-1+i}$: the answer depends only on the size of the designated root set, not its labels.</p>
<p><strong class="emkey">Why is the construction reversible?</strong> Given one of these forests and its specified set $B$, reinsert vertex $1$ and connect it to every vertex of $B$. Their components are distinct, so no cycle is created. The resulting forest has exactly $k$ components, with root set $A$; moreover, the neighbors of $1$ are precisely $B$.</p>
<p>Summing over the possible values of $i$ gives the recurrence</p>
$$\boxed{T_{n,k}=\sum_{i=0}^{n-k}\binom{n-k}{i}T_{n-1,k-1+i}.}\tag{3}$$
<p>For $s\ge1$ we set $T_{s,0}=0$; this accounts for the impossible case $k=1$, $i=0$. Note that $T_{n,n}=1$, since the only forest with $n$ components is the edgeless forest.</p>
</section>
<section><h3>3. Solving the recurrence</h3>
<p>We prove (1) by induction on $n$. The case $n=1$ is immediate. For $n\ge2$, the case $k=n$ gives $T_{n,n}=1=n\,n^{-1}$.</p>
<p>Now fix $1\le k&lt;n$ and assume the formula is known for forests on $n-1$ vertices. Put $m=n-k$, so $m\ge1$. Substitution into (3) yields</p>
$$T_{n,k}=\sum_{i=0}^{m}\binom mi(k-1+i)(n-1)^{m-i-1}.\tag{4}$$
<p>For $k=1$ and $i=0$ the summand is interpreted as $0$, consistently with $T_{n-1,0}=0$. The useful observation is</p>
$$k-1+i=(n-1)-(m-i).$$
<p>Thus (4) becomes a difference of two sums. By the binomial theorem,</p>
$$\sum_{i=0}^{m}\binom mi(n-1)^{m-i}=n^m.$$
<p>For the other sum, use $(m-i)\binom mi=m\binom{m-1}i$ for $0\le i&lt;m$:</p>
$$\begin{aligned}\sum_{i=0}^{m}\binom mi(m-i)(n-1)^{m-i-1}
&amp;=m\sum_{i=0}^{m-1}\binom{m-1}i(n-1)^{m-1-i}\\
&amp;=mn^{m-1}.\end{aligned}$$
<p>Consequently,</p>
$$T_{n,k}=n^m-mn^{m-1}=(n-m)n^{m-1}=\boxed{k\,n^{n-k-1}}.$$
<p>This completes the induction.</p>
</section>
<section><h3>4. A small check: eight forests</h3>
<p>Take $n=4$, $A=\{1,2\}$, and $k=2$. The recurrence sorts the forests by the degree $i$ of vertex $1$:</p>
$$\begin{array}{c|ccc|c}i&amp;0&amp;1&amp;2&amp;\text{Total}\\\hline \binom{2}{i}T_{3,1+i}&amp;3&amp;2\cdot2=4&amp;1&amp;8\end{array}$$
<p>Therefore $T_{4,2}=8$, agreeing with the eight forests illustrated in <em>Proofs from THE BOOK</em>. The formula gives the same answer: $2\cdot4^{4-2-1}=8$.</p>
</section>
<section><h3>5. What this perspective adds</h3>
<p>The key move is to <em>generalize before recursing</em>.</p>
<button aria-controls="cayley-6-pz-panel" aria-expanded="false" class="pz-invite" id="cayley-6-pz-invite" type="button">PZoom ▸ Why not derive a recurrence for trees alone?</button>
<div class="pz-panel" hidden="" id="cayley-6-pz-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>Deleting a vertex of degree $i$ from a tree leaves what kind of graph? Can that graph always be counted by the number of trees on a smaller vertex set?</p></div>
<div class="pz-band pz-orange"><details id="cayley-6-pz-hint"><summary>Optional hint</summary><p>A tree may split into several components. What larger class of graphs includes all the results of deleting one vertex?</p></details></div>
</div>
<p>Deleting a vertex from a tree usually produces several components, so a recurrence involving tree counts alone does not close. The two-parameter family $T_{n,k}$ is exactly broad enough to remain stable under deletion. Once that family is introduced, the recursion is a reversible counting argument and the algebra reduces to the binomial theorem.</p>
<p>There is a revealing contrast with Pitman's proof: Pitman <em>joins</em> components while counting insertion histories; the present proof <em>deletes</em> a distinguished vertex and counts the resulting forests. Both lead to Cayley's formula, but they expose different mechanisms.</p>
</section>
<section class="refs"><h3>Source note</h3><p>The recursive argument follows the <em>Third Proof (Recursion)</em> in M. Aigner and G. M. Ziegler, <em>Proofs from THE BOOK</em>, chapter “Cayley's formula for the number of trees,” p. 144. The book attributes the idea essentially to Riordan and Rényi. See J. Riordan, “Forests of labeled trees,” <em>J. Combinatorial Theory</em> <strong>5</strong> (1968), 90–103, and A. Rényi, “Some remarks on the theory of trees” (1959), as cited there.</p></section>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-7" markdown="0">
<h2>VII. Cayley's polynomial identity: Rényi's proof by symmetry</h2>
<p class="lead"><strong class="emkey">Central idea.</strong> Weight each labeled tree by a monomial recording its vertex degrees. A judicious specialization gives an induction. Surprisingly, <em>symmetry and low degree</em> allow that one specialization to determine the entire polynomial.</p>
<p>Cayley stated the identity below in 1889, verifying a particular case. Rényi supplied a general inductive proof in work presented in 1969 and published in 1970. We use a concise divisibility version of the algebraic step in his argument.</p>
<div class="theorem"><strong>Cayley's polynomial identity.</strong> For $n\ge2$, let $\mathcal T_n$ be the set of labeled trees on $[n]=\{1,\ldots,n\}$ and put
$$C_n(x_1,\ldots,x_n)=\sum_{T\in\mathcal T_n}\prod_{i=1}^{n}x_i^{\deg_T(i)-1}.$$
Then
$$\boxed{C_n(x_1,\ldots,x_n)=(x_1+\cdots+x_n)^{n-2}.}\tag{1}$$
</div>
<p>Setting every $x_i=1$ gives $|\mathcal T_n|=n^{n-2}$, Cayley's formula. The polynomial identity gives more information: its coefficients also count trees with specified vertex degrees.</p>
<section><h3>1. Why weight a tree by $\prod_i x_i^{\deg_T(i)-1}$?</h3>
<p>For every vertex of a tree on $n\ge2$ vertices, $\deg_T(i)\ge1$. Thus the exponents are nonnegative.</p>
<button aria-controls="cayley-7-pz-leaf-panel" aria-expanded="false" class="pz-invite" id="cayley-7-pz-leaf-open" type="button">PZoom ▸ Can setting $x_i=0$ select precisely the trees in which $i$ is a leaf?</button>
<div class="pz-panel" hidden="" id="cayley-7-pz-leaf-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>The weight of a tree contains $x_i^{\deg_T(i)-1}$. Which terms of the sum survive when $x_i$ is set to zero? Consider a leaf and a nonleaf separately.</p></div>
<div class="pz-band pz-orange"><details><summary>Optional hint</summary><p>In a tree with at least two vertices, $\deg_T(i)\ge1$. When is the exponent $\deg_T(i)-1$ equal to zero, and when is it positive?</p></details></div>
</div>
<p>In particular, the factor belonging to a leaf is $x_i^0=1$: <em>setting $x_i=0$ retains precisely the trees in which $i$ is a leaf.</em></p>
<p>Two further observations make these weights especially useful.</p>
<p><strong class="emkey">Symmetry.</strong> Relabeling vertices permutes the trees and the corresponding variables, so $C_n$ is a symmetric polynomial.</p>
<p><strong class="emkey">Homogeneity.</strong> A tree has $n-1$ edges. The sum of its vertex degrees is $2(n-1)$; hence each monomial has degree</p>
$$\sum_{i=1}^{n}(\deg_T(i)-1)=2(n-1)-n=\boxed{n-2}.$$
<p>Consequently, $C_n$ is homogeneous of degree $n-2$.</p></section>
<section><h3>2. The combinatorial step: set $x_n=0$</h3>
<p>A term of $C_n(x_1,\ldots,x_{n-1},0)$ survives exactly when vertex $n$ is a leaf. Delete that leaf, leaving a tree $T'$ on $[n-1]$. Conversely, any $T'$ on $[n-1]$ and any chosen $j\in[n-1]$ give a unique tree $T$ with leaf $n$, by adding edge $jn$.</p>
<p>Attaching the leaf increases the degree of $j$ by one and does not change the other exponents. Therefore</p>
$$\prod_{i=1}^{n}x_i^{\deg_T(i)-1}=x_j\prod_{i=1}^{n-1}x_i^{\deg_{T'}(i)-1}.$$
<figure><svg aria-label="On the left path 1–2–3 with weight x sub 2. On right star centered at 2 with edges to 1, 3, and new leaf 4, of weight x sub 2 squared." role="img" viewbox="0 0 790 178">
<g fill="none" stroke="#213b52" stroke-linecap="round" stroke-width="2.7"><path d="M63 78 H269"></path><path d="M489 78 H695 M592 78 V24"></path></g>
<g fill="white" stroke="#173a59" stroke-width="2"><circle cx="63" cy="78" r="17"></circle><circle cx="166" cy="78" r="17"></circle><circle cx="269" cy="78" r="17"></circle><circle cx="489" cy="78" r="17"></circle><circle cx="592" cy="78" r="17"></circle><circle cx="695" cy="78" r="17"></circle><circle cx="592" cy="24" r="17"></circle></g>
<g dominant-baseline="central" fill="#173a59" font-family="Georgia,serif" font-size="18" text-anchor="middle"><text x="63" y="78">1</text><text x="166" y="78">2</text><text x="269" y="78">3</text><text x="489" y="78">1</text><text x="592" y="78">2</text><text x="695" y="78">3</text><text x="592" y="24">4</text><text font-size="27" x="380" y="78">→</text></g>
<g fill="#657a8c" font-family="Georgia,serif" font-size="18" text-anchor="middle"><text x="166" y="125">T', weight x₂</text><text x="592" y="125">T, weight x₂²</text><text font-size="14" x="683" y="27">new leaf</text></g>
</svg><figcaption>Figure 1. Attaching leaf $n=4$ at vertex $j=2$ multiplies the weight by $x_2$.</figcaption></figure>
<p>Every surviving tree is obtained exactly once from the pair $(T',j)$. Summing first over $j$ and then over $T'$ gives</p>
$$\boxed{C_n(x_1,\ldots,x_{n-1},0)=(x_1+\cdots+x_{n-1})C_{n-1}(x_1,\ldots,x_{n-1}).}\tag{2}$$
<p>For $n=2$, (1) is immediate: the unique tree has weight $1$. Assuming (1) for $n-1$, equation (2) becomes</p>
$$\boxed{C_n(x_1,\ldots,x_{n-1},0)=(x_1+\cdots+x_{n-1})^{n-2}.}\tag{3}$$
<p>We have proved the desired identity when $x_n=0$. Why should that determine a polynomial in <em>all</em> $n$ variables?</p>
</section>
<section><h3>3. The algebraic step: symmetry and low degree</h3>
<button aria-controls="cayley-7-pz-panel" aria-expanded="false" class="pz-invite" id="cayley-7-pz-open" type="button">PZoom ▸ Can a single specialization determine an entire symmetric polynomial?</button>
<div class="pz-panel" hidden="" id="cayley-7-pz-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>Suppose two symmetric polynomials in $n$ variables have degree less than $n$ and agree whenever $x_n=0$. Can they differ anywhere else? Try subtracting them.</p></div>
<div class="pz-band pz-orange"><details id="cayley-7-pz-hint"><summary>Optional hint</summary><p>For their difference $R$, what does $R(x_1,\ldots,x_{n-1},0)=0$ imply about divisibility by $x_n$? Use symmetry to consider the other variables. How large must the degree of a nonzero polynomial divisible by all $n$ variables be?</p></details></div>
<div class="pz-band pz-green"><button aria-controls="cayley-7-pz-answer" aria-expanded="false" class="pz-full-btn" disabled="" id="cayley-7-pz-full" type="button">Full explanation 🔒 — open the hint first</button><div class="pz-answer" hidden="" id="cayley-7-pz-answer"><p>The difference $R$ is symmetric and vanishes when $x_n=0$, so $x_n$ divides it. By symmetry, every $x_i$ divides $R$; hence $x_1x_2\cdots x_n$ divides $R$. A nonzero multiple of this product has degree at least $n$. Because $\deg R&lt;n$, we must have $R=0$. The two polynomials are identical.</p></div></div>
</div>
<div class="lemma"><strong>Symmetry lemma.</strong> If two symmetric polynomials $P,Q$ in $n$ variables have degree less than $n$ and agree when $x_n=0$, then $P=Q$.</div>
<p><strong class="emkey">Proof.</strong> Set $R=P-Q$. Regard $R$ as a polynomial in $x_n$, with coefficients that are polynomials in $x_1,\ldots,x_{n-1}$. Since $R(x_1,\ldots,x_{n-1},0)=0$, its constant term (with respect to $x_n$) is zero. Thus every term contains a factor $x_n$, so $x_n\mid R$. By symmetry, the same holds for every variable:</p>
$$x_i\mid R\quad (1\le i\le n)\quad\Longrightarrow\quad x_1x_2\cdots x_n\mid R.$$
<p>But a nonzero polynomial divisible by $x_1\cdots x_n$ has degree at least $n$, whereas $\deg R&lt;n$. Hence $R=0$ and $P=Q$. $\square$</p>
<p><strong class="emkey">Apply the lemma.</strong> Both $C_n$ and $(x_1+\cdots+x_n)^{n-2}$ are symmetric polynomials of degree $n-2&lt;n$. By (3), they agree at $x_n=0$. The lemma gives identity (1), completing the induction.</p>
<p><strong class="emkey">Rényi's coefficient viewpoint.</strong> A monomial of degree $n-2$ in $n$ variables must omit at least two variables. By symmetry, the coefficient of any monomial equals the coefficient of a rearranged monomial that omits $x_n$. Thus the specialization at $x_n=0$ determines <em>every</em> coefficient. This is how Rényi presents the final step; the divisibility lemma expresses the same idea in a compact form.</p>
</section>
<section><h3>4. What else does the polynomial identity give?</h3>
<p>The coefficient of $x_1^{d_1-1}\cdots x_n^{d_n-1}$ counts trees with $\deg_T(i)=d_i$. Applying the multinomial theorem to (1), if $d_i\ge1$ and $\sum_i d_i=2n-2$, we obtain</p>
$$\boxed{\bigl|\{T\in\mathcal T_n:\deg_T(i)=d_i\ \text{for all }i\}\bigr|=\frac{(n-2)!}{\prod_{i=1}^{n}(d_i-1)!}.}$$
<p>This is the same degree-counting formula derived from Prüfer sequences, but it has emerged here without encoding any tree.</p>
<p><strong class="emkey">A bridge to Kirchhoff.</strong> Rényi also considered the corresponding weighted polynomial for spanning trees of an arbitrary graph $G$. Give edge $\{i,j\}$ the weight $x_ix_j$. A spanning tree then has edge-weight product</p>
$$\prod_{\{i,j\}\in E(T)}x_ix_j=\Bigl(\prod_{i=1}^{n}x_i\Bigr)\Bigl(\prod_{i=1}^{n}x_i^{\deg_T(i)-1}\Bigr).$$
<p>The weighted Matrix–Tree Theorem therefore links the polynomial for $G$ to a Laplacian cofactor. Our seventh perspective returns us to the linear-algebraic third perspective.</p>
<p><strong class="emkey">What this perspective adds.</strong> Rényi replaces explicit enumeration by <em>determination</em>: symmetry, low degree, and a single specialization force the whole polynomial. The motivating combinatorial operation is as elementary as deleting a leaf.</p>
</section>
<section class="references"><h3>References</h3><ol>
<li>A. Cayley, “A theorem on trees,” <em>Quarterly Journal of Pure and Applied Mathematics</em> <strong>23</strong> (1889), 376–378.</li>
<li>A. Rényi, “On the enumeration of trees,” in <em>Combinatorial Structures and Their Applications</em>, Proceedings of the Calgary International Conference (1969), Gordon and Breach, New York, 1970, 355–360. <a href="https://lib.ysu.am/disciplines_bk/0d01f77d87e64b58dd7286adf86caa97.pdf">Reproduced in <em>Selected Papers of Alfréd Rényi</em>, vol. 3, pp. 577–580.</a></li>
</ol></section>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<section class="cayley-perspective" id="perspective-8" markdown="0">
<h2>VIII. Child positions and generating polynomials</h2>
<p class="lead"><strong class="emkey">Central idea.</strong> Assign each vertex a prescribed number of ordered child positions, then fill the positions one at a time, always attaching the root of another component. This gives a reversible way to count rooted forests. Forgetting the child orders produces factorial weights, and a generating polynomial then gives Cayley's formula—and counts trees subject to degree restrictions.</p>
<section><h3>1. From degree sequences to a polynomial</h3>
<p>For a labeled tree $T$ on $[n]=\{1,\ldots,n\}$, where $n\ge2$, write $d_i=\deg_T(i)$ and $a_i=d_i-1$. Since $T$ has $n-1$ edges,</p>
$$\sum_{i=1}^n a_i=n-2,\qquad a_i\ge0.$$
<p>The coefficient $[z^{n-2}](1+z+\cdots+z^{n-2})^n$ counts the possible assignments of the excess degrees $a_i$; it does not count the trees realizing each assignment. What coefficients would supply the missing multiplicities?</p>
<p>Our answer will be the factorially weighted polynomial</p>
$$\boxed{\displaystyle (n-2)!\,[z^{n-2}]\left(\sum_{j=0}^{n-2}\frac{z^j}{j!}\right)^n.}\tag{1}$$
<p>We shall prove <em>directly from the structure of trees</em> why this expression counts them. The key is a lemma about rooted forests.</p></section>
<section><h3>2. Fill the child positions</h3>
<p>Let $1\le k\le n$ and prescribe nonnegative integers $a_1,\ldots,a_n$ satisfying $\sum_i a_i=n-k$.</p>
<p><strong class="emkey">Our aim is to construct all rooted forests on $[n]$ satisfying these prescribed numbers of children, and to count them.</strong></p>
<p>More precisely, we consider forests of $k$ rooted trees in which vertex $i$ has exactly $a_i$ children. We impose a linear ordering on the children of each vertex, <em>independently of the numerical labels they already have</em>. The $k$ rooted components themselves are not ordered.</p>
<p>For example, if the children of vertex $4$ are $2,5,8$, we might assign</p>
$$ (4,1)\longrightarrow5,\qquad (4,2)\longrightarrow2,\qquad (4,3)\longrightarrow8. $$
<p>This represents the ordering $(5,2,8)$. <strong>The second coordinate specifies the child's position, not its vertex label.</strong></p>
<p><strong class="emkey">The construction.</strong> Begin with $n$ isolated vertices, each regarded as a rooted tree of one vertex. Thus</p>
$$F_0=\bigl\{\{1\},\{2\},\ldots,\{n\}\bigr\}$$
<p>has $n$ components. Give vertex $i$ exactly $a_i$ child positions $(i,1),\ldots,(i,a_i)$. <strong class="emkey">We fill these positions in lexicographic order:</strong> first in increasing order of vertex labels $i$, then in increasing order of position numbers at each vertex. This order is fixed <em>before</em> any attachments. Thus the vertex receiving the next child is predetermined; we choose only which eligible component root becomes that child.</p>
<p>To fill a position belonging to vertex $i$, attach to $i$ the root of any component <em>other than the component containing $i$</em>. Each attachment joins two components. After $n-k$ attachments, the resulting forest has exactly $k$ rooted trees with the prescribed numbers of children. The number of components decreases as follows:</p>
$$\boxed{n\longrightarrow n-1\longrightarrow\cdots\longrightarrow k.}$$
<button aria-controls="cayley-8-pz-root-panel" aria-expanded="false" class="pz-invite" id="cayley-8-pz-root-open" type="button">PZoom ▸ Why does the choice count depend only on the number of components?</button>
<div class="pz-panel" hidden="" id="cayley-8-pz-root-panel">
<div class="pz-band pz-blue"><h3>Pause and think</h3><p>Suppose the partially built forest has $m$ components. A child position belongs to vertex $i$. How many existing component roots can be attached at that position without creating a cycle?</p></div>
<div class="pz-band pz-orange"><details><summary>Optional hint</summary><p>Every component has exactly one root. One component is forbidden: the one containing $i$. Does it matter how many vertices that component has?</p></details></div></div>
<p><strong class="emkey">Counting the choices.</strong> Since the receiving vertex is predetermined, the only choice is a child. When the current forest has $m$ components, exactly one component contains that vertex; the roots of the other $m-1$ components are eligible. Thus the numbers of choices, in succession, are</p>
$$n-1,\ n-2,\ \ldots,\ k.$$
<figure><svg aria-label="Four stages. Four isolated vertices; then edge 1 to 3; then edges 1 to 3 and 1 to 4; finally edge 2 to 1, forming one rooted tree. The number of components drops from four to one." role="img" viewbox="0 0 820 178">
<defs><g id="cayley-8-vertex"><circle fill="white" r="13" stroke="#173a59" stroke-width="1.7"></circle></g></defs>
<g fill="#657b8b" font-family="Georgia,serif" font-size="16" text-anchor="middle"><text x="92" y="22">Start</text><text x="298" y="22">After (1,1)</text><text x="503" y="22">After (1,2)</text><text x="708" y="22">After (2,1)</text></g>
<g stroke="#253a49" stroke-linecap="round" stroke-width="2.5"><path d="M298 69V124"></path><path d="M503 69L466 124 M503 69L540 124"></path><path d="M708 48V88 M708 88L671 129 M708 88L745 129"></path></g>
<g dominant-baseline="central" fill="#173a59" font-family="Georgia,serif" font-size="16" text-anchor="middle">
<use href="#cayley-8-vertex" x="38" y="124"></use><text x="38" y="124">1</text><use href="#cayley-8-vertex" x="74" y="124"></use><text x="74" y="124">2</text><use href="#cayley-8-vertex" x="110" y="124"></use><text x="110" y="124">3</text><use href="#cayley-8-vertex" x="146" y="124"></use><text x="146" y="124">4</text>
<use href="#cayley-8-vertex" x="243" y="124"></use><text x="243" y="124">2</text><use href="#cayley-8-vertex" x="298" y="69"></use><text x="298" y="69">1</text><use href="#cayley-8-vertex" x="298" y="124"></use><text x="298" y="124">3</text><use href="#cayley-8-vertex" x="353" y="124"></use><text x="353" y="124">4</text>
<use href="#cayley-8-vertex" x="426" y="69"></use><text x="426" y="69">2</text><use href="#cayley-8-vertex" x="503" y="69"></use><text x="503" y="69">1</text><use href="#cayley-8-vertex" x="466" y="124"></use><text x="466" y="124">3</text><use href="#cayley-8-vertex" x="540" y="124"></use><text x="540" y="124">4</text>
<use href="#cayley-8-vertex" x="708" y="48"></use><text x="708" y="48">2</text><use href="#cayley-8-vertex" x="708" y="88"></use><text x="708" y="88">1</text><use href="#cayley-8-vertex" x="671" y="129"></use><text x="671" y="129">3</text><use href="#cayley-8-vertex" x="745" y="129"></use><text x="745" y="129">4</text>
</g><g fill="#657b8b" font-family="Georgia,serif" font-size="14" text-anchor="middle"><text x="92" y="166">4 components</text><text x="298" y="166">3 components</text><text x="503" y="166">2 components</text><text x="708" y="166">1 component</text></g></svg>
<figcaption>Figure 1. One construction for $(a_1,a_2,a_3,a_4)=(2,1,0,0)$. The positions are filled in the displayed order; the available choice counts are $3,2,1$.</figcaption></figure>
<div class="theorem"><strong>Child-position counting lemma.</strong> For every $(a_1,\ldots,a_n)$ with $\sum_i a_i=n-k$, the number of such ordered-child rooted forests is $$\boxed{\displaystyle \frac{(n-1)!}{(k-1)!}.}\tag{2}$$</div>
<p><strong class="emkey">Proof.</strong> The vertex receiving each child is predetermined by the fixed order; we count only which eligible root becomes that child. Thus the product $(n-1)(n-2)\cdots k$ counts construction histories. We must show that <em>every completed ordered-child forest is obtained by exactly one such history</em>.</p>
<p>Take any completed ordered-child forest $F$ with the prescribed child counts. We shall reconstruct $F$ using our procedure. <em>Starting afresh with $n$ isolated vertices</em>, insert the edges of $F$ in our predetermined order of child positions. For example, the final tree in Figure 1 is reconstructed by inserting $1\to3$, then $1\to4$, then $2\to1$.</p>
<p>Consider the next child position $(i,t)$ in the fixed order. <em>Look at the completed forest $F$ and identify the vertex $v$ occupying this position.</em> We must now insert the edge $i\to v$, making $v$ the $t$-th child of $i$. This attachment is permitted: since the edge $i\to v$ has not yet been inserted, $v$ has no parent in the partially constructed forest and is therefore the root of its component. Furthermore, $i$ and $v$ belong to different components; otherwise, inserting $i\to v$ would create a cycle in $F$.</p>
<p>Thus each edge of $F$ is an allowed attachment. Because $F$ specifies the occupant of every child position, the fixed order also determines its <em>unique</em> construction history. $\square$</p><p><strong class="emkey">Freedom of order.</strong> The lexicographic order is chosen for convenience. Any linear ordering of the child positions fixed before the construction begins gives the same enumeration: the proof applies without change.</p>
<p><strong class="emkey">The factorials now have a meaning.</strong> Forget the ordering of children. Each ordinary rooted forest with the specified child counts has exactly $\prod_i a_i!$ orderings of its children. Therefore the number of <em>unordered-child</em> rooted forests with these counts is</p>
$$\boxed{\displaystyle F_{n,k}(\mathbf a)=\frac{(n-1)!}{(k-1)!\prod_{i=1}^n a_i!}.}\tag{3}$$
<p>The factorial denominators merely compensate for child orderings introduced to make the construction transparent.</p></section>
<section><h3>3. The rooted-tree polynomial and Cayley's identity</h3>
<p>Take $k=1$. Let $\mathcal R_n$ be the set of all rooted labeled trees on $[n]$, and let $c_i(R)$ be the number of children of vertex $i$. By (3), for each nonnegative $\mathbf a$ with $\sum_i a_i=n-1$, exactly $(n-1)!/\prod_i a_i!$ rooted trees have $c_i(R)=a_i$. Hence, by the multinomial theorem,</p>
$$\boxed{\displaystyle H_n(x_1,\ldots,x_n):=\sum_{R\in\mathcal R_n}\prod_i x_i^{c_i(R)}=(x_1+\cdots+x_n)^{n-1}.}\tag{4}$$
<p>Now start instead with an <em>unrooted</em> labeled tree $T$, and choose its root $r$. The root has $d_r$ children; every other vertex $i$ has $d_i-1$ children. Thus</p>
$$\prod_i x_i^{c_i(T,r)}=x_r\prod_i x_i^{d_i(T)-1}.$$
<p>Summing over all choices of $r$ and then over all unrooted trees gives</p>
$$H_n=(x_1+\cdots+x_n)\sum_{T\in\mathcal T_n}\prod_{i=1}^n x_i^{d_i(T)-1}.$$
<p>Compare with (4) and cancel the nonzero polynomial $x_1+\cdots+x_n$. We obtain <strong class="emkey">Cayley's polynomial identity</strong>:</p>
$$\boxed{\displaystyle \sum_{T\in\mathcal T_n}\prod_{i=1}^n x_i^{d_i(T)-1}=(x_1+\cdots+x_n)^{n-2}.}\tag{5}$$
<p>At $x_1=\cdots=x_n=1$, this gives $|\mathcal T_n|=n^{n-2}$.</p></section>
<section><h3>4. Return to the generating polynomial: degree restrictions</h3>
<p>For a tree $T$, distinguish an edge $e$ and delete it. The endpoints of $e$ become the roots of two rooted trees. <em>Every</em> vertex $i$ then has exactly $a_i=d_i(T)-1$ children. Conversely, joining the two roots of any such forest recovers a unique pair $(T,e)$: a tree with a distinguished edge. The two components are not ordered, so no additional factor of $2$ is involved.</p>
<p>Fix positive integers $d_1,\ldots,d_n$ with $\sum_i d_i=2(n-1)$. Each tree with these degrees has $n-1$ edges and hence gives rise to $n-1$ different pairs $(T,e)$, or equivalently, to $n-1$ corresponding two-component rooted forests. Therefore,</p>
$$ (n-1)\,\#\{T\in\mathcal T_n:\deg_T(i)=d_i\text{ for all }i\}=F_{n,2}(d_1-1,\ldots,d_n-1). $$
<p>Applying Formula (3) with $k=2$ gives</p>
$$\boxed{\displaystyle \#\{T\in\mathcal T_n:\deg_T(i)=d_i\text{ for all }i\}=\frac{(n-2)!}{\prod_{i=1}^n(d_i-1)!}.}\tag{6}$$
<p>The denominator supplies the factorial weights promised in (1).</p>
<p><strong class="emkey">Arbitrary degree restrictions.</strong> If vertex $i$ is required to have degree in $D_i\subseteq\{1,\ldots,n-1\}$, its permitted excess degrees are $d-1$ with $d\in D_i$. Summing (6) over admissible degree sequences yields</p>
$$\boxed{\displaystyle N(D_1,\ldots,D_n)=(n-2)!\,[z^{n-2}]\prod_{i=1}^n\left(\sum_{d\in D_i}\frac{z^{d-1}}{(d-1)!}\right).}\tag{7}$$
<p>With no restrictions on vertex degrees, each factor may be replaced by $e^z$ without changing the coefficient of $z^{n-2}$. Thus (7) becomes</p>
$$(n-2)!\,[z^{n-2}]e^{nz}=n^{n-2}.$$
<p>If all degrees are at most $2$, we may use $1+z$ for each factor, giving $(n-2)!\binom n2=n!/2$, the number of labeled paths ($n\ge2$). If all degrees are at most $3$, we may use $1+z+z^2/2$ for each factor, which counts labeled trees of maximum degree at most $3$.</p></section>
<section><h3>5. What this perspective adds</h3>
<p><strong class="emkey">Prescribe, order, fill, count, and forget.</strong> Introducing ordered child positions makes the enumeration of ordered-child forests independent of the distribution of children among the vertices. Filling the positions individually in a predetermined order gives a simple product of successive numbers of eligible roots; each completed ordered-child forest has exactly one such construction history. Forgetting the child orders restores the dependence on the prescribed child counts through factorial denominators.</p>
<p><strong class="emkey">Relation to the literature.</strong> The prescribed-child-count formula (3) and the multivariate forest polynomial are classical; see Pitman [1, Theorem 6 and equation (16)]. Pitman [1, Section 2] counts by choosing the entire set of children of each vertex at once, and his coalescent construction [2] joins rooted components one edge at a time. Guo and Guo [3, Corollaries 4.8 and 4.9 in the preprint] use a recursive construction to count labeled plane trees with prescribed child counts, then remove the child orders. Ekhad and Zeilberger [4] state the specialization of (7) to a common set of permitted degrees, invoking Lagrange inversion.</p>
<p>The approach here connects these ideas through the direct filling of prescribed, ordered child positions. It explains the factorial weights of the generating polynomial without requiring Prüfer sequences or Lagrange inversion. We claim <em>expository clarity</em>, not historical priority.</p>
<p><strong class="emkey">A broader counting principle.</strong> Sometimes an object becomes easier to count when we give it more structure rather than less. Counting the enriched objects and then forgetting the auxiliary structure can reveal multiplicities that are otherwise less transparent.</p></section>
<section class="references"><h3>References</h3><ol><li>J. Pitman, “Enumerations of trees and forests related to branching processes and random walks,” in <em>Microsurveys in Discrete Probability</em>, DIMACS Series in Discrete Mathematics and Theoretical Computer Science, <strong>41</strong> (1998), 163–180. <a href="https://statistics.berkeley.edu/sites/default/files/tech-reports/482.pdf">1997 technical report (PDF)</a>.</li><li>J. Pitman, “Coalescent random forests,” <em>Journal of Combinatorial Theory, Series A</em>, <strong>85</strong> (1999), 165–193. <a href="https://www.stat.berkeley.edu/~pitman/457.pdf">Online PDF</a>.</li><li>S. Guo and V. J. W. Guo, “A recursive algorithm for trees and forests,” <em>Discrete Mathematics</em>, <strong>340</strong> (2017), 695–703. <a href="https://arxiv.org/abs/1702.01744">arXiv:1702.01744</a>.</li><li>S. B. Ekhad and D. Zeilberger, “Automated Counting and Statistical Analysis of Labeled Trees with Degree Restrictions,” <a href="https://arxiv.org/abs/2201.07326">arXiv:2201.07326</a> (2022).</li></ol></section>
<p class="cayley-back"><a href="#essay-contents">Back to essay contents ↑</a></p>
</section>

<script>
(()=>{const section=document.getElementById("perspective-1");const byId=id=>document.getElementById("cayley-1-"+id);
(function(){
  section.querySelectorAll('.pzoom-ladder').forEach(function(box){
    const hint=box.querySelector('.pz-hint');
    const button=box.querySelector('.pz-explanation button');
    const explanation=box.querySelector('.pz-explanation .pz-body');
    hint.addEventListener('toggle',function(){
      if(hint.open){ button.disabled=false; button.removeAttribute('aria-describedby'); }
    });
    button.addEventListener('click',function(){
      if(button.disabled)return;
      const expanded=button.getAttribute('aria-expanded')==='true';
      button.setAttribute('aria-expanded',String(!expanded));
      explanation.hidden=expanded;
      if(!expanded && window.MathJax && typeof window.MathJax.typesetPromise==='function'){
        window.MathJax.typesetPromise([explanation]).catch(function(){});
      }
    });
  });
})();
})();
(()=>{const section=document.getElementById("perspective-2");const byId=id=>document.getElementById("cayley-2-"+id);

(function(){
  const box=byId('pz-factorial');
  if(!box)return;
  const hint=box.querySelector('#cayley-2-pz-factorial-hint');
  const button=box.querySelector('#cayley-2-pz-factorial-full-toggle');
  const explanation=box.querySelector('#cayley-2-pz-factorial-full');
  hint.addEventListener('toggle',function(){
    if(hint.open){
      button.disabled=false;
      button.removeAttribute('aria-describedby');
    }
  });
  button.addEventListener('click',function(){
    if(button.disabled)return;
    const expanded=button.getAttribute('aria-expanded')==='true';
    button.setAttribute('aria-expanded',String(!expanded));
    explanation.hidden=expanded;
    if(!expanded && window.MathJax && typeof window.MathJax.typesetPromise==='function'){
      window.MathJax.typesetPromise([explanation]).catch(function(){});
    }
  });
})();

})();
(()=>{const section=document.getElementById("perspective-3");const byId=id=>document.getElementById("cayley-3-"+id);

(function(){
 const box=byId('pz-laplacian');
 if(!box)return;
 const hint=box.querySelector('#cayley-3-pz-laplacian-hint');
 const button=box.querySelector('#cayley-3-pz-laplacian-full-toggle');
 const explanation=box.querySelector('#cayley-3-pz-laplacian-full');
 hint.addEventListener('toggle',function(){
  if(hint.open){button.disabled=false;button.removeAttribute('aria-describedby');}
 });
 button.addEventListener('click',function(){
  if(button.disabled)return;
  const expanded=button.getAttribute('aria-expanded')==='true';
  button.setAttribute('aria-expanded',String(!expanded));
  explanation.hidden=expanded;
  if(!expanded && window.MathJax && typeof window.MathJax.typesetPromise==='function'){
   window.MathJax.typesetPromise([explanation]).catch(function(){});
  }
 });
})();

})();
(()=>{const section=document.getElementById("perspective-4");const byId=id=>document.getElementById("cayley-4-"+id);

(()=>{const open=byId('pz-open'),panel=byId('pz-panel'),hint=byId('pz-hint'),full=byId('pz-full'),answer=byId('pz-answer');
open.addEventListener('click',()=>{const show=panel.hidden;panel.hidden=!show;open.setAttribute('aria-expanded',String(show));open.textContent=(show?'PZoom ▾ ':'PZoom ▸ ')+'How can a tree remember which path came from the cyclic vertices?';});
hint.addEventListener('toggle',()=>{if(hint.open){full.disabled=false;full.textContent='Full explanation ▸';}});
full.addEventListener('click',()=>{if(full.disabled)return;const show=answer.hidden;answer.hidden=!show;full.setAttribute('aria-expanded',String(show));full.textContent=show?'Full explanation ▾':'Full explanation ▸';});
const open2=byId('pz-open-2'),panel2=byId('pz-panel-2'),hint2=byId('pz-hint-2'),full2=byId('pz-full-2'),answer2=byId('pz-answer-2');
open2.addEventListener('click',()=>{const show=panel2.hidden;panel2.hidden=!show;open2.setAttribute('aria-expanded',String(show));open2.textContent=(show?'PZoom ▾ ':'PZoom ▸ ')+'Can the reconstructed function have a cycle outside the distinguished path?';});
hint2.addEventListener('toggle',()=>{if(hint2.open){full2.disabled=false;full2.textContent='Full explanation ▸';}});
full2.addEventListener('click',()=>{if(full2.disabled)return;const show=answer2.hidden;answer2.hidden=!show;full2.setAttribute('aria-expanded',String(show));full2.textContent=show?'Full explanation ▾':'Full explanation ▸';});})();

})();
(()=>{const section=document.getElementById("perspective-5");const byId=id=>document.getElementById("cayley-5-"+id);

(()=>{function attach(prefix,label){
const trigger=byId(prefix+'-open'),panel=byId(prefix+'-panel'),hint=byId(prefix+'-hint'),full=byId(prefix+'-full'),answer=byId(prefix+'-answer');
if(!trigger||!panel||!hint||!full||!answer)return;
trigger.addEventListener('click',()=>{const show=panel.hidden;panel.hidden=!show;trigger.setAttribute('aria-expanded',String(show));trigger.textContent=(show?'PZoom ▾ ':'PZoom ▸ ')+label;});
hint.addEventListener('toggle',()=>{if(hint.open){full.disabled=false;full.textContent='Full explanation ▸';}});
full.addEventListener('click',()=>{if(full.disabled)return;const show=answer.hidden;answer.hidden=!show;full.setAttribute('aria-expanded',String(show));full.textContent=show?'Full explanation ▾':'Full explanation ▸';});
}
attach('pz2','Why does fixing the exploration skeleton preserve independence?');
attach('pz','Can you discover the probability of having exactly one cyclic vertex?');
})();

})();
(()=>{const section=document.getElementById("perspective-6");const byId=id=>document.getElementById("cayley-6-"+id);

(()=>{const invite=section.querySelector('#cayley-6-pz-invite'),panel=section.querySelector('#cayley-6-pz-panel');
if(!invite||!panel)return;
invite.addEventListener('click',()=>{const expanding=panel.hidden;panel.hidden=!expanding;
invite.setAttribute('aria-expanded',String(expanding));
invite.innerHTML=(expanding?'PZoom ▾ ':'PZoom ▸ ')+'Why not derive a recurrence for trees alone?';});
})();

})();
(()=>{const section=document.getElementById("perspective-7");const byId=id=>document.getElementById("cayley-7-"+id);
(()=>{
function attachInvitation(buttonId,panelId,title){
  const button=byId(buttonId),panel=byId(panelId);
  button.addEventListener('click',()=>{
    const show=panel.hidden;panel.hidden=!show;
    button.setAttribute('aria-expanded',String(show));
    button.innerHTML=(show?'PZoom ▾ ':'PZoom ▸ ')+title;
    if(window.MathJax&&MathJax.typesetPromise) MathJax.typesetPromise([button]).catch(()=>{});
    if(show&&window.MathJax&&MathJax.typesetPromise) MathJax.typesetPromise([panel]).catch(()=>{});
  });
}
attachInvitation('pz-leaf-open','pz-leaf-panel','Can setting $x_i=0$ select precisely the trees in which $i$ is a leaf?');
attachInvitation('pz-open','pz-panel','Can a single specialization determine an entire symmetric polynomial?');
const hint=byId('pz-hint'),full=byId('pz-full'),answer=byId('pz-answer');
hint.addEventListener('toggle',()=>{if(hint.open){full.disabled=false;full.textContent='Full explanation ▸';}});
full.addEventListener('click',()=>{if(full.disabled)return;const show=answer.hidden;answer.hidden=!show;full.setAttribute('aria-expanded',String(show));full.textContent=show?'Full explanation ▾':'Full explanation ▸';});
})();

})();
(()=>{const section=document.getElementById("perspective-8");const byId=id=>document.getElementById("cayley-8-"+id);
(()=>{const b=byId('pz-root-open'),p=byId('pz-root-panel');b.addEventListener('click',()=>{const show=p.hidden;p.hidden=!show;b.setAttribute('aria-expanded',String(show));b.textContent=(show?'PZoom ▾ ':'PZoom ▸ ')+'Why does the choice count depend only on the number of components?';if(show&&window.MathJax?.typesetPromise)MathJax.typesetPromise([p]).catch(()=>{});});})();
})();
</script>
{% endraw %}

<a id="concluding-synthesis"></a>

## Concluding synthesis

We began with one enumeration: $\lvert \mathcal T_n\rvert=n^{n-2}$. We have arrived at it by eight routes. Looking back, we find that the routes are neither entirely separate nor merely different versions of the same argument. Certain mathematical ideas recur, sometimes in unexpectedly different forms.

### 1. Bijections, histories and constant-size fibers

Let $f:A\to B$ be a map between finite sets. If every element of $B$ has exactly $m\ge1$ preimages, then

$$\boxed{\lvert A\rvert=m\lvert B\rvert.}$$

In **Prüfer’s proof**, the encoding $\mathcal T_n\to[n]^{n-2}$ is a bijection: every fiber has size $1$. In **Joyal’s proof**, functions on $[n]$ correspond bijectively to triples $(T,a,b)$, where $T$ is a labeled tree and $a,b$ are an ordered pair of vertices, possibly equal. Forgetting the distinguished vertices gives fibers of size $n^2$, so $n^n=n^2\lvert \mathcal T_n\rvert$.

In **Pitman’s proof**, each rooted tree extending a fixed $k$-component rooted forest $F_k$ has precisely $(k-1)!$ histories. Thus

$$n^{k-1}(k-1)!=N(F_k)(k-1)!.$$

Prüfer establishes invertibility; Joyal uses invertibility followed by forgetting marks; Pitman establishes uniform multiplicity. The eighth perspective also introduces order to make a construction reversible, then forgets the order, dividing by the number of orderings for the prescribed child counts.

When a direct bijection is difficult to construct, look for a correspondence having constant-size fibers. The degree classes in the next sections, by contrast, need not have equal sizes.

### 2. Forests: enlarging the family of objects

Pitman starts with a forest and joins its components. Riordan and Rényi delete a distinguished root, leaving a forest. The child-position construction starts with isolated vertices and stops at a prescribed number of components. Their three enumeration problems impose different restrictions:

**Pitman:** a fixed rooted forest $F_k$ with $k$ components must be extended, preserving its arcs. The number of rooted extensions is

$$\boxed{N(F_k)=n^{k-1}.}$$

**Riordan–Rényi:** a particular set of $k$ roots is prescribed. The number of rooted forests is

$$\boxed{T_{n,k}=k\,n^{n-k-1}.}$$

**Child positions:** the number of children $a_i$ of each vertex is prescribed, with $\sum_i a_i=n-k$. The number of unordered-child rooted forests is

$$\boxed{F_{n,k}(a_1,\ldots,a_n)=\frac{(n-1)!}{(k-1)!\prod_i a_i!}.}$$

The connection between the second and eighth perspectives is particularly revealing. In Pitman’s construction, when there are $j$ components, we have

$$\underbrace{n}_{\text{receiving vertex}}\cdot\underbrace{(j-1)}_{\text{eligible child roots}}$$

choices. In the child-position construction the receiving vertex is predetermined by the next position, leaving just $j-1$ choices. This explains the product $(n-1)(n-2)\cdots k$. The two constructions use the same elementary operation but organize the choices differently. What must be divided out is also different: the ordering of inserted arcs in Pitman’s proof and the ordering of children in the child-position proof.

### 3. Two roles for probability—and a bridge between functions and trees

In Pitman’s construction, choosing uniformly among admissible arcs makes every history equally probable. Each terminal tree has the same number of histories, so the resulting rooted tree is uniform among the extensions of $F_k$. At a stage with $j$ components, two particular components of sizes $a,b$ merge next with probability

$$\frac{a+b}{n(j-1)}.$$

This is the additive-coalescent merger rule.

Chapuy and Perarnau start with a uniformly random function. Conditional on the exploration skeleton, the probability of exactly one cyclic vertex is

$$\frac1{T_1}\cdot\frac{T_1}{T_2}\cdots\frac{T_{K-1}}{T_K}=\frac1n.$$

The intermediate quantities depend on the skeleton; the final product does not. In Pitman’s proof, the history count is independent of the terminal extension. In Chapuy–Perarnau, the conditional probability is independent of the exploration skeleton. In both, a quantity that appears to depend on a complicated structure turns out to be constant.

There is a more direct bridge from Joyal to Chapuy–Perarnau. In Joyal’s bijection, the cyclic set $M$ becomes the vertex set of the path from $a$ to $b$. Consequently,

$$\lvert M\rvert=d_T(a,b)+1.$$

In particular, $\lvert M\rvert=1$ if and only if $a=b$. For every tree there are $n$ coincident ordered pairs among the $n^2$ ordered pairs of distinguished vertices. Hence Joyal’s bijection gives

$$\Pr\{\lvert M\rvert=1\}=\frac{n\lvert \mathcal T_n\rvert}{n^2\lvert \mathcal T_n\rvert}=\frac1n.$$

The restriction of Joyal’s bijection to these coincident endpoints is exactly the rooted-tree correspondence used in the fifth perspective: remove the unique loop and forget the remaining directions. Chapuy and Perarnau obtain the same probability without invoking Joyal, by revealing a function progressively. Their proofs are distinct, but the event whose probability telescopes has a particularly simple interpretation in Joyal’s representation.

### 4. Beyond counting: Cayley’s polynomial identity

Three perspectives yield the same stronger identity:

$$\boxed{\sum_{T\in\mathcal T_n}\prod_{i=1}^n x_i^{\deg_T(i)-1}=(x_1+\cdots+x_n)^{n-2}.}$$

Setting all variables equal to $1$ gives the original formula. In **Prüfer**, the exponent $\deg_T(i)-1$ equals the number of occurrences of $i$ in the word, so summing weights of words gives the power on the right. In **Rényi’s symmetry proof**, setting one variable equal to zero retains just the trees in which the corresponding vertex is a leaf. Leaf deletion yields an induction; symmetry and low degree determine the polynomial. In **child positions**, the rooted-tree polynomial is first obtained by counting ordered children and forgetting their order. Summing over possible roots then supplies the factor $x_1+\cdots+x_n$, which cancels.

All three routes yield, for $d_i\ge1$ and $\sum_i d_i=2n-2$,

$$\boxed{\#\{T\in\mathcal T_n:\deg_T(i)=d_i\ \forall i\}=\frac{(n-2)!}{\prod_i(d_i-1)!}.}$$

The factorials have two combinatorial interpretations: repeated labels in Prüfer words and ordered children in rooted forests (followed by forgetting the root). Rényi determines the same coefficients without explicitly counting either kind of ordering. A numerical identity becomes more illuminating when recognized as a specialization of a polynomial identity.

### 5. From polynomials to determinants

Assign weight $x_ix_j$ to an edge $\{i,j\}$. For any spanning tree $T$,

$$\prod_{\{i,j\}\in E(T)}x_ix_j=\Bigl(\prod_i x_i\Bigr)\prod_i x_i^{\deg_T(i)-1}.$$

The weighted Matrix–Tree Theorem follows from the same Cauchy–Binet argument as in Perspective III: with $B_r$ the reduced incidence matrix and $W$ diagonal with the edge weights, expand $\det(B_r W B_r^{\mathsf T})$. Each selected edge set contributes its weight product times the square of its reduced incidence determinant, which is $1$ for a spanning tree and $0$ otherwise.

For the complete graph, therefore, Cayley’s polynomial identity gives

$$\boxed{\det L_w^{(r)}=\Bigl(\prod_i x_i\Bigr)(x_1+\cdots+x_n)^{n-2},}$$

where $L_w^{(r)}=B_r W B_r^{\mathsf T}$. Setting all variables equal to $1$ recovers the determinant evaluation in Perspective III. The same combinatorial information is encoded in a polynomial and in a graph matrix.



### 6. A forest identity hidden in the tree polynomial

Introduce an additional vertex $0$ and consider trees on $\{0,1,\ldots,n\}$. Set $x_0=t$ and all other variables equal to $1$ in Cayley’s polynomial identity:

$$\sum_{T\in\mathcal T(\{0,1,\ldots,n\})}t^{\deg_T(0)-1}=(t+n)^{n-1}.$$

The coefficient of $t^{k-1}$ counts trees in which vertex $0$ has degree $k$. It is $\binom{n-1}{k-1}n^{n-k}$. Deleting vertex $0$ produces a forest of $k$ trees rooted at its former neighbors. Conversely, adjoining vertex $0$ and connecting it to every root recovers the tree. By relabeling, each of the $\binom nk$ possible root sets occurs equally often. The number with a prescribed root set of size $k$ is therefore

$$T_{n,k}=\frac{\binom{n-1}{k-1}n^{n-k}}{\binom nk}=\boxed{k\,n^{n-k-1}}.$$

This is the Riordan–Rényi forest formula, recovered from the polynomial identity. It is not another recurrence: it is a direct bridge between Perspectives VI and VII.

There is a second bridge, this time from Perspective VIII to Perspective VI. Sum the child-position formula over all vectors with $\sum_i a_i=n-k$. The multinomial theorem gives the number of rooted forests with an arbitrary set of $k$ roots:

$$\begin{aligned}
\sum_{\sum_i a_i=n-k}F_{n,k}(a_1,\ldots,a_n)
&=\binom{n-1}{k-1}n^{n-k}.
\end{aligned}$$

Dividing by $\binom nk$ again gives the prescribed-root formula. Thus the same forest enumeration arises from three different routes: deletion and recursion, adjoining a vertex and extracting a coefficient, and summing prescribed child counts.

### 7. What changes when we change our perspective?

The eight proofs have revealed techniques that extend far beyond the enumeration of trees: encoding by words, counting histories rather than objects, algebraic indicators, reversible transformations, conditioning and telescoping, enlarging a family before recursing, determination by symmetry and degree, and introducing order before accounting for its multiplicity.

We began with the question:

*Why $n^{n-2}$?*

We end with a broader question:

*When we know one proof of a theorem, what mathematics might we discover by seeking another?*
