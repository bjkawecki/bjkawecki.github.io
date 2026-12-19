---
layout: post
title: "Context as an Organizing Principle of Knowledge"
description: "Knowledge never stands entirely on its own. Context makes documents classifiable and findable, and is the principle by which knowledge should be structured."
date: 2026-12-19
lang: en
locale: en
page_id: kontext-als-ordnungsprinzip-von-wissen
category: Knowledge Culture
---

In my previous posts I used the terms knowledge and documentation quite naturally, without defining them more precisely. For the question of how we can organize knowledge usefully, it is worth distinguishing the two.

Knowledge arises through experience, learning and the processing of information. It can sit in the minds of individuals, live in shared ways of working, or be recorded in documents. Documentation takes selected pieces of knowledge and puts them into a lasting form that others can access. A document is not the knowledge itself, but its representation: it records certain contents, arranges them, and makes them available independently of the person who first acquired them.

Knowledge never stands entirely on its own. It arises and is used in relationships that shape how we understand and place it. Someone who reads the sentence “Approval happens after the review” does not yet know which review is meant, who carries it out, or what the approval applies to. Only the setting turns the sentence into a usable statement. If we want to document and organize knowledge usefully, we therefore also have to take these relationships into account. Context is thus an essential organizing principle for knowledge.

## What must a document do for the reader?

A document has to be usable for the reader as a source of knowledge. Whether that succeeds also depends on how it is presented and placed. Even before we read a document, we expect certain information about its meaning and use: What is it called? Where is it stored? Is it current? What contents can I expect to find in it?

One example is the file README.md in a code repository. Its name already indicates that it contains an introduction or orientation to the repository. Its location makes clear which project it belongs to. Its revision state gives at least a rough sense of how current it is. And if it is longer, an introduction and a table of contents help provide an overview.

This information makes it easier to place the document. Above all, it makes the document itself recognizable: its name, its location and its state. Someone who uses the README as an entry point also wants to know how the repository stands in relation to other parts of the work. That requires information that points beyond the individual document.

What becomes visible in a code repository through a README file applies equally to product documentation, internal wikis, process descriptions or information in ticket systems.

## What are contexts?

The information that helps us place a document before and during reading points to its context. This includes, for example, the product, system, process or team it belongs to. It also includes the relationships to other documents and bodies of knowledge.

When we read a repository README, we may learn that the project is part of a larger system, depends on other repositories, or that further information is documented elsewhere. The contents of the document are thereby placed in a larger setting.

Such relationships are not arbitrary. They already exist through the objects and activities to which the knowledge refers. A document about a product belongs, for example, in the setting of that product. It may at the same time describe a particular process, concern a technical system, or be relevant to a particular team.

A document on the approval of a release can thus belong to the product, describe the release process, concern the deployment system and be relevant to the operations team. A single storage location shows these affiliations only in part. Anyone who wants to understand the document and find it again later needs the relationships in which it stands.

When we speak of contexts below, we mean these concrete relationships. Context as an organizing principle describes a higher-level idea of good knowledge management: knowledge should be structured according to the relationships in which it actually lives.

## Contexts must be scalable

As long as only a few documents and systems stand in relation to one another, their relationships can be described directly with relative ease. A repository can, for example, refer to another in its README. When further repositories are added, the same relationships have to be maintained in several places. With each additional body of knowledge, the effort of keeping references and descriptions consistent grows.

This leads to a basic problem: if relationships are described only inside individual documents or systems, redundant information and isolated bodies of knowledge easily arise. In the first case, the same information is maintained more than once. In the second, users have to establish the relationships between the bodies of knowledge themselves.

Both make it harder to use the knowledge that is already there. More information does not automatically mean more orientation. If the relationships remain unclear, the effort of finding, placing and connecting the needed information increases.

One solution could be a shared document in which the relationships are recorded. It states which products, systems, processes and teams exist and how they are connected. It also records which bodies of knowledge belong to these objects. Individual documents refer to this shared document instead of describing the same relationships themselves.

A repository then states in its README what the repository itself is for, and refers to the place where the overarching relationships are recorded. The contents of the individual documents remain where they are. If a relationship changes, it is updated in one place. Anyone who reads a document can find the way from there to the related bodies of knowledge. In this way contexts remain consistent even as the body of knowledge grows.

## How does a useful knowledge structure arise?

The examples so far show that documents record knowledge. A document can refer to other information and describe where it belongs. The relationships between products, systems, processes and teams, however, go beyond the limits of individual documents. A single document therefore cannot by itself represent the full order in which that knowledge lives.

The order of knowledge arises from the relationships between documents and the objects to which they refer. Anyone who organizes knowledge therefore has to make these relationships visible and understandable. Context is thus a fundamental organizing principle for the documentation of knowledge.

Good knowledge management follows a structure from the start that is oriented to these relationships. What such a structure can look like, and how it can be represented in a knowledge-management system, is the subject of the next post.
