# CyLab Security Academy — CTF Learning Portfolio

A documented record of my progress through **The Beginner's Guide to the Challenge Library**, an introductory cybersecurity learning path from [CyLab Security Academy](https://learn.cylabacademy.org/learning-paths).

**Author:** Aryan Raj Singh  
**Program:** The Beginner's Guide to the Challenge Library  
**Platform:** [CyLab Security Academy](https://learn.cylabacademy.org/)  
**Status:** Completed — **28 of 28 modules** (24 practical challenges and 4 foundational readings)  
**Completed:** December 2026

> This is a learning portfolio, not a record of professional security work. All exercises described here were completed in the platform's intended educational environment. Challenge flags and other answer tokens are intentionally omitted or redacted.

## About this portfolio

This repository organizes the concepts and skills I practiced across the challenge path. It focuses on what I learned, how I approached unfamiliar problems, and the security lessons behind them—not on publishing challenge answers or reusable exploit instructions.

## Curriculum overview

| Area | Topics explored | Tools and concepts |
|---|---|---|
| CTF foundations | Challenge categories, verification, and structured problem-solving | Hypothesis-driven analysis; tracing program behavior from security-sensitive checks back to inputs |
| Linux and networking | Shell navigation, files, permissions, remote access, and basic network services | Linux command line, SSH, and network fundamentals in authorized labs |
| Data representation and cryptography | Number bases, text encodings, classical ciphers, XOR, and hash functions | CyberChef, binary/decimal/hexadecimal, Base64, ROT-style substitution, Python hashing libraries |
| Web and binary inspection | Client-side source, crawler directives, archives, and compiled-file inspection | Browser developer tools, `strings`, `grep`, and web security fundamentals |
| Python and security automation | Reading unfamiliar scripts, data transformation, and validating candidate inputs | Python 3, file handling, string/byte conversions, and hash comparison concepts |
| Forensics, reverse engineering, and memory safety | Structured-file inspection, recursive search, validation logic, and memory-corruption risks | SVG/XML, Python and Java source review, C fundamentals, compiler and operating-system protections |

## Learning notes

### A careful problem-solving workflow

1. Read the challenge objective and identify the provided assets and boundaries.
2. Work only with the files, services, and targets supplied for the authorized exercise.
3. Form a small hypothesis, test it in the lab, and keep notes on observations rather than copying answer tokens.
4. Explain the underlying concept in plain language and identify the corresponding defensive lesson.
5. Redact flags, credentials, personal data, and platform-specific secrets before publishing notes.

### Systems, data, and cryptography

- Practiced navigating Linux environments, inspecting files—including hidden files—and understanding file permissions and process input/output.
- Compared encodings and representations such as binary, hexadecimal, and Base64 with encryption: an encoding changes representation, while encryption depends on a key.
- Examined simple substitution and XOR transformations as educational examples, and distinguished reversible transformations from cryptographic hashing.
- Learned that MD5 is unsuitable for password storage. Production systems should use a password-hashing scheme designed for that purpose, configured with a unique salt and appropriate work factor.

### Web and artifact analysis

- Reviewed how HTML, CSS, and JavaScript delivered to a browser are visible to users; secrets and access-control decisions belong on trusted server-side systems.
- Considered how public metadata and crawler instructions can reveal paths, and why obscuring a URL is not an access-control mechanism.
- Used text and file-inspection concepts to reason about archives, structured SVG/XML content, and compiled artifacts within lab-provided material.

### Programming and memory safety

- Practiced reading Python and Java logic to understand input handling, transformations, and validation behavior.
- Studied how unsafe memory operations in C can corrupt program state and why that class of bug is serious. This portfolio intentionally does not include exploit payloads, target endpoints, or step-by-step exploitation instructions.
- Connected those risks to defensive measures: bounds-aware input handling, safe library APIs, compiler protections such as stack canaries, and operating-system mitigations such as address-space layout randomization and non-executable memory.

## Ethical scope and disclosure

All practical work represented here belongs to the CyLab Security Academy learning path and its designated lab environment. I do not claim authorization to test unrelated systems, and this repository is not an invitation to do so. Do not use these learning notes to access, disrupt, or test systems without explicit permission. Challenge flags, credentials, and other answer tokens are not published; any accidental secret should be removed and reported through the appropriate platform process.

## Next steps

- Continue into more specialized challenge-library tracks and document new topics as they are completed.
- Add concise, redacted lab notes that explain the objective, the reasoning process, the key learning, and a defensive takeaway.
- Build small defensive projects—such as input-validation examples, secure configuration checklists, or detection notes—to complement CTF exercises.
- Keep this portfolio current and distinguish clearly between completed work, work in progress, and planned learning.

## References

- [CyLab Security Academy — Learning Paths](https://learn.cylabacademy.org/learning-paths)
- [CyLab Security Academy — Challenge Library](https://learn.cylabacademy.org/library)
- [Carnegie Mellon University](https://www.cmu.edu/)
- [CyLab Security and Privacy Institute](https://www.cylab.cmu.edu/)
- [Information Networking Institute](https://www.ini.cmu.edu/)
- [CyberChef](https://gchq.github.io/CyberChef/)

---

*These notes summarize my own learning and are not official course material or an endorsement by CyLab Security Academy, Carnegie Mellon University, or their affiliates.*