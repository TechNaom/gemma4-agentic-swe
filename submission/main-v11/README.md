# Main track v11

Exact copy of the public LB 0.22 bundle (bliverrigpdoge, digest a6c6460094d8).

Key finding: every version from v3 to v10 scored 0.12-0.15 because none of them pinned the issue text in the
system prompt. The harness compacts history at about 14k tokens, which drops the task statement. The 0.22+
notebooks end the system prompt with {problem_description} and {hints?}, which ADK fills in per task and never compacts.
