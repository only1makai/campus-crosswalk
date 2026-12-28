# Campus Crosswalk

Campus Crosswalk helps University of California students find people taking the same class at another UC campus.

The same course has a different name and number at every UC. A UCSC student in CSE 101 has no easy way to know that UCLA's CS 32 covers similar ground, or who is taking it. Campus Crosswalk maps courses that match, then shows you students in them.

**It's a prototype that runs on your own computer.** It isn't deployed and has no real users. The students and course matches in it are sample data.

## What it does

- **Two emails, two jobs.** A UC email proves you're a student, once. A separate personal email is what you log in with, so the account still works after you graduate or transfer.
- **Your courses.** Add and remove the classes you're taking.
- **Students at other campuses.** See who is in a matching class, how confident the match is, and how to reach them.
- **Matches that improve with use.** Students confirm or reject a match, which moves its confidence up or down. Matches that are mostly rejected stop showing.
- **Asks first.** Signing up requires consent to share your course list, and deleting your account removes your data.

## What works and what's in progress

| | Status |
|---|---|
| Sign-up, both email checks, courses, student matches, account deletion | Working, covered by tests |
| Course matches | A starter set of 17 pairs across UCSC, UCLA, UCSD and Berkeley |
| Using AI to match new pairs of courses | Designed, not built. An unknown pair is reported as unknown |
| A settings page for hiding yourself and adding contact details | Not built. The matching already leaves out hidden students |
| A board for asking other students for help | Database tables only |
| Public deployment | Not started |

## Decisions that shaped it

**Look up before asking an AI.** Every match is stored, so the same pair of courses never needs to be worked out twice. The AI step was designed as a fallback for pairs nobody has checked yet, and the app works without it.

**Students can overrule a match.** Each confirmation or rejection moves the confidence by a small fixed step, and it never reaches 100%.

**Deleting an account keeps other people's answers.** Your profile, courses and replies are deleted. A question you asked stays without your name, so the answers other students wrote aren't lost with it.

**One file talks to the database.** Pages call `repository.py` or a service, never the database directly. Changing databases later should mean changing one file.

## How it's built

Python, Flask, SQLAlchemy and SQLite, with server-rendered pages. Passwords are hashed and every form is protected against cross-site requests.

| Path | What's there |
|---|---|
| `routes/` | Pages and forms |
| `services/` | Course matching and outgoing email |
| `repository.py` | Every database query |
| `models.py` | The tables |
| `tests/` | Sign-up, matching, student discovery and deletion |
| [`docs/SPEC.md`](docs/SPEC.md) | The original plan, with notes where it changed |

## Run it locally

```bash
git clone https://github.com/only1makai/campus-crosswalk.git
cd campus-crosswalk
pip install -r requirements.txt
cp .env.example .env
python seed.py
python app.py
```

Then open [localhost:5000](http://localhost:5000). `seed.py` prints a sample account to sign in with. No email server is needed: verification links are printed in the terminal.

Run the tests with `pytest`.

---

Built by Makai La Madrid, a Technology & Information Management student at UC Santa Cruz, with AI coding tools.
