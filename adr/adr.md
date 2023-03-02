# ADR

## Summary

_An architecture decision record (ADR) is a document that captures an important architectural decision made along with its context and consequences. The goal of this document is to provide a fast overview of ADRs, how to create them, and where to look for more information._

## Detailed Overview

## How to start using ADRs with tools

You can start using ADRs with tools any way you want.

For example:

* If you like using Google Drive and online editing, then you can create a Google Doc, or Google Sheet.

* If you like use source code version control, such as git, then you can create a file for each ADR.

* If you like using project planning tools, such as Atlassian Jira, then you can use the tool's planning tracker.

* If you like using wikis, such as MediaWiki, then you can create an ADR wiki.

## How to start using ADRs with git

If you like using git version control, then here is how we like to start using ADRs with git for a typical software project with source code.

Create a directory for ADR files:

```sh
mkdir adr
```

For each ADR, create a text file, such as `database.txt`:

```sh
vi database.txt
```

Write anything you want in the ADR. See the templates in this repository for ideas.

Commit the ADR to your git repo.

## ADR file name conventions

If you choose to create your ADRs using typical text files, then you may want to come up with your own ADR file name convention.

We prefer to use a file name convention that has a specific format.

Examples:

* choose-database.md

* format-timestamps.md

* manage-passwords.md

* handle-exceptions.md

Our file name convention:

* The name has a present tense imperative verb phrase. This helps readability and matches our commit message format.

* The name uses lowercase and dashes (same as this repo). This is a balance of readability and system usability.

* The extension is markdown. This can be useful for easy formatting.

## Suggestions for writing good ADRs

Characteristics of a good ADR:

* Rational: Explain the reasons for doing the particular AD. This can include the context (see below), pros and cons of various potential choices, feature comparions, cost/benefit discussions, and more.

* Specific: Each ADR should be about one AD, not multiple ADs.

* Timestamps: Identify when each item in the ADR is written. This is especially important for aspects that may change over time, such as costs, schedules, scaling, and the like.

* Immutable: Don't alter existing information in an ADR. Instead, amend the ADR by adding new information, or supersede the ADR by creating a new ADR.

Characteristics of a good "Context" section in an ADR:

* Explain your organization's situation and business priorities.

* Include rationale and considerations based on social and skills makeups of your teams.

* Include pros and cons that are relevant, and describe them in terms that align with your needs and goals.

Characteristics of good "Consequences" section in an ADR:

* Explain what follows from making the decision. This can include the effects, outcomes, outputs, follow ups, and more.

* Include information about any subsequent ADRs. It's relatively common for one ADR to trigger the need for more ADRs, such as when one ADR makes a big overarching choice, which in turn creates needs for more smaller decisions.

* Include any after-action review processes. It's typical for teams to review each ADR one month later, to compare the ADR information with what's happened in actual practice, in order to learn and grow.

A new ADR may take the place of a previous ADR:

* When an AD is made that replaces or invalidates a previous ADR, then a new ADR should be created

## Example

| Sample ADRs | Description |
 --- | ---
| [Simple ADR](0001-using-dotnet-adr-to-record-adr-records-for-this-solution.md.md) | An example of a simple ADR |
| [Base template](base_template.md) | Simple adr file template |
