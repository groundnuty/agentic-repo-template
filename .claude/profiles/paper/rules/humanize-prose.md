# Humanize prose

Run `/agentic-paper:humanizer` once a draft is content-complete and before `/agentic-paper:proofread` — style polish after the argument has settled, not during. Given a file name, it writes the rewrite straight into that file. For a manuscript, pass it the passage as text, show the user the changes it proposes, and apply only what they approve.

Domain caveat: technical terms are not AI-isms. "Examining" in a methods section, "underscores" in a discussion of variance — leave them. The full pattern list lives in the `agentic-paper:humanizer` skill.
