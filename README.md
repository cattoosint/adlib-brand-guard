# Fake Ad Detector

This repository contains the public reference build. The sections below describe the full Fake Ad Detector workflow.

Fake Ad Detector runs open-source intelligence (OSINT) hunts for suspicious paid ads across social media. It searches available public ad listings, preserves the evidence behind each finding, and helps analysts identify campaigns that reuse the same artwork or message across different advertisers.

The tool brings discovery, screening, review, and reporting into one workflow. Analysts can inspect the original creative, see why an ad was flagged, and trace what happened to the finding.

## How a hunt works

1. **Discover ads** through on-demand or scheduled searches of available public listings. Watchlists help analysts focus on advertisers and campaigns they want to follow.
2. **Capture the evidence** by saving available ad copy, artwork, screenshots, advertiser details, visible destinations, and ad references. Video screening can use sampled frames to surface claims shown in the footage.
3. **Screen the copy and creative** using text analysis, optical character recognition (OCR), and visual similarity. OCR makes it possible to review wording embedded in an image even when the caption is generic.
4. **Group related findings** by recurring artwork, wording, or advertiser signals. Repeat sightings are deduplicated, and individual ads remain inspectable within a campaign group.
5. **Track the run** with counts for discovery, capture, screening, and flagging. Incomplete captures and unresolved items stay visible for follow-up.

## Detection signals

| Pattern | Evidence that can prompt review |
| --- | --- |
| Brand impersonation | Branding or support language that appears inconsistent with the advertiser or visible destination |
| Misleading investments | Claims of unusually high returns, stock-tip promotions, or invitations to investment groups |
| Suspicious loan offers | Unusually fast approval claims or requests to contact an unverified lender |
| Disguised gambling promotions | Prize or bonus language paired with gambling cues in the artwork or ad copy |
| Fake support | Ads posing as help desks or directing people to unofficial contact channels |
| Reused creatives | Similar images or wording appearing across multiple advertisers or ad variants |

A flag gives analysts a lead to investigate. The captured evidence and the reason for the flag help them decide what action to take.

## Ad Estate and analyst review

Ad Estate is the review workspace. Analysts can filter findings, open the captured creative, inspect related ads, and see the status of each item. They can correct a category, dismiss a false positive, or allowlist a legitimate advertiser. Reviewed examples can also serve as references in later hunts.

When a finding is escalated, the reporting workflow checks that the target matches the captured ad. The review record keeps the analyst’s decision, reporting status, and any confirmation received with the supporting evidence.

## Example investigation

Several advertisers run an ad with a short caption and a similar market briefing graphic. OCR surfaces the investment pitch in the artwork, and visual matching links the variants. An analyst can open the group, inspect each ad’s own capture and destination, and decide which ads warrant escalation.
