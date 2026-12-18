# Full Stack Nanodegree VM

Read README.md and vagrant/Vagrantfile before changing the training
environment. The forum and tournament exercises each have their own
Python and SQL files. Keep changes scoped to the requested exercise.

The tournament tests use Python 2 syntax. Use an isolated compatible
course environment for legacy exercises. Keep runtime migration separate
from routine exercise changes.

Inspect SQL for destructive setup statements before applying it to a
disposable course database. From vagrant/tournament/ run
python tournament_test.py with the compatible interpreter and test database.
Report any missing VM or database prerequisites. Keep VM state and
machine-specific configuration out of Git.
