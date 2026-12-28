PROBLEMATIC:
------------------------------------
WHAT DO WE DO WHEN THE BUG PASS THE TESTS ANYWAY?

- When a bug gets away anyway, we need a ROLLBACK
- ROLLBACK: a fast way to undo a change: the quickest way is to rollback to a version that already worked 

SOLUTION:
- On a merged pull request, Github has a REVERT BUTTON /or git revert <old commit> in the TERMINAL.
- REVERT BUTTON: opens a new pull request that undoes the change 
- after the revert button, the new pull request runs the tests, merges and deploys   
