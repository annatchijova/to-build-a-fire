# Red-team review — Duo flow trigger context

**Date:** 2026-10-09  
**Scope:** `.gitlab/duo/flows/attention-review.yml` and the active project flow's reported trigger configuration.  
**Review type:** configuration and documentation review; no Mention-triggered run was executed.

## Finding: Mention payload is not compatible with the IID input mapping

**Severity:** Medium  
**Status:** Unverified execution path; safe follow-up required.

The checked-in flow maps `context:goal` directly to the `merge_request_iid`
argument of both `get_merge_request` and `list_merge_request_diffs`. The project
owner reported that the active flow has Mention, Assign, and Assign reviewer
triggers enabled. The exercised sessions were started by reviewer assignment.

GitLab's [custom flow schema documentation](https://docs.gitlab.com/user/duo_agent_platform/flows/custom_flows_schema/)
describes Assign and Assign reviewer goals as the resource IID, but describes
Mention goals as the comment text together with resource context. Therefore the
mapping is supported by observed evidence for assignment events, while the
Mention path may pass a compound comment/context string where the tools expect
an IID. We have not observed that failure in a Mention-triggered run.

### Impact

A Mention event may fail when the deterministic GitLab tools validate the IID,
or may select the wrong target if the tool accepts an unexpected value. Until
tested and fixed, Mention should not be treated as a supported trigger for this
flow. Assignment-triggered behavior remains the demonstrated path.

### Safe follow-up

1. Disable Mention for the active flow while retaining the verified assignment
   triggers.
2. Implement a deterministic adapter that accepts the documented Mention
   event shape, extracts the resource IID from structured context, validates
   project identity and IID, and rejects ambiguous or malformed input.
3. Exercise a Mention event against a disposable MR and verify both fetch tools
   receive the exact intended IID before enabling the trigger again.

Do not ask an LLM to parse arbitrary comment text into trusted routing input.
The model can inspect the comment as untrusted evidence after the MR identity is
resolved deterministically.
