Rethinking Contributions: Backlog Sprints, Stricter Rules and Onboarding
========================================================================

:date: 2026-12-29
:author: Federico Capoano
:tags: open-source, ai, gsoc
:category: news
:lang: en
:image_url: https://openwisp.org/images/blog/rethinking-contributions/cover.webp
:image_width: 1920
:image_height: 1080

.. image:: {static}/images/blog/rethinking-contributions/cover.webp
    :alt: External contributions up 618% since 2022. AI can write code faster than we can review it. We need to rethink how we approach contributions to OpenWISP.

In 2022, before AI coding agents became commonplace, external contributors
opened 231 pull requests (PRs) across OpenWISP. **By December 29, 2026,
they'd opened 1,659 for the year, an increase of 618%.** We can't keep up
with that growth and still give each change the review it deserves.

For this comparison, **external contributors** are authors who aren't
currently members of the OpenWISP GitHub organization. I counted each PR
they opened as one contribution, whether it's still open, merged or closed
without merging.

Every time we stop working on a release or debugging a problem to sort
through another batch of poorly researched pull requests, we lose focus.
The noise also makes it harder to spot the contributions that deserve our
attention.

Our continuous integration (CI) systems get overloaded too. While the test
suites run on patches the authors haven't even tried, other contributors
wait for their builds to start. Generating throwaway code with AI and
running it through CI over and over wastes electricity.

**What worries me most is the pressure to merge changes before we've
tested them thoroughly.** Rushing a review increases the risk of shipping
bugs and security vulnerabilities to everyone who relies on OpenWISP.

We already ask contributors to take responsibility for what they submit
and help review each other's work. I think we need to go a step further
and set aside time each month to clear the backlog, even if that means
temporarily limiting new pull requests.

What changed
------------

**We used to discuss the problem before anybody wrote code.** By the time
a contributor opened a pull request, we'd usually agreed on what needed
fixing. Sometimes the investigation alone revealed that another change had
already solved the problem.

Many of our older issues say very little about the expected behavior.
Increasingly, we see contributors hand one of these issues to an AI coding
agent and submit the result without understanding how the code works or
checking that they can reproduce the problem. The agent can write both the
patch and a test based on the same mistaken assumption.

**The cost of opening a pull request has fallen much faster than the cost
of reviewing it.** When the author can't explain the change, a maintainer
has to reconstruct the original problem, check what has changed since then
and decide whether we still want to solve it that way. Meanwhile, somebody
who did that work before submitting a patch is waiting for a review.

External contributions have increased by 618% since 2022
--------------------------------------------------------

**At this year's average pace, external contributors open as many PRs in
less than eight weeks as they did in all of 2022.**

.. image:: {static}/images/blog/rethinking-contributions/pull-requests.svg
    :alt: Pull requests by year (members, external, total): 2022: 574, 231 (29%), 805; 2023: 291, 169 (37%), 460; 2024: 416, 560 (57%), 976; 2025: 586, 824 (58%), 1,410; through December 29, 2026: 1,466, 1,659 (53%), 3,125.

After a dip in 2023, contributions from outside the organization rose by
231% in 2024, 47% in 2025 and 101% in 2026.

I collected the figures using the GitHub Search API. For all five years, I
grouped PRs by the 18 current members under "Members", including any they
opened before joining.

OpenWISP is not an easy way into GSoC!
--------------------------------------

Some AI models tell prospective `Google Summer of Code
<https://summerofcode.withgoogle.com/>`_ (GSoC) applicants to choose
OpenWISP because there's supposedly little competition and it's easy to
get selected. **That's terrible advice.**

We've had applicants send us one untested, AI-generated PR after another
and insist we review them. **Some have never even used OpenWISP.** They
can't explain how the system works. Every time a maintainer has to do the
investigation and testing the author skipped, there's less time left for
mentoring.

That misses the whole point of GSoC. It's an opportunity to become an
active member of an open source community. If you want to contribute,
install OpenWISP, reproduce a problem a user reported and help them verify
the fix. You've helped both the user and the maintainer.

Organizations around the world use OpenWISP to configure routers, deploy
firmware and control access to their networks. A mistake in a permission
check could let an administrator change the configuration of another
organization's devices. Our `threat model
<https://openwisp.io/docs/dev/security/threat-model.html>`_ explains why
we take that risk seriously.

**If you're new to open source and genuinely interested in network
automation and management, we'd like to hear from you.** If you're only
here because you think it's easy to get into GSoC, please choose another
project.

Read `what we look for in GSoC applicants
<https://openwisp.io/docs/dev/developer/google-summer-of-code.html#traits-we-look-for-in-applicants>`_.

Joining the OpenWISP Organization
---------------------------------

Our `contributor onboarding process
<https://openwisp.io/docs/dev/developer/contributor-onboarding.html>`_
gives contributors a way to earn membership in the OpenWISP GitHub
organization on merit. We look at how well you understand and maintain
your changes and how you help others. Testing someone else's patch and
catching a regression is worth more to us than a dozen PRs you can't
explain.

We look for contributors who genuinely want to help OpenWISP grow. You
show that when you help a newcomer get their first patch ready for review
or improve the documentation after answering the same question twice.

**If you plan to apply for GSoC, we strongly recommend completing
onboarding first.** We receive hundreds of applications and can't review
them all. Onboarding helps us distinguish applicants who are serious about
contributing to OpenWISP from those who just send us low-effort
AI-generated patches. We give priority to applicants who have already done
useful work in the community.

Similar initiatives in other open source projects and their results
-------------------------------------------------------------------

**A sprint can clear a backlog quickly. Keeping it small takes regular
work.** Here's what other projects found:

- Drupal's `2012 documentation cleanup
  <https://www.drupal.org/project/documentation/issues/1421874>`_ drew few
  volunteers. Its `Bug Smash Initiative
  <https://www.previousnext.com.au/blog/bug-smash-taking-community-initiative-from-idea-success>`_
  grew to over 450 members. Across Drupal Core, `open bug reports fell 24%
  <https://classic.drupal.org/community-initiatives/bug-smash-initiative/goals>`_
  between April 2020 and May 2025.
- Drupal's `Views Data Export
  <https://www.computerminds.co.uk/articles/views-data-export-sprint-1-summary>`_
  went from 480 to 189 issues in two weeks, mostly by retiring Drupal 7
  reports. The queue shrank by about 60%. Counting all 291 entries as bug
  fixes would be misleading.
- As part of GitLab's Healthy Backlog Initiative, the `Pipeline Authoring
  team
  <https://gitlab.com/gitlab-org/ci-cd/pipeline-authoring/-/work_items/207>`_
  reviewed about 2,300 issues and closed about 400.
- `Visual Studio Code <https://code.visualstudio.com/updates/v1_28>`_
  ended its cleanup with 1,731 fewer open issues across its repositories.
  The main repository's backlog started growing again as soon as the team
  switched to release preparation.

`Kubernetes teams <https://www.kubernetes.dev/docs/guide/issue-triage/>`_
report that regular triage helps them respond sooner. For OpenWISP, the
question is whether repeating the exercise would save us more review time
than we spend on it.

Some projects have also restricted incoming PRs in response to AI spam.
`Ghostty
<https://github.com/ghostty-org/ghostty/blob/main/CONTRIBUTING.md#first-time-contributors>`_
requires a maintainer to vouch for contributors. The source-available
project `tldraw <https://github.com/tldraw/tldraw/issues/7695>`_ announced
a temporary policy of automatically closing PRs from outside contributors.
Neither source reports how many review hours that saved.

Other GSoC mentoring organizations took different approaches in 2026:

- `preCICE <https://github.com/precice/precice/issues/2457>`_ temporarily
  stopped accepting GSoC-related PRs when its small team couldn't keep up
  with reviews. It asked applicants to focus on their proposals.
- `Joplin
  <https://discourse.joplinapp.org/t/pull-requests-from-new-contributors-are-temporarily-paused/50133>`_
  began closing PRs from new contributors without review in June. In
  December, citing persistent AI spam, its maintainer restricted PRs to
  approved contributors.
- `Oppia
  <https://github.com/oppia/oppia/wiki/Google-Summer-of-Code-2026>`_
  required contributors to complete onboarding before applying for GSoC.
  That meant getting work merged and becoming a collaborator in the
  relevant repository. At OpenWISP, onboarding is optional.
- `Zulip
  <https://blog.zulip.com/2026/12/17/about-gsoc-2027-participation/>`_
  reported that community PRs had more than doubled while maintainers had
  no more time to review them. For GSoC 2027, it plans to invite only
  selected former Zulip GSoC participants to submit proposals.
- `Django
  <https://www.djangoproject.com/weblog/2026/feb/24/google-summer-of-code-2026-with-django/>`_
  asked applicants to discuss proposals on its forum before submitting
  them. It also added a `check for new contributors
  <https://code.djangoproject.com/ticket/37426>`_ who open a second PR
  while a recent one is still pending.
- `Rocket.Chat
  <https://github.com/RocketChat/google-summer-of-code/blob/main/google-summer-of-code-2026.md>`_
  allowed AI for research and translation but required applicants to write
  their own proposals and be ready to defend every line in an interview.

These GSoC organizations are becoming more selective about whose PRs they
review or which proposals they consider. So are we. **We believe closing
the door to outside contributions altogether would hurt both OpenWISP and
open source.** A first-time contributor who fixes a bug today could be
maintaining that module a few years from now.

We want to reduce AI spam by teaching our bots to spot obvious cases and
automatically reject or ignore them. Our selection process also encourages
applicants to do work the community needs, like reproducing bugs and
testing other people's patches.

Fewer open issues and PRs, fewer targets for AI spam
----------------------------------------------------

**At the time of writing, we have approximately 573 open issues and 260
open pull requests.** If we leave an issue open after fixing a bug,
someone may ask an AI agent to fix it again. When an existing PR sits
unnoticed, we risk getting several more for the same issue.

To bring both queues down, we could try a maintenance sprint for one week
each month, picking a few repositories where maintainers have time to
review changes together.

During that week we'd ask external contributors to focus on those
repositories and temporarily restrict their ability to open new PRs
elsewhere. **This is a proposal. Our contribution rules haven't changed.**

During the sprint we'd:

- Review outstanding PRs, merge those that are ready, request specific
  changes or explain why we're closing them.
- Reproduce reported bugs, consolidate duplicates and close obsolete
  issues.
- Clarify the expected behavior on each issue we keep and link any work in
  progress so contributors can avoid duplicating it.
- Hold a live call when it would help us reach a decision and record that
  decision on the issue.

My prediction
-------------

If we cut the number of open issues by 90%, from about 573 to 57, and
clearly define the ones we keep, I expect fewer speculative PRs from
external contributors and less overhead for maintainers.

Next year I'll use the GitHub Search API again to calculate how much
external contributions have changed over four years.

Using AI responsibly
--------------------

We've had moderate success using `openwisp-actions
<https://github.com/openwisp/openwisp-actions>`_ to deal with AI spam. Our
`Anti AI Spam Policy
<https://openwisp.io/docs/dev/general/code-of-conduct.html#anti-ai-spam-policy>`_
allows AI assistance. You must understand, test and be able to explain
every change you submit.

I've had excellent results `using AI to track down intermittent test
failures <{filename}./hunting-flaky-ci-tests-with-ai.rst>`_.

**AI can extend your skills, but it can't do your thinking for you.** You
can be new to open source and still bring valuable skills to OpenWISP.
Depending on the change, you might need to understand networking,
operating systems, web design or user experience.

Would you board a plane with an untrained pilot just because it has an
autopilot? Would you let someone with no medical training operate on your
brain? Would you trust someone who'd never studied structural engineering
to design a skyscraper?

So why do we accept a lower standard for critical software? OpenWISP
controls who can access a network and what firmware runs on its routers.
We need to stop treating access to an AI agent as a substitute for the
skills it takes to change that software safely.

**If you can't judge whether a patch is safe, learn the fundamentals
before you submit it.**
