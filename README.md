# Connected Sets in Temporal Graphs

C++17 implementation for the paper **Connected Sets in Temporal Graphs**.

This repository enumerates temporal connected sets (TCSs) of size `k` in a directed temporal graph. Within each selected set, every vertex must be able to reach every other vertex by a temporal path using only vertices in that set. Timestamps along a temporal path must strictly increase.

The executable `TCS-Enum` runs three methods for every query interval:

| Method / output label | Approach | C++ entry point |
| --- | --- | --- |
| `Enumerate-Com` | Combination enumeration | `TemporalSCCs::enumerateCom` |
| `Enumerate-RG` | Mutual reachability graph, clique enumeration, and temporal verification | `TemporalSCCs::enumerateRG` |
| `Enumerate-Dec` | Decomposition and enumeration | `TemporalSCCs::enumerateDec` |

Each method returns the answer count. The executable reports elapsed time and checks that the three counts agree.

## Requirements

- Linux, or Linux running under Windows Subsystem for Linux (WSL).
- CMake 3.16 or newer.
- A C++17 compiler, such as GCC or Clang.

The build and default example have been verified with GCC 9.4.0 and CMake 3.16.3 under WSL.

## Build

Clone the repository and build from its root directory:

```sh
git clone https://github.com/boxiaobai200411/Connected-Sets-in-Temporal-Graphs.git
cd Connected-Sets-in-Temporal-Graphs
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
```

This produces two executables:

| Executable | Purpose |
| --- | --- |
| `build/TCS-Enum` | Run the three TCS enumeration methods |
| `build/ProcessDataset` | Convert a raw three-column dataset to the required input format |

## Quick start

The prepared CollegeMsg dataset and its query files are included. Run:

```sh
./build/TCS-Enum
```

This uses `CollegeMsg`, `k=4`, and all ten intervals in `dataset/CollegeMsg_query/20.txt`. The equivalent command is:

```sh
./build/TCS-Enum -d CollegeMsg -k 4 -p 20
```

For the first default query, the output has the following form; elapsed times vary by machine:

```text
dataset=CollegeMsg k=4 percent=20 alpha=10
Enumerate-Com: ... ms answers: 897
Enumerate-RG: ... ms answers: 897
Enumerate-Dec: ... ms answers: 897
```

The program then continues through the remaining query intervals. It prints elapsed time in milliseconds and the answer count for each method and interval. Dataset loading and full-graph SCC preprocessing occur before query timing.

`Enumerate-Com` runs first for each interval. Its running time can grow substantially as `k` or the query window increases. The decomposition threshold is fixed at `alpha=10`.

## Query options

```sh
./build/TCS-Enum [-d <dataid>] [-k <k>] [-p <percent>]
```

| Option | Meaning | Default |
| --- | --- | --- |
| `-d` | Dataset ID; names are case-sensitive | `CollegeMsg` |
| `-k` | Number of vertices in each answer set; at least 2 | `4` |
| `-p` | Selects `dataset/<dataid>_query/<percent>.txt` | `20` |

`-p` selects an existing query file. The interval boundaries come from that file. Any nonnegative integer label is accepted when its corresponding file exists.

The executables use the repository's `dataset/` directory recorded by CMake at build time.

## Included dataset

| Dataset ID | Vertices | Temporal events | Query file labels | Intervals per file |
| --- | --- | --- | --- | --- |
| `CollegeMsg` | 1,899 | 59,835 | `10`, `20`, `30`, `40` | 10 |

The default run uses label `20`. See [dataset/README.md](dataset/README.md) for additional dataset notes.

## Dataset format

Place a prepared graph in `dataset/<dataid>.txt`:

```text
vertex_count edge_count time_count
source target timestamp
source target timestamp
...
```

- Vertex IDs are integers in `[0, vertex_count)`.
- Timestamps are integers in `[0, time_count)`.
- Events are sorted by nondecreasing timestamp.
- Repeated events are allowed.
- Equal timestamps cannot be chained into a temporal path.

For queries, create `dataset/<dataid>_query/<percent>.txt`. Each line contains one inclusive interval:

```text
left right
```

Every interval must satisfy `0 <= left <= right < time_count`. The program processes all intervals in the selected file. Query timestamps must use the same normalized time axis as the prepared graph.

## Prepare a new dataset

For a raw file with three integer columns `source target timestamp` and no header, run:

```sh
./build/ProcessDataset -i /path/to/raw.txt -d my-dataset
```

This creates:

```text
dataset/my-dataset.txt
dataset/my-dataset_SCCs.txt
```

Preprocessing maps vertex IDs to consecutive IDs starting at zero, shifts the minimum timestamp to zero while preserving time gaps, sorts events, and removes self-loops. Repeated events are preserved. Blank lines and comments beginning with `#` or `%` are accepted. Existing output files are not overwritten.

Create `dataset/my-dataset_query/20.txt` with valid intervals on the normalized time axis, then run:

```sh
./build/TCS-Enum -d my-dataset -k 4 -p 20
```

Use `-o /path/to/existing-directory` with `ProcessDataset` to choose another output directory. To query those results with `TCS-Enum`, place the prepared graph and SCC files in this repository's `dataset/` directory and provide the corresponding query file.

## SCC preprocessing

The loader reads `dataset/<dataid>_SCCs.txt`. When this file is missing, it computes the static strongly connected components of the full directed graph, ignoring timestamps, and saves the result automatically. Components containing at least two vertices are retained as a preprocessing filter.

The SCC file contains:

```text
component_count
component_size vertex_id vertex_id ...
...
```

Existing SCC files are reused after format validation. If a graph is replaced while keeping the same dataset ID, remove its old SCC file so that it can be regenerated for the new graph.

## Bundled clique enumeration

`Enumerate-RG` uses the serial clique enumeration source in `coreCliqueRemoval-main/`. The required source files are included and built by the root CMake project.

See [coreCliqueRemoval-main/BUNDLED_SOURCE.md](coreCliqueRemoval-main/BUNDLED_SOURCE.md) for details of the included subset. Original documentation and source notices are retained there.
