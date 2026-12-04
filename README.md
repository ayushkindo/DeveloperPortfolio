# DeveloperPortfolio

A first-semester computer science portfolio for [@ayushkindo](https://github.com/ayushkindo). The four labs cover inspecting a Linux workstation, automating a backup, reading API data and documenting a learning path.

| Lab | Contents |
| --- | --- |
| [Linux](Linux/) | System profile, binary arithmetic and command capture |
| [Shell scripts](ShellScripts/) | System report and timestamped folder backup |
| [API](API/) | GitHub profile and public post data, jq queries and a Python summary |
| [Portfolio](Portfolio/) | Semester roadmap and one-page technical résumé |

[Capstone plan and live demonstration checklist](CAPSTONE_PLAN.md) · [LinkedIn](https://www.linkedin.com/in/ayushkindo) · [Portfolio website](https://ayushkindo.github.io/DeveloperPortfolio/)

## Run the labs

Use a Linux terminal from the repository root. Q1 has capture commands in [the system profile](Linux/system_profile.md). For Q2, use the following commands. Set the student name and roll number in your local shell for the report header.

```bash
export STUDENT_NAME="Your display name" STUDENT_ROLL="Your roll number"
./ShellScripts/sysinfo.sh > ShellScripts/sysinfo_output.txt
./ShellScripts/backup.sh "$PWD"
```

For Q3, follow the [API lab](API/api_summary.md). The [portfolio page](index.html) works as a static site.

## Lab evidence

| Evidence | What it shows |
| --- | --- |
| [Compilation workflow](Screenshots/compilation_workflow.png) | Page 1 of the Lab 1 compilation report, showing the path from C source to CPU execution. |
| [Backup demonstration](Screenshots/backup_demo.png) | A fresh run of the repository backup script showing the archive name and size. |
| [API terminal](Screenshots/api_jq.png) | Lab 3 Q3.5, page 2. The same public post appears as raw JSON, formatted JSON and a list of keys. |
| [GitHub profile](Screenshots/github_profile.png) and [LinkedIn profile](Screenshots/linkedin_profile.png) | Historical Lab 4 Q4.1 captures, pages 4 and 3. Refresh these after pinning or listing the capstone. |

The Linux output includes public excerpts from the workspace. Run the commands locally for the full live view.
