# Cognitive-First Engineering

**Designing systems for minds with limits, human and artificial.**

Every thinking system has limits. Systems fail not because of insufficient execution power, but because they exceed what the minds working in them can understand.

Cognitive-First Engineering is a framework for designing software systems, teams, and processes around the limits of **cognitive agents**: people and AI systems.

## The Problem

Modern software engineering is optimized along three primary axes:

- **Hardware** — exponential gains in compute, storage, and bandwidth (Moore’s Law).
- **Tools** — AI, automation, cloud infrastructure, and developer tooling.
- **Organization** — processes, roles, and methodologies for coordinating people.

One axis is often missed.

**Cognition is rarely treated as a limiting resource.**

Execution is getting cheaper. Thinking is not. This holds for the people who build and run systems, and for the AI agents that now work alongside them.

**The gap between what systems produce and what any mind can reliably think through is where burnout, coordination collapse, and cognitive debt emerge.**

## What Is Cognitive-First Engineering?

Cognitive-First Engineering is a set of **principles, models and practices** for building systems under real cognitive limits.

It applies to:
- team and organizational design,
- software architecture,
- development processes,
- human and AI workflows.

The central thought is simple:

> **The primary bottleneck of modern systems is not execution — it is thinking.**

## A Constructed Framework

Cognitive-First Engineering is constructed the way any theory is: it starts from a small set of principles and builds a model from them.

The principles are not discovered laws. They are chosen because research on human and machine cognition keeps converging on them, and because useful consequences follow from them.

The framework holds itself to its own principles. It is a constructed picture of how minds work, not reality itself. And like any model, it can lose fit. When it does, it gets revised.

## The Four Principles

A **cognitive agent** is anything that builds a model of its world and acts on it: a person, a machine.

Every cognitive agent is bound by four principles.

### 1. Focus is finite

A mind attends to only a small part of what is in front of it. People hold about four items in working memory. AI systems work within a fixed context window and lose accuracy as it fills. What falls outside focus is, for that mind, absent.

### 2. Understanding is constructed

No mind sees reality directly. It builds a picture from partial signals and fills the gaps with what it expects. Perception, memory, and communication are all reconstruction. That is why people misremember, AI systems invent facts with confidence, and a message arrives as something the receiver built, not what the sender meant.

### 3. Reasoning is serial

Careful reasoning moves one step at a time, and each step conditions the next. Early steps shape everything after them, so a first impression or an early error carries through to the end. People pay for every switch between tasks. AI systems generate one token after another and rarely go back.

### 4. Models lose fit

Every model is fit to the world at some moment, and the world keeps moving. People forget and hold beliefs that have gone out of date. AI systems know nothing after their training cutoff. Fit decays silently: a stale model feels as certain as a fresh one.

### Why these four

Each principle constrains a different dimension of thinking:

| Principle | Constrains |
|---|---|
| Focus is finite | **how much** a mind can hold |
| Understanding is constructed | **how faithfully** it holds it |
| Reasoning is serial | **in what order** it can process it |
| Models lose fit | **for how long** it stays true |

The goal is to keep them minimal and orthogonal. Anything that follows from ordinary physics, such as thinking costing energy, is left out.

## From Principles to Practice

All other laws, failure modes, and practices in this repository are derived from the four principles. If something cannot be derived from them, either it does not belong here or a principle is missing.

The principles describe a single mind. What happens **between** agents is derived, not assumed. When one agent passes knowledge to another, the receiver takes in only what fits its focus (1) and constructs it anew (2). The two align one exchange at a time, so an early misunderstanding carries forward (3). Left alone, their models drift apart (4). The same holds for a team of people, a person working with an AI, or a system of AI agents.

## What You’ll Find in This Repository

- [Research Registry](research-registry.md) — empirical findings on human cognition behind the principles.
- [Glossary](glossary.md) — terms used across the framework.

## Status

This repository is evolving. Discussion, critique, and contributions are welcome.

## License

All content is licensed under Creative Commons Attribution 4.0 (CC BY 4.0) unless stated otherwise.

You are free to use, adapt, and build upon this work with attribution.
