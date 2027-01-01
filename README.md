# CSD | Bellevue University coursework

This repository contains my Software Development coursework at Bellevue University. It is a learning archive of assignments, exercises, projects, and course materials, rather than a single deployable application.

## Course index

| Course | Area | Location |
| --- | --- | --- |
| CSD-310 | Database development and SQL | [Standalone repository / submodule](https://github.com/adstiles85/CSD-310) |
| CSD-325 | Advanced Python | [Standalone repository / submodule](https://github.com/adstiles85/CSD-325) |
| CSD-340 | Web development | [Course folder](CSD-340/) · [standalone repository](https://github.com/adstiles85/CSD-340) |
| CSD-380 | DevOps | [Course folder](CSD-380/) · [Git exercise](https://github.com/adstiles85/CSD-380-GitExercise) |
| CSD-402 | Java for Programmers | [Course folder](CSD-402/) |
| CSD-420 | Advanced Java | [Course folder](CSD-420/) |
| CSD-430 | Server-side development with Java, JSP, and SQL | [Course folder](CSD-430/) |
| CSD-460 | Software development capstone | [Moffat Bay team project](Moffat-Bay/) |

The course folders retain separate module submissions, which may intentionally contain different versions of the same exercise. The standalone CSD-340 and bioSite repositories are also separate sources of work, not guaranteed duplicates of these folders.

## Working with the repository

Clone with submodules to include the CSD-310 and CSD-325 coursework:

```bash
git clone --recurse-submodules https://github.com/adstiles85/CSD.git
cd CSD
```

For an existing clone whose submodule directories are uninitialized:

```bash
git submodule update --init --recursive
```

Each course has its own requirements. Depending on the module, you may need Python, a Java JDK, MySQL, or a servlet container such as Tomcat. Check the assignment's own instructions before running it.

## Repository hygiene

- Commit source code and relevant assignment deliverables, not generated IDE output, runtime crash logs, or Office lock files.
- Keep real credentials and personal information out of public repositories. Use local configuration and placeholders when sharing examples.
- Do not remove a course submission merely because a similarly named file exists in another module; versions may differ.
- The Moffat Bay capstone was a team effort; its code and assets reflect collaborative work.

For an overview of my background and current learning goals, see [my GitHub profile](https://github.com/adstiles85).
