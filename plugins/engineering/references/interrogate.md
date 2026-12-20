# Interrogate a pinned target

Use only authorized, isolated functional checks. Keep the target read-only. Check read, execution
and write scope up front, including copies, caches, evidence and cleanup. Follow
[verification evidence](verification-evidence.md). If isolation or authority is insufficient,
report the gap and stop this method. Only the primary coordinates it, once for the selected risks.

## Launch the adversaries

The primary starts two to four independent verifiers (adversaries), three by default, in parallel
as capacity allows. Follow [independent execution](independent-review.md) for context separation,
launch failures and model provenance. Give each verifier a separate scratch copy or worktree of the
pinned target, including only in-scope local changes and permitted files. Send the scope, purpose,
trusted criteria, permitted effects and this brief without other findings:

> Check functional correctness only. Do not delegate. Back every finding with something you ran
> against the real code, such as a failing test, reproduction script or command output.
> When the target is a design or a plan, build a prototype or probe the current tree. Run everything
> in your own copy, with no commits, pushes, branch changes or external effects. For
> each finding give a title, the exact command, what it printed and what the stated purpose requires
> instead. Report only failures you ran. Style, naming, structure and risks that would need a later
> change to matter are out of scope. Finding nothing is an acceptable result; then list what you
> ran, and if you could not build or run the code, say so.

An adversary with no report by the deadline you set at launch, after one status check, is stopped
and counted as missing, and so is one that could not run the code. If delegation is unavailable
or forbidden, use a separate copy yourself when permitted. Label this pass non-independent and
report missing independent coverage.

## Confirm

Read each finding's command, and any script it runs, before you run it. Rerun it yourself in a
fresh copy of the target that contains only the finding's own test or script, and only when its
effects stay inside that copy and within the task's authority. List any other finding as not rerun,
with the reason, apart from the dropped ones. Keep a finding when the rerun shows the failure and
the failure contradicts the stated purpose; drop the rest and say why. Merge findings that share a
root cause. Keep confirmed findings from every adversary, since each one tends to find different
failures.

## Report

- **Purpose:** your restatement.
- **Findings:** for each confirmed finding, the command, its output, how it contradicts the purpose
  and which adversaries found it. Write "no confirmed findings" only after a completed check.
- **Not rerun:** each finding you did not rerun, with the reason.
- **Dropped:** for each adversary, how many findings were dropped and why.
- **Coverage:** adversaries started, models used and missing adversaries. If nobody returned
  an executable check result, report a failed run instead of a clean result. Partial coverage
  stays incomplete.

Archive cited scripts and outputs in a named, authorized location before cleanup. Remove only
copies you created, even after failure. Leave branches for the user to delete. Disclose any
missing evidence or cleanup failure.
