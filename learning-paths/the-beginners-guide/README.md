# The Beginner's Guide to the Challenge Library

**Platform:** [CyLab Security Academy](https://learn.cylabacademy.org/learning-paths)  
**Status:** Completed — **28/28 modules (100%)**  
**Structure:** 24 practical challenges and 4 foundational readings

[← Back to portfolio](../../README.md) · [Browse lab notes](../../labs/README.md)

## Overview

This introductory path brought together CTF problem-solving habits and foundational cybersecurity concepts. Its progression moved from command-line and data-handling basics toward web and binary inspection, scripting, forensics, reverse-engineering concepts, and memory-safety awareness.

The course completion tile confirms the path is complete. It does not mean every technique is a professional qualification or that every challenge has a separate public write-up.

## Curriculum and learning notes

### 1. CTF foundations

The foundational readings introduced flags as a way to verify a challenge result, common CTF categories, and a deliberate approach to investigating a new problem. A useful habit is to start with the prompt and available artifacts, record observations, test a clear hypothesis, and explain what the evidence supports.

### 2. Linux and networking

The command-line work developed familiarity with navigating directories, inspecting files, organizing a workspace, and understanding permissions and basic input/output. Network-related exercises introduced remote access and simple client/server communication in the learning environment.

**Defensive connection:** Treat downloads and unfamiliar files cautiously. Use remote tools only against systems explicitly included in an authorized exercise.

### 3. Data representation and cryptography

The path explored number representations such as binary, decimal, and hexadecimal; text encodings such as Base64; classical substitution; XOR; and cryptographic hashes.

**Key distinction:** Encoding changes representation and is reversible without a secret. Encryption is intended to protect confidentiality using a key. Hashing is a one-way operation and is not a way to recover a password. MD5 is not suitable for password storage; modern applications should use purpose-built password hashing with appropriate salts and cost settings.

### 4. Web and binary inspection

Activities introduced browser developer tools and the visibility of client-side HTML, CSS, and JavaScript, as well as crawler directives, archive inspection, command-line text searching, and printable strings in compiled files.

**Defensive connection:** Assume anything sent to a browser can be inspected. Keep secrets and authorization decisions on the server, and enforce access control regardless of whether a URL is listed or easy to guess.

### 5. Python and security automation

The programming work involved reading Python scripts, understanding command-line inputs, handling files and strings, and reasoning about simple transformations and hash comparisons.

**Defensive connection:** Automation should be understandable and repeatable. Validate inputs, handle errors deliberately, and do not treat a matching hash or a script's output as proof beyond the check it actually performs.

### 6. Forensics, reverse engineering, and memory safety

The later material included structured-file inspection, recursive searches, reading validation logic, and recognizing how unsafe memory operations can affect program behavior.

**Defensive connection:** Prefer safe, length-aware APIs and compiler warnings; use layered protections such as stack protection, address-space layout randomization, and non-executable memory. This portfolio records the concepts and mitigations, not exploit payloads or instructions for attacking real systems.

## A repeatable investigation framework

- **Scope:** Confirm the target belongs to the lab and note any restrictions.
- **Inventory:** Identify the supplied files, interfaces, and relevant inputs.
- **Hypothesis:** Form a specific explanation for what the next observation should show.
- **Test:** Make a bounded change in the lab and record the actual result.
- **Interpret:** Connect the result to the underlying security concept.
- **Communicate:** Summarize the learning and defensive lesson without publishing flags or sensitive details.

## Completion evidence

![CyLab Academy course tile showing this learning path completed at 28 of 28 modules](images/completion.png)

## What this record does and does not claim

This page summarizes the areas covered by the learning path and the concepts represented in my notes. It is not an official course syllabus, a professional certification claim, or a claim that each individual challenge has a public solution. Detailed challenge notes belong in [`labs/`](../../labs/README.md) and should be added only when verified and safe to share.