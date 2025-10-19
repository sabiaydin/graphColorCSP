Graph Coloring CSP Solver
A Java program that solves the Graph Coloring Problem using Constraint Satisfaction (CSP) techniques — including AC-3, MRV, and LCV — with optional graph visualization.
1)Features: 
AC-3 (Arc Consistency) for domain pruning
MRV & LCV heuristics for efficient search
Backtracking with undo (trail stack)
Detects invalid graphs (self-loops)
Optional Swing-based visualization
2)Structure:
GraphColorCSP.java   → Main class
CSPInstance.java     → Parses graph & colors
Solver.java          → CSP logic (AC-3, MRV, LCV)
Visualizer.java      → Draws colored graph
Arc.java / Prune.java → Helper data classes
3)How It Works:
AC-3: Removes unsupported color options
MRV: Picks node with fewest valid colors
LCV: Chooses least-restrictive color
Backtracking: Searches valid combinations

example input: colors=3
1,2
2,3
3,1
3,4
run: javac *.java
java GraphColorCSP graph_small.txt
# or with visualization
java GraphColorCSP graph_small.txt --visual
Output: SOLUTION: {1: 1, 2: 2, 3: 3, 4: 1}

