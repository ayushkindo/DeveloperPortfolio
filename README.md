# DeveloperPortfolio

A first-semester computer science portfolio for [@ayushkindo](https://github.com/ayushkindo). The four labs cover inspecting a Linux workstation, automating a backup, reading API data and documenting a learning path.

| Lab | Contents |
| --- | --- |
| [Linux](Linux/) | System profile, binary arithmetic and command capture |
| [Shell scripts](ShellScripts/) | System report and timestamped folder backup |
| [API](API/) | GitHub profile and public post data, jq queries and a Python summary |
| [Portfolio](Portfolio/) | Semester roadmap and résumé preparation |

## Run the labs

Use a Linux terminal from the repository root. Q1 has capture commands in [the system profile](Linux/system_profile.md). For Q2, use the following commands. Set the student name and roll number in your local shell for the report header.

```bash
export STUDENT_NAME="Your display name" STUDENT_ROLL="Your roll number"
./ShellScripts/sysinfo.sh > ShellScripts/sysinfo_output.txt
./ShellScripts/backup.sh "$PWD"
```

For Q3, follow the [API lab](API/api_summary.md). The [portfolio page](index.html) works as a static site.

## Evidence to add

Place your own captures in [Screenshots](Screenshots/) and link each image here after adding it. Expected filenames are `backup_demo.png`, `github_profile.png` and `linkedin_profile.png`. Check that terminal output and screenshots are suitable for a public repository. Complete the education and contact fields in the [one-page résumé](Portfolio/resume.pdf), review the [proposed learning roadmap](Portfolio/learning_roadmap.md), and add your confirmed university, batch and profile links to the site before submitting.
