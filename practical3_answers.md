# Practical 03 — Uninformed Search: Theory Answers

**1. State Space vs. Search Tree**

The "state space" is just the map of every possible situation the agent could
be in — in our grid game that's every `(x, y)` position (and here, since
moves are relative, every `(position, facing)` pair). It only exists once;
it doesn't care how you got there.

The "search tree" is what the algorithm builds *while it's looking for a
path* — every node is one specific route from the start to that state. If
there are two different ways to reach the same cell, the state space still
only has one node for that cell, but the search tree would have two separate
branches for it (one per route). That's exactly why we need the `reached`
set — without it we'd keep re-expanding the same state over and over as if
it were new.

**2. What does the `reached` set actually solve?**

It stops the agent from re-exploring a state it has already visited. In
graph search theory this is called avoiding **repeated states** — the same
`(pos, facing)` combo can be reached by more than one path (e.g. go up-then-
right vs right-then-up lands you on the same cell), and without tracking
what's already been seen, the algorithm treats every rediscovery as brand
new work.

Without a `reached` set, our DFS agent would be in real trouble: DFS already
dives deep before backtracking, so if it walks in a loop (like bouncing
between two open cells next to a wall), it would keep pushing those same
states onto the stack forever and never terminate — it wouldn't even error
out, it would just hang.

**3. Why is BFS optimal here but DFS isn't?**

Every move in our grid costs exactly 1 (one action = one step), and BFS
expands the frontier **level by level** — it finishes checking all states
reachable in 1 action before it even looks at states reachable in 2 actions.
So the very first time BFS reaches the food, it's guaranteed to be by the
shortest possible number of actions. That's why the path looks direct.

DFS has no such discipline — it commits to one branch and rides it as deep
as it can before backing up, regardless of whether that branch is heading
toward the food or away from it. It will eventually find the food (assuming
the grid is finite and reached-tracking is on), but the path it finds is
whatever it happened to stumble down first, which is usually longer and
"windy."

**4. Memory: BFS vs DFS on a 1000×1000 grid**

BFS (and UCS, since all our costs are equal, it behaves the same way) has to
keep the *entire frontier* — every state at the current shallowest depth —
in memory at once. On a huge open grid that frontier grows roughly like the
number of cells at that "radius," so memory usage explodes as `O(b^d)`
(branching factor `b`, depth `d`). On a 1000×1000 grid that can genuinely
blow past available RAM before the food is ever found — this is the classic
BFS/UCS weakness: worst on **space**, not time.

DFS only ever needs to remember the single path it's currently on (plus the
`reached` set for correctness), so its stack depth is `O(d)` — linear in how
deep it's gone, not how wide the frontier is. That's why DFS survives on
huge grids where BFS/UCS would crash: it trades that memory safety for
possibly very long, non-optimal paths.
