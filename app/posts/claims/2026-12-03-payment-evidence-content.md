---
title: Helping organisations to understand our payment evidence requirements 
description: Updating our payment evidence screen with evidence-based support content
author:
  name: Martine Gallie (Content designer)
  url: 'mailto:hi.martine.gallie@nhsbsa.nhs.uk'
date: 2026-12-04
modified: 2026-12-04
tags:
- private-beta
- claims-v27
aside:
  title:  Claims prototypes
  content: |
    [View claims v27 prototype](https://adult-social-care-7fe9bafd955a.herokuapp.com/claims/v27/) 
    Password: bsaasc123
---

Contents
--- [Why we did this work](#why-we-did-this-work)
--- [What our ideas were](#what-our-ideas-were)
--- [How we tested our ideas](#how-we-tested-our-ideas)


## Why we did this work

We were already aware through anecdotal reports from the processing team that service users struggled to understand our evidence requirements. To prioritise the issue, we added an item to the roadmap to explore how the service can make evidence requirements clearer.

One difficulty was that, while we knew that users struggled to provide the correct evidence with claims, we lacked a detailed understanding of the specific difficulties leading to claims being rejected and sent back as needs action.

To gain a more detailed picture, our user researcher carried out an analysis in Excel of a large sample of rejection and needs action notes from a 3-month period between May and July 2026. 

This analysis confirmed that the most common reason for sending claims back was errors in evidence, specifically payment evidence. Working with our operational colleagues to further analyse the needs action reasons, we were able to distill the most common errors leading to needs action claims to 4 bullet points:
- no payment date​
- payment date mismatches between evidence documents​
- payment date mismatch between evidence and claim details​
- financial transaction between organisation and training provider not clearly shown​
</ul>

## What our ideas were 

Armed with this evidence, we made the decision to review our on-service guidance content to understand how well it was supporting submitters with our payment evidence requirements. 

This review identified that our guidance pages needed to provide more detail about our payment evidence requirements in order to support submitters and help them get their claims approved.

However, data also showed us that very few users actually engage with our guidance pages (around 4% in total). So we looked for other opportunities to support and inform users about our payment evidence requirements. 

One obvious opportunity was the 'Add evidence of payment' screen. At the time it looked like this:
<div style="display: flex; flex-wrap: wrap; gap: 1rem;">
  <div style="flex: 1; max-width: 48%;">
    <figure>
      <img src="old-payment-evidence-screen.png" alt="A screenshot of the old version of the screen where organisations add payment evidence" style="width: 100%; height: auto;">
      <figcaption>Old version of the payment evidence screen.</figcaption>
    </figure>
  </div>
</div>

While the content on the page tells submitters how many files they can upload and in what format, it does not spell out what our payment evidence requirements actually are. There was an obvious opportunity here to offer submitters more detailed information. 

Working with the full UCD team, we created content to address the 4 main issues the notes analysis had identified with submitted payment evidence. We added 3 specific examples of how submitters can evidence the payment transaction between themselves and training providers. 

We also added contact details to the screen so that submitters can get in touch with our contact centre to iron out issues ahead of submitting their evidence. 

This is what the screen now looks like:
<div style="display: flex; flex-wrap: wrap; gap: 1rem;">
  <div style="flex: 1; max-width: 48%;">
    <figure>
      <img src="new-payment-evidence-page.png" alt="A screenshot of the new screen where organisations add payment evidence" style="width: 100%; height: auto;">
      <figcaption>Updated payment evidence screen.</figcaption>
    </figure>
  </div>
</div>

We have also updated our guidance pages to include more detail about our payment evidence requirements. Given the low number of submitters who engage with these pages, this work has been put into the tech backlog to be prioritised alongside other work.

## How we tested our ideas

The new content has been handed over for development. We will use the 3 months covered by the original analysis as a benchmark sample of the number of needs action claims and the reasons for them being returned. 

Once the content update goes live, we will then monitor the number of claims being returned for a further 3 months in order to carry out a comparison and measure the impact of the content update.





### 100 claims kick-out screen variations

<div style="display: flex; flex-wrap: wrap; gap: 1rem;">
  <div style="flex: 1; max-width: 48%;">
    <figure>
      <img src="100-claim-single.png" alt="A screenshot of the kick-out screen variation for a single learner 100 claim" style="width: 100%; height: auto;">
      <figcaption>100 claims with a single learner and the completion date are outside of the 3-month period</figcaption>
    </figure>
  </div>
  <div style="flex: 1; max-width: 48%;">
    <figure>
      <img src="100-claim-multi-shared-completion-date.png" alt="A screenshot of the kick-out screen variation for 100 claims with multiple learners with one single course completion dates" style="width: 100%; height: auto;">
      <figcaption>100 claims where there are multiple learners with different completion dates, all of which are outside of the 3-month period</figcaption>
    </figure>
  </div>
</div>
<div style="display: flex; flex-wrap: wrap; gap: 1rem;">
  <div style="flex: 1; max-width: 48%;">
    <figure>
      <img src="100-claim-multi.png" alt="A screenshot of the kick-out screen variation for 100 claims with multiple learners with different course completion dates" style="width: 100%; height: auto;">
      <figcaption>100 claims where all learners share the same completion date that is outside of the 3-month period</figcaption>
    </figure>
  </div>
</div>



