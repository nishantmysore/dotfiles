---
name: deepen
description: Rewrite a prompt so it asks for deeper work, not more work. Trigger on "/deepen".
disable-model-invocation: true
---

The task is $ARGUMENTS, or my previous prompt if that is empty.

I want a deeper version of this task, not a bigger one. Before rewriting it:

1. Say what a top professional in this field would do here that I'm not
   asking for.
2. Name the rawest material they would start from instead of what has already
   been digested for me.
3. Name the specific methods and tools they would use.
4. Say what, other than you or me, would show the result is right.

Then rewrite my prompt to ask for exactly that. Stop there; I decide whether
to run it.
