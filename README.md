# hatchery

Hatchery is where ideas hatch into working software.

It is a personal software factory: an automated, agent-driven loop that turns
a rough idea into a finished product. Drop in an idea, and the factory takes it
from there.

## How it works

```
  idea ──▶ Shaper ──▶ Builder ──▶ Tester ──▶ Shipper ──▶ product
                         ▲           │
                         └── fixes ──┘
```

1. **Trigger**: a new idea lands in the queue, and the loop starts on its own.
2. **Shaper agent**: turns the idea into a brief and a plan: the problem,
   scope, features, tech stack, and what "done" looks like.
3. **Builder agent**: creates the project from a template and builds it piece
   by piece against the plan.
4. **Tester agent**: runs the tests, reviews the code and checks the real app.
   Anything that fails goes back to the Builder, and the loop repeats until
   the work passes.
5. **Shipper agent**: deploys the finished project and hands it over with its
   own repo, ready to use or share.
