# Application Spec

Updated 2017-05-05.

## Goals

The initial goal is a web application that allows people to report and view escalator and elevator outages at Link stations.

Looking for collaborators: Statistics people to help organize the data model and result screens. Javascript people to help front-end spiffiness, converting forms to AJAX, visualizing data with charts and icons. Python people for programming fun.

## Behavior

### Reporting

The user chooses a station and fills in the status of the entrance/exit paths they know.

* UW station paths:
    - Enter North Escalators
    - Enter South Escalators
    - Exit North Escalators
    - Exit South Escalators
    - Elevators
* Capitol Hill station paths:
    - Enter Northeast Escalators (John Street)
    - Enter Southwest Escalators (Denny Way)
    - Exit Northeast Escalators (John Street)
    - Exit Southwest Escalators (Denny Way)
    - North Elevators (John Street)
    - Southeast Elevators (Nagle Place)
    - Southewest Elevators (Denny Way)

How can we make this simple? I think people's first concern is entering or exiting, and second which sides are open. Put escalators first to avoid overuse of elevators.

Escalator choices: Open, Stopped, Closed, Unknown.

Elevator choices: Open, Closed, Unknown.

_Open_ means all the escalators in that path are running, or at least one elevator in that path is running. _Stopped_ means at least one escalator in that path is stopped but open. _Closed_ means at least one escalator in that path is closed, or all elevators in that path are closed. _Unknown_ means the user can't see whether that path is open or closed.

Have a comment field for any additional remarks.

The initial state is "All Unknown". Have convenience buttons to set "All Unknown" and "All Open" as a starting point.

Reporting is anonymous. The quality of the data depends on the totality of submissions. Reject submissions with "All Unknown".

### Secondary enhancements

Keep a user session for two hours (a transfer period). If they submit the same station again, assume it's a correction. If they submit another station, assume it's a new report. (Requires a session cookie or similar, to avoid login accounts.)

Ask for conformation on reports saying "All Open" when all entrances aren't visible from one viewpoint.

## Results

What information should we show and how should it be organized on the screen?

A summary chart of all stations' health today.

A chart of one station's stats or all stations' stats. For today, past 7 days, past 30 days, or all time.

### Secondary enhancements

Download stats for analysis.

## Technical

A Python 3 web application, Pyramid framework, Redis and/or SQLite database, and probably Bootstrap CSS for responsiveness (large/small screens, accessibility).

Start with what input questions to ask and what output results to display. This will indicate whether Redis or SQLite is a better fit. Redis is more flexible for design changes, so maybe use it for active data, and use SQLite as a longer-term backup log of all reports in case we want to do unforeseen queries.

A report record contains a timestamp, the submitter's answers, and the submitters's optional comment. It may optionally contain an autoincrement ID, a random UUID, and a session ID (or some other mechanism to allow the submitter to correct the record within a short time).

Status values are: 0/U=Unknown, 1/R=Running, 2/S=Stopped, 3/C=Closed. Is a numeric scale useful for calculations? Or are one-letter values or full words better?

Redis key families: ":record:" contain the most recent records. ":result:" contain the calculated results. ":archive:" contain summary counts of old records, ":schema:" contain schema-related things (station IDs, station names, choices, etc). "last:record" etc contains the human-readable timestamp of the last submission, results calculation, archiving, and backup. "last:record:i" etc contain the last integer timestamp of same.

All Redis keys should have type suffixes: "" string, ":i" integer, ":h" hash, ":pf" HyperLogLog, ":l" list, ":s" set, ":z" sorted set.

Periodic background jobs: calculate results, purge expired sessions, summarize old records to archive, make backup.

Utility scripts: Initialize empty Redis dataset. Recreate Redis dataset from SQLite records log. Check integrity of Redis dataset.