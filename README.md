# Presence as proof: pilot scene

A small browser-based 3D scene made for my application to the TRACES project (ref. T522-2026), Urban Interaction Lab, TU Darmstadt.

**Live demo:** https://YOUR-USERNAME.github.io/traces-pilot/ (desktop Chrome, about one minute)

## What happens

A familiar colleague walks up to your desk and asks for the one-time admin code on your screen. You can read it out, refuse, or (in one condition) ask a check question that only the real colleague could answer.

## Conditions (set on the start panel)

- **Who is really there:** real colleague or synthetic double
- **Verification support:** none, a system indicator, or a user-triggered check question
- **Indicator shows:** "identity verified" or "identity not verified" (the indicator can be wrong)

## What is logged

Every event with its time in milliseconds: arrival distance, start and end of each line, choices offered, the choice made and its response time, and whether the final decision was correct. The log can be copied as CSV at the end of a run.

## Notes

- This is a desktop 3D scene in a web browser, not an XR or headset build.
- Dialogue is spoken by the browser's built-in voice unless you attach your own audio files for each line on the start panel.
- The runs in the accompanying video are scripted demonstrations, not participant data.

## Authorship

Scenario, conditions, dialogue and logged measures: Prabhav Singh. The three.js code was written with an AI assistant (Claude) to my specification; I tested it and directed changes. The avatar is built from primitive shapes; no third-party assets.
