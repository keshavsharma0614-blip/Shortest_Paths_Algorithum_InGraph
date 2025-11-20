📘 Shortest Path Finder using Dijkstra’s Algorithm (Python)

This project implements Dijkstra’s Algorithm to compute the shortest distances and paths between nodes in a weighted graph.
The program supports:

Showing shortest path from a starting node to all nodes

Showing shortest path from a starting node to a target node only

Detailed step-by-step path reconstruction

Clean and readable output displaying distances and paths

This project is perfect for anyone learning graphs, greedy algorithms, dictionaries, and path reconstruction in Python.

🚀 Features
✔ Fully Functional Dijkstra’s Algorithm

Computes shortest distance from a start node to all reachable nodes.

✔ Path Tracking

Reconstructs the exact path taken from the start to each node.

✔ Target Mode

Optionally compute and print ONLY the path to a specific target.

✔ Custom Graph Support

The algorithm accepts any graph represented as an adjacency list.

🧠 Code Overview

Below is the complete, final implementation used in the project:

my_graph = {
    'A': [('B', 5), ('C', 3), ('E', 11)],
    'B': [('A', 5), ('C', 1), ('F', 2)],
    'C': [('A', 3), ('B', 1), ('D', 1), ('E', 5)],
    'D': [('C',1 ), ('E', 9), ('F', 3)],
    'E': [('A', 11), ('C', 5), ('D', 9)],
    'F': [('B', 2), ('D', 3)]
}

def shortest_path(graph, start, target = ''):
    unvisited = list(graph)
    distances = {node: 0 if node == start else float('inf') for node in graph}
    paths = {node: [] for node in graph}
    paths[start].append(start)
    
    while unvisited:
        current = min(unvisited, key=distances.get)
        for node, distance in graph[current]:
            if distance + distances[current] < distances[node]:
                distances[node] = distance + distances[current]
                if paths[node] and paths[node][-1] == node:
                    paths[node] = paths[current][:]
                else:
                    paths[node].extend(paths[current])
                paths[node].append(node)
        unvisited.remove(current)
    
    targets_to_print = [target] if target else graph
    for node in targets_to_print:
        if node == start:
            continue
        print(f'\n{start}-{node} distance: {distances[node]}\nPath: {" -> ".join(paths[node])}')
    
    return distances, paths
    
shortest_path(my_graph, 'A','F')

📌 How It Works
1️⃣ Distances Initialization

Start node → distance 0

All other nodes → infinite distance

distances = {node: 0 if node == start else float('inf') for node in graph}

2️⃣ Path Tracking

Every node keeps a list that stores the path taken to reach it.

3️⃣ Greedy Selection

The algorithm repeatedly selects the unvisited node with the smallest known distance.

4️⃣ Relaxation Step

Whenever a shorter path is found:

if distance + distances[current] < distances[node]:


→ Update distance
→ Update path

5️⃣ Target Mode

If a target is provided, only that node is printed.

🖥️ Example Output

Running:

shortest_path(my_graph, 'A', 'F')


Produces something like:

A-F distance: 6
Path: A -> C -> B -> F

📈 Time & Space Complexity
Aspect	Complexity
Time Complexity	O(V²) — due to minimum search in unvisited list
Space Complexity	O(V) for distances + O(V) for paths
📂 Project Structure
📦 shortest-path-dijkstra
 ┣ 📄 dijkstra.py
 ┗ 📄 README.md

🔮 Future Enhancements

Replace list-based unvisited search with a priority queue (min-heap)

Add support for negative weights (Bellman-Ford)

Add visualization using network graphs

Convert to class-based design

Build a GUI version

🤝 Contributing

Contributions, suggestions, and pull requests are always welcome!

🛡 License

This project is open source and freely available for learning and modification.
