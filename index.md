---
layout: post
title: "Nice Site You've Got There"
subtitle: "The future of online services is a protection racket, and the frontier labs are the neighborhood."
date: 2026-11-30
permalink: /
---

*Shame if something happened to it.*

Here is part of the business model of every online service for the rest of the decade:

1. Pay every frontier model to attack your site.
2. Pay every frontier model to fix what they found.
3. Ship the fixes.
4. Go to 1.

You won't get to skip a step, you won't get to skip a model, and you won't ever finish. This is our new Sisyphus, and the boulder bills by the token.

I'm not saying this because I think the labs are villains. I'm saying it because I think the incentives are now arranged so that nobody has to be a villain for it to happen. That's what makes it a racket and not a conspiracy. A conspiracy needs people to agree. A racket just needs an asymmetry and somebody to sell the cure.

## The asymmetry

For about thirty years, the security of the average website rested on an embarrassing fact: nobody was looking. Your bespoke Rails app with the IDOR in the invoice endpoint survived not because it was secure but because finding that bug took a skilled human several hours, and skilled humans had better targets. Obscurity wasn't a security strategy, but it was, empirically, a security *outcome*.

That's over. Finding bugs is now a commodity task you can buy by the million tokens. We've watched the trend line for a couple of years: Google's Big Sleep finding a real exploitable bug in SQLite, autonomous systems at DARPA's AI Cyber Challenge finding and patching vulnerabilities in real open-source code, an AI pentester climbing to the top of HackerOne's leaderboard. Each of those was a headline. Collectively they're a cost curve, and the cost curve only goes one direction.

The thing that changed isn't that models can find bugs. Fuzzers could find bugs. Static analyzers could find bugs. The thing that changed is that models find the bugs that *used to require a person*: the broken authorization check, the business-logic flaw, the "if I replay this webhook with a different tenant ID" bug, the chain of three individually harmless misconfigurations. The bugs that were safe because they were boring and bespoke.

Bespoke was your moat. Bespoke is now a prompt.

## Why you have to pay *all* of them

The naive response is: fine, I'll run one model against my code in CI. Done.

It isn't done, because attack and defense aren't symmetric. The attacker needs *one* model to find *one* bug. You need *no* model to find *any* bug. Defense is a union problem; offense is an existence problem.

And frontier models don't have the same blind spots. Anyone who's run the same codebase past two different models knows they come back with overlapping but different lists. Different training data, different reasoning habits, different patience for reading the 4,000-line `utils.py`. If model A misses your SSRF and model B finds it, the fact that you paid for model A is going to be a very small comfort in the incident postmortem.

So the rational defender pays for the union. Every lab. Every frontier tier. Plus whatever open-weights model is currently six months behind the frontier, because that's the one the attacker who doesn't want an API key on file is going to use.

## Black box and white box, forever

You'll need both kinds of testing, and you'll need them continuously.

**White box**: hand the models your source, your infra-as-code, your dependency tree, your OpenAPI spec. Let them read everything, the way an insider would. This is where they find the auth check that's present on `GET` and missing on `PATCH`.

**Black box**: point the models at production with nothing but a URL and a credit card. Let them poke it the way an outsider would. This is where they find the thing your source didn't tell you, like the staging config that leaked into the CDN, the debug header your load balancer adds, or the third-party widget that does something nobody on your team has ever read.

You need white box because attackers will eventually have your source (leaks, decompilation, the open-source library you're 80% made of). You need black box because your source was never the whole truth about what's running.

Now multiply by your deploy frequency. Every merge changes the attack surface. Every `npm update` changes it again without you writing a line. Every new third-party integration, every cloud provider's quietly changed default. An audit is a photograph of a river.

## The half-life of being secure

Here's the part that turns this from "expensive" into "Sisyphean."

Your security posture now has a half-life roughly equal to the frontier labs' release cadence.

Suppose you did everything right. You ran every current model, white box and black box, and fixed everything they found. Congratulations: you are secure against *today's* models. Then a new model ships. It's better at reasoning about multi-step exploits, or it has a longer context window and can finally hold your whole monorepo in its head, or it's just *different*. Every bug it can find that its predecessors couldn't is a bug that was always in your code and has now, effectively, been disclosed to anyone with an API key.

You didn't change anything. The world changed what your code means.

So you rerun the whole battery. Every model, every release. And because the labs are in an arms race with each other, the releases aren't slowing down.

## Then you pay them to fix it

Finding the holes is half the bill. The other half is patching them, and of course you'll use the models for that too, because the volume of findings is beyond what your team can triage by hand. That was the whole point.

But a patch is new code. New code is new attack surface. The model that wrote your fix is not the model that's going to attack it, and even if it were, writing a fix and auditing a fix are different tasks that it does with different reliability. So the fixes go back into the queue to be attacked by every model, white box and black box.

The boulder goes up the hill. The boulder comes down the hill. Every trip up costs tokens, from several vendors, and every trip down is triggered by a vendor's release announcement.

## Why "racket" is the right word

A classic protection racket has three properties:

1. **The threat is real.** Nobody pays for protection from nothing.
2. **The protector is adjacent to the threat.** They know the threat exists because they're in the same business.
3. **Payment is recurring and non-optional.** You don't buy protection once.

Check, check, check.

The threat is real: the capability exists and is diffusing. The labs build the most capable offensive tool ever offered for general sale, and they also sell the only defense that scales against it. They'll put real effort into refusing obviously malicious requests, and I believe that effort is sincere, but "find vulnerabilities in this code" is the same request whether it comes from the owner or the burglar. And open-weights models trail the frontier by months, not years, so the capability leaks out of the gated API on a schedule anyway.

None of this requires anyone at any lab to want it. It's emergent. The labs aren't breaking your windows. They're selling bricks to everyone and also selling the only good windows. The economics do the rest.

And payment is recurring because of the half-life argument above. There is no "done." There is only "current."

## When it becomes mandatory

Right now this is optional. You can choose to be a holdout and trust obscurity for another year. That ends when the people who price risk figure this out.

The sequence writes itself:

- A cyber insurer gets burned by a breach that a frontier model would have caught in an afternoon.
- Underwriting questionnaires grow a new checkbox: *"Is your application continuously tested by AI red-teaming? Which models? How often?"*
- SOC 2 auditors and enterprise procurement teams copy the checkbox, because they copy every checkbox.
- Regulators notice the checkbox exists and cite it as "industry standard practice," which makes *not* doing it negligence.

At that point it's not a security decision anymore. It's a cost of being allowed to exist online and sell to anyone who has a procurement department. A tax, collected privately, by a handful of companies, on every piece of software that faces the internet.

## Who this kills

Big companies will absorb this. It's a line item. They already pay for pentests, bug bounties, and a SIEM nobody reads.

The people it hurts are the long tail. The indie SaaS doing $8k MRR. The open-source maintainer whose library is a transitive dependency of half the internet and whose budget is zero. The local business with a booking app their nephew built. The hobbyist's forum that's been running since 2009.

For them, the rational move is to stop running their own software at all. Move onto a big platform that amortizes the tax across a million tenants. Use the hosted form builder instead of writing a form. Let the platform pay the protection money and pass it along as a few dollars a month.

Which means the predictable result of AI-driven vulnerability discovery is *centralization*. Fewer places to run code, owned by fewer companies, each of which is a much better customer for the frontier labs than you ever were. The open, weird, self-hosted web gets a little smaller every release cycle. Not because anyone banned it, but because it became uninsurable.

## The objections

**"Fuzzing already did this, and we survived."** Fuzzing found memory corruption in parsers. It did not read your authorization middleware and notice that the org-membership check uses the org ID from the request body instead of the session. The new class of findable bugs is the class that most web apps are actually made of.

**"Defenders benefit more than attackers, because defenders can run the tools first."** True in theory, and the best argument against my thesis. But note what it concedes: defenders benefit *if they pay to run the tools first, continuously, against every model.* That's not a rebuttal. That's the racket's sales pitch.

**"Eventually code will be written by models that don't introduce these bugs, and the boulder shrinks."** Maybe. Memory-safe languages, formally verified components, and models writing code with security as a hard constraint could genuinely shrink the attack surface over time. I hope so. But we'll be running the existing world's software for decades, and every line of model-written code still has to be checked by *other* models, because nobody's going to trust a vendor's word that its own output is secure. The verification bill doesn't go away; it just moves.

**"Just write secure code."** Sure. Let me know how that goes.

## Imagine Sisyphus

Camus ended *The Myth of Sisyphus* by insisting that we must imagine Sisyphus happy, that the struggle itself toward the heights is enough to fill a man's heart.

I'd like to update the text for 2026.

Sisyphus pushes the boulder up the hill. At the top, a model from one lab tells him it found a crack. A model from another lab patches the crack. A model from a third lab notices the patch introduced a new crack. The boulder rolls back down. A new frontier model is announced. Sisyphus's insurer emails to ask whether he's tested against it yet.

You're absolutely right.  I should have imagined Sisyphus happy.
