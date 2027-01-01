# Graph Report - AnderCMD  (2027-01-01)

## Corpus Check
- 3 files · ~809 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 2)

## Summary
- 57 nodes · 54 edges · 8 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `e8748226`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- on
- README.md
- steps
- generate
- graphify.yml
- steps
- env
- graph

## God Nodes (most connected - your core abstractions)
1. `steps` - 6 edges
2. `env` - 5 edges
3. `generate` - 5 edges
4. `steps` - 5 edges
5. `with` - 5 edges
6. `graph` - 4 edges
7. `on` - 4 edges
8. `on` - 3 edges
9. `concurrency` - 3 edges
10. `with` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (8 total, 0 thin omitted)

### Community 0 - "on"
Cohesion: 0.33
Nodes (6): on, push, schedule, workflow_dispatch, branches, cron

### Community 1 - "README.md"
Cohesion: 0.33
Nodes (5): 👨‍💻 About Me, 🐍 Contribution Snake, 🗺️ Learning Journey, 💖 Support Me, 🛠️ Tech Stack

### Community 2 - "steps"
Cohesion: 0.20
Nodes (10): GITHUB_TOKEN, steps, env, name, uses, with, build_dir, github_user_name (+2 more)

### Community 3 - "generate"
Cohesion: 0.25
Nodes (7): permissions, runs-on, timeout-minutes, jobs, generate, name, contents

### Community 4 - "graphify.yml"
Cohesion: 0.18
Nodes (10): concurrency, cancel-in-progress, group, name, on, push, workflow_dispatch, permissions (+2 more)

### Community 5 - "steps"
Cohesion: 0.29
Nodes (7): steps, name, run, uses, with, persist-credentials, python-version

### Community 6 - "env"
Cohesion: 0.40
Nodes (5): GRAPHIFY_NO_BACKUP, GRAPHIFY_QUERY_LOG_DISABLE, REPO, TOKEN, env

### Community 7 - "graph"
Cohesion: 0.50
Nodes (4): runs-on, timeout-minutes, jobs, graph

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `steps` connect `steps` to `env`, `graph`?**
  _High betweenness centrality (0.134) - this node is a cross-community bridge._
- **Why does `graph` connect `graph` to `steps`?**
  _High betweenness centrality (0.125) - this node is a cross-community bridge._
- **Why does `generate` connect `generate` to `steps`?**
  _High betweenness centrality (0.111) - this node is a cross-community bridge._