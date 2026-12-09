# Git Practice
Thanks for sharing!

## The article

[Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html) by Martin Fowler (revised January 2024).

## Why I find it interesting

Fowler's main idea is simple. Everyone on the team merges their work into the main branch at least once a day, and an automated build with tests checks every merge. Small merges are easy to debug. Big merges that wait for weeks are where the pain is.

The part I like most is the rule to fix a broken build immediately. I learned why on a team project this semester. Our lint check ran on the wrong Python version, so it failed on every pull request, even when the code was fine. After a few days nobody looked at the red mark anymore. A check that is always red tells you nothing. The fix was one line, and after it the check was useful again.

The article also changed how I see tests. Two of our tests kept calling routes that had changed, and nobody noticed, because nothing ran them automatically. A test that is not part of the build slowly stops being true. Fowler calls this practice a self-testing build, and now I understand what it is for.

## What I took from it

- Merge small changes often.
- Let a machine check every merge.
- Treat a red build as the first thing to fix.
