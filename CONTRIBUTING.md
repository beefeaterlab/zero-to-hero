# Contributing to Zero to Hero

Thank you for helping! This course is free, and it gets better every time a learner, mentor or working admin shares what they know. You don't need to be an expert: some of the most useful fixes come from people who just got stuck on a step.

## Ways to help

| You are… | You can… |
|---|---|
| **A learner** | Report a step that didn't work, a confusing explanation, a broken link or a typo. Tell us where you got stuck: that's exactly what the Troubleshooting sections are for |
| **A working admin or engineer** | Check lessons against real-world practice, suggest better commands, add troubleshooting cases and interview questions you've actually been asked |
| **A mentor or team lead** | Use the course with your juniors and tell us what was missing, add Q&A, practice tasks and extra tasks |
| **Bilingual** | Translate a lesson (open an issue first, so two people don't translate the same one) |

## How to contribute

### Small fixes (typos, broken links, a wrong command)

Open a pull request directly. On GitHub, open the file, click the ✏️ pencil icon, make the change and choose **Propose changes**. GitHub creates the fork and the pull request for you.

### Bigger changes (new sections, new labs, a new lesson, restructuring)

1. **Open an issue first** and describe the idea. This saves you from writing something that doesn't fit the plan in [Curriculum.md](Curriculum.md).
2. Once agreed, fork the repository, create a branch, make the change and open a pull request that links to the issue.
3. Expect review comments: they're about keeping lessons consistent, not about you.

### Not sure?

Just open an issue and ask. Questions are contributions too: if you had it, others will.

## Style rules

These keep the course consistent, so learners can trust every lesson the same way.

**Content**

- **Links go to official vendor documentation only** (Microsoft Learn, Ubuntu, VirtualBox, Proxmox…), never to blogs, forums or videos that can disappear or change.
- **Every lesson is self-contained.** It follows the structure described in the [README](README.md#every-lesson-has-the-same-structure): objective, theory, step-by-step guide, practice with a **Done when** checklist, Q&A, extra tasks, Tips and Tricks (ending with *Say it in an interview*), troubleshooting and an answer key.
- **Test what you write.** Every command and every step should be run in a lab before it's submitted. Say in the pull request which OS and versions you tested on.
- **Use the lab plan.** Network `.1` host, `.10–.19` Linux (`lab-ubu-01` .10, `lab-ubd-01` .11), `.20–.29` Windows (`lab-win-01` .20), DHCP from `.101`. Snapshots are named `<lesson ID>-done`, for example `0L1-done`.
- **Lesson IDs** are level + track letter + number, for example `1W2`. Don't renumber existing lessons: other lessons link to them.

**Writing**

- Plain, simple English. Short sentences. Explain every term the first time it appears.
- Write to the learner as "you".
- Code, commands, file names and paths go in `code` formatting; full commands go in fenced code blocks with a language (` ```bash `, ` ```powershell `).
- Use standard Markdown links, not Obsidian `[[wikilinks]]`, so links work on GitHub.

**Never include**

- Real company names, internal configurations, screenshots or data from your employer or clients.
- Passwords, keys, real public IP addresses or personal data, even fake-looking ones from a real system.
- Text copied from other courses, books or websites. Write it in your own words and link to the official docs.

## Licensing of your contribution

The course content is licensed under **CC BY-SA 4.0** and the code under **MIT** (see [LICENSE.md](LICENSE.md)). By contributing, you confirm that you wrote your contribution (or have the right to submit it) and agree that it is published under the same licenses. You keep the copyright to your work, and the repository history credits you.

## Be kind

This is a place for people at every level, including complete beginners. Be patient and respectful, assume good intent, and critique the text, not the person. Harassment, insults and discrimination aren't tolerated: such comments are removed, and repeat offenders are blocked.

## Contact

Questions about contributing: open an issue, or email **beefeaterlab@gmail.com** for anything private.
