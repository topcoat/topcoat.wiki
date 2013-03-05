This page describes the engineering practices for TopCoat. This is an evolving document started with a very minimalistic set of practices - we'll add more as the project gets more complex and new needs arise.

# Guiding principles #
* Performance first
* Framework agnostic
* Content Focused
* Customizable
* Toolable

# Design principles
* Content is king. Our UI is not content.
* We want to be good OS Citizens while still retaining our identity. 
* Our UI Framework should accelerate design, not restrict it.
* We should be able to convey human, without literally showing our heart.
* We want to be clean and simple without sacrificing being clear.
* TopCoat’s form not only follows function, it communicates it in an honest way.  
* We love our craft and it should be apparent in the quality of our UI.

# Release philosophy #
Frequent releases are the best way to show steady progress. TopCoat is a release-driven project, not a feature-driven one (meaning we don't stop a release because feature X does not make it; it will most likely make it in the next release).
We plan to have a point release every month. 

# Development #

Feature development is done in feature branches, and merged to the mainline when ready (meaning tested). Merges are done using pull requests. Each change need to be reviewed by at least one other peer. The code review process is done using github's pull request mechanism.

gh-pages follows master (merges will be automatic, no need to commit in gh-pages ever)

We're using [this board on huboard](http://huboard.com/topcoat/topcoat/board) to organize the work. This board loosely adheres to the Kanban principles, meant to limit work in progress and expose visually the current state of the project at a glance.

Here are the ground rules:
* The labels Backlog, Ready, Working and Done denote the status of an issue
* Backlog means it needs to get done at some point
* Ready means the item can be actively worked on. Not blocked, has all questions answered, developer / designer / manager knows what needs to be accomplished to mark it done. This is paired with the question and blocked label.
* Working means that whoever is assigned to the issue is actively working on it. The number of issues in this state should be minimized - ideally work on ONE item at a time.
* Done means ready for review, to check that it satisfies all requirements. This is the state the issue should be in when a pull request is ready to be merged. Solves one of the more annoying practices with pull requests where you want to start a conversation, but don't want someone to merge it to master yet. People tend to put [DO NOT MERGE] etc. This makes it clearer.

We're also using milestones to track releases. Assigning a milestone to an issue means we'd ideally like to get it done by that milestone. If an item doesn't make it into a milestone, we push it for the next one. As explained in the release philosophy, we don't delay releases for certain features to fit in. 

# Making contributions #
Anyone is welcome to contribute, assuming he or she signs the CLA available online at http://topcoat.github.com/topcoat/dev/topcoat-cla.html.

Make sure you read our coding conventions and pull request checklist - once we make them, that is :)

Join the [TopCoat developer group on Google Groups](https://groups.google.com/forum/?fromgroups&hl=en#!forum/topcoat).

# Coding guidelines #
https://github.com/topcoat/topcoat/wiki/Coding-Guidelines

# Pull request checklist #
1. [Code follows coding guidelines](https://github.com/topcoat/topcoat/wiki/Coding-Guidelines)
2. Performance test files have been added _*Add link to how to create a perf test file_
3. TBD...





