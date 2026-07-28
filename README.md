# Introduction to Linux

A 16-chapter, hands-on Linux course that goes from setting up an environment to writing
production-grade bash scripts — with an unusually deep treatment of the permission system.

> **Note:** the chapter content is written in Spanish.

## What it covers

Most introductory Linux material stops at `chmod 755`. Roughly a third of this course is spent on the
permission and privilege model — octal notation, the sticky bit, SUID/SGID, file attributes and
capabilities — because that is where the security-relevant mistakes actually happen.

## Contents

**Getting started**
1. Environment setup on ParrotOS
2. Basic Linux commands
3. Flow control — `stderr`/`stdout`, operators and background processes
4. File descriptors

**Permissions and privileges**
5. Reading and interpreting permissions
6. Octal notation
7. Special permissions — the sticky bit
8. File attribute control — `chattr` and `lsattr`
9. Special permissions — SUID and SGID
10. Special privileges — capabilities

**Working in the system**
11. System directory structure
12. Using `.bashrc` and `.zshrc`
13. System-wide searching
14. Writing bash scripts
15. SSH connections
16. Bash scripting — beginner to advanced

## Who it's for

Anyone who can already use a terminal but has never been shown *why* the permission system is shaped
the way it is. Each chapter is self-contained, so it also works as a reference.

## Usage

Chapters are plain Markdown and are meant to be read in order. Clone the repository or read them
directly on GitHub.

---

Written by [Sebastián Allende](https://ssebv.github.io).
