<!-- file-is-title -->

Here's some ramblings over a possible workflow with GitHub's Security
Advisory system.

Put simply, it's painful; just less painful then trying to track
e-mail.

## External Un-Triaged reports

Try to keep things in the Triage queue for as long as possible.  Even
if it looks valid, hold off until there's a test case reproducing it.

If you're interested in a report:

- drop a note into the comments expressing your interest

  _followed shortly by_

- edit the report

  + add `[REPORTED YOURNAME]` to the subject

    There's no label system to track who is doing what; ulgh.

    We need to know if the report is external or internal; and this is
    all we have.

  + prepend the section `## Please Note` containing text like:

    ```
    Libreswan uses this to track reports but not publish them.
    ```

    _Does anyone know if the reporter can see this edit?_

  + append the section `## Reported By` with who wants the credit and date

    This make it easy to find who gets the credit; and who's on first.

  + consider removing much of the A.I. slop; and identifying stuff.

- create the private branch

  + initially work in the private repo's `main`

    Try to create a test case; followed by a fix.

    While the reporter can see these changes, the don't seem to be
    able to see branches?!?! ulgh!

- consider forcing the severity level

  this is not an official list, just a suggestion

  + `critical` single packet NPE et.al. AUTH bypass?
  + `high` multiple packets pre-auth NPE
  + `medium` post auth NPE ...

  again, this is to get around GitHub not having labels

Once it's reproduced we can decide to accept it, and assign a CVE.

### What about duplicates?

Policy is to share credit up until the report enters the embargoed
state - about a week before release?

I guess this means:

- close the duplicate and append the reporter to `## Reported By`

- add them as a Collaborator

  Which means that reporters are aware of each other - is that a good
  thing or a dangerous thing.

  Perhaps we should ask.

## Internal Reports

Here's one of the places that GitHub sux.  We can't create internal
un-Triaged reports.  Hence include `[INTERNAL]` in the subject line.

## E-mail Reports

See above.

But this time add `[REPORTED]` to the subject line.

## Accepting reports

- edit the report adding the CVE number to the subject

- add FOR-N.N.N to indicate the target release

  Once merged it gets changed to IN-N.N.N.

- create branches containing the real fix:

  The names reflect the branchpoint

  + `git checkout -b CVE-YYYY-NNNN-hint-main main`
  + `git checkout -b CVE-YYYY-NNNN-hint-v5.4.2 v5.4.2`

  They both should contain:

  + other stuff like impairs
  + test case; i.e., before the fix
  + CVE fix; needs to be cherry-pickable
  + CHANGES
