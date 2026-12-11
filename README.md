# CTF & CyLab Security Academy Portfolio

**Aryan Raj Singh** · [CyLab Security Academy](https://learn.cylabacademy.org/) · [Learning Paths](https://learn.cylabacademy.org/learning-paths)

A structured record of my learning through introductory cybersecurity and capture-the-flag (CTF) programs. This portfolio separates completed learning paths from individual lab write-ups, and focuses on skills, reasoning, and defensive lessons rather than publishing challenge answers.

> **Portfolio scope:** The completion screenshots below show path-level progress. They do not prove that every separate challenge or optional lab was completed. These are educational achievements, not professional experience or authorization to test unrelated systems.

## At a glance

| Learning path | Progress | What the evidence confirms |
|---|---:|---|
| [The Beginner's Guide to the Challenge Library](learning-paths/the-beginners-guide/README.md) | **28/28 modules · 100%** | 24 practical challenges and 4 foundational readings |
| [General Skills in the Challenge Library](learning-paths/general-skills/README.md) | **20/20 modules · 100%** | A completed introductory instructional-video path; the screenshot truncates the full title |

### Completion evidence

**The Beginner's Guide to the Challenge Library — 28/28 modules**

![CyLab Academy course tile showing The Beginner's Guide to the Challenge Library completed at 28 of 28 modules](learning-paths/the-beginners-guide/images/completion.png)

**General Skills in the Challenge Library — 20/20 modules**

![CyLab Academy course tile showing the General Skills path completed at 20 of 20 modules](learning-paths/general-skills/images/completion.png)

## What I have been learning

The Beginner's Guide spans several connected areas. The summaries below describe concepts represented in the course material and my notes; they are not claims of professional proficiency.

| Area | Concepts explored | Practical value and defensive connection |
|---|---|---|
| CTF foundations | Challenge categories, flags as completion checks, and a structured approach to unfamiliar problems | Separate observation from assumption; verify results and stay within the exercise's stated scope |
| Linux and networking | Shell navigation, files and permissions, remote access concepts, and basic network communication | Use command-line tools deliberately and treat remote systems as in scope only when explicitly authorized |
| Data representation and cryptography | Binary, decimal and hexadecimal values; Base64; classical substitution; XOR; and hash functions | Distinguish encoding, encryption, and hashing; choose modern, purpose-built cryptography for real systems |
| Web and artifact inspection | Browser-delivered HTML/CSS/JavaScript, crawler directives, archives, and compiled-file inspection | Treat client-side content as public; never rely on hidden URLs or client code to enforce access control |
| Python and security automation | Reading scripts, file handling, string/byte conversions, and comparing hash results | Automate repeatable analysis carefully; understand inputs and limitations before trusting a script |
| Forensics, reverse engineering and memory safety | Structured-file inspection, recursive search, validation logic, and the risks of unsafe memory handling | Inspect artifacts methodically and prefer bounds-aware APIs and layered compiler/OS protections |

## How I approach a challenge

1. **Understand the objective.** Read the challenge description and identify what evidence or behavior the exercise expects.
2. **Confirm scope.** Use only the files, services, and targets provided in the authorized learning environment.
3. **Inspect before acting.** Identify file types, directory contents, input paths, and relevant program behavior.
4. **Form and test a small hypothesis.** Change one assumption at a time and record what the output actually shows.
5. **Explain the result.** Describe the underlying concept and what a defender could do to reduce the risk.
6. **Review before publishing.** Remove challenge flags, credentials, personal information, and sensitive target details; check links and image paths.

## Security lessons I am carrying forward

- **Representation is not protection.** Encoding data as Base64 or hexadecimal does not make it secret. Encryption requires appropriate algorithms and key management.
- **Hashing is not encryption.** A digest is not decrypted back into a password. MD5 is not appropriate for password storage; production systems should use a password-hashing scheme designed for that purpose, with unique salts and suitable cost parameters.
- **Client-side code is inspectable.** Secrets and authorization decisions belong on trusted server-side systems, not in browser-delivered assets.
- **Visibility is not access control.** An unlinked path or crawler exclusion is not a substitute for authentication and authorization checks.
- **Input boundaries matter.** Validate data and use memory-safe patterns; in C, avoid unsafe unbounded input/copy operations and enable defense-in-depth protections.
- **Permission matters.** A learning exercise does not authorize testing any system beyond its defined lab scope.

## Repository guide

```text
.
├── README.md
├── learning-paths/
│   ├── the-beginners-guide/
│   │   ├── README.md
│   │   └── images/completion.png
│   └── general-skills/
│       ├── README.md
│       └── images/completion.png
└── labs/
    └── README.md
```

- [`learning-paths/`](learning-paths/the-beginners-guide/README.md) contains one overview per completed path and its completion evidence.
- [`labs/`](labs/README.md) is reserved for individual challenge notes. Each lab should get a descriptive directory, its own README, and an `images/` folder only when screenshots are useful.

## Next steps

- Add individual lab notes gradually, with the objective, authorized platform, high-level reasoning, result, lesson learned, and defensive relevance.
- Add module-specific detail only when I have verified the topic and can describe it accurately.
- Continue with another learning path and record its status separately as **in progress** until completion evidence is available.
- Review public notes before publishing to make sure they remain accurate, respectful of platform rules, and safe to share.

## References

- [CyLab Security Academy — Learning Paths](https://learn.cylabacademy.org/learning-paths)
- [CyLab Security Academy — Challenge Library](https://learn.cylabacademy.org/library)
- [Carnegie Mellon University](https://www.cmu.edu/)
- [CyLab Security and Privacy Institute](https://www.cylab.cmu.edu/)
- [Information Networking Institute](https://www.ini.cmu.edu/)

---

*This is an independent learning portfolio. It is not official course material and does not imply endorsement by CyLab Security Academy, Carnegie Mellon University, or their affiliates.*