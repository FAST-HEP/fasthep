# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This project uses
calendar versioning (`YYYY.MM.N`) rather than semantic versioning.

Release sections are assembled from the packages' own changelogs when a release is prepared
(`release-aggregate-changelog` in `fasthep-dev`). Do not edit them by hand, and do not add entries
under `## [Unreleased]`: it stays empty.

## [Unreleased]

## [2026.12.3] - 2026-12-16

### fasthep-toolbench

#### Added

- **tools**: Register and install pixi (2026-12-16)

### fasthep-flow

#### Changed

- **Breaking**: **compiler**: Rename the packed-pixi environment type to packed-env (2026-12-16)

### fasthep-distributed

#### Added

- **dask**: Check for the packed archive before preparing a run (2026-12-16)

#### Changed

- **Breaking**: **dask**: Rename the packed-pixi environment type to packed-env (2026-12-16)

### fasthep-carpenter

Unchanged: stays at 2026.12.2.

### fasthep-curator

Unchanged: stays at 2026.12.2.

### fasthep-render

Unchanged: stays at 2026.12.2.

### fasthep-cli

Unchanged: stays at 2026.12.1.

### fasthep-workshop

#### Fixed

- **deps**: Require the 2026.12.3 packages for the packed-env tutorial (2026-12-16)

## [2026.12.2] - 2026-12-16

### fasthep-toolbench

Unchanged: stays at 2026.12.1.

### fasthep-flow

#### Added

- **Breaking**: **compiler**: Bind hooks under hooks: with validated params and namespaced events (2026-12-14)
- **Breaking**: **compiler**: Run compile hooks as hooks bound under hooks: (2026-12-15)
- **hooks**: Add HookParams as the base of a hook's Params (2026-12-14)
- **hooks**: Add default_node_output for hooks bound to a node (2026-12-15)
- **model**: Add the Hook base class and the on decorator (2026-12-14)
- **model**: A Hook builds its default Params when none are given (2026-12-14)
- **model**: Add the compile.* hook events (2026-12-15)
- **Breaking**: **persistence**: Store hook results with the partition evidence and let observe hooks reuse (2026-12-15)
- **runtime**: Describe a hook from its class, with Params validation (2026-12-14)
- **Breaking**: **runtime**: Run hooks from the plan with modes, ordering and an error policy (2026-12-14)

#### Changed

- **Breaking**: **compiler**: Run compile.node hooks at lowering and drop the hep.hist special cases (2026-12-15)
- **Breaking**: **hooks**: Replace observers and execution modifiers with hooks bound by at (2026-12-15)
- **runtime**: Remove the ProvenanceRecorder serialise and validate forwarders (2026-12-14)

#### Fixed

- **api**: Reject a plan with non-empty execution_hooks, test the message (2026-12-14)
- **hooks**: Resolve hook params to plain data so a plan with them can be written (2026-12-15)

### fasthep-distributed

#### Added

- **persistence**: Keep observe hook results across workers and reused partitions (2026-12-15)

### fasthep-carpenter

#### Added

- **Breaking**: **hist**: Complete hep.hist params in a compile.node hook (2026-12-15)
- **Breaking**: **hooks**: Move the GPU execution modifiers to modify hooks (2026-12-15)

#### Fixed

- **hooks**: Pass tuples to the GPU hook params in the manual tests (2026-12-15)

### fasthep-curator

#### Added

- **Breaking**: **compile**: Bind dataset_metadata.root_tree as a flow Hook (2026-12-15)
- **hooks**: Expose the dataset k-factor in the dataset context (2026-12-11)
- **Breaking**: **hooks**: Move the branches and schema snapshot observers to observe hooks (2026-12-15)
- **hooks**: Record every node in the resource usage hook (2026-12-15)

#### Changed

- **Breaking**: **hooks**: Build the execution hooks on the Flow Hook class (2026-12-14)
- **hooks**: Derive the hook parameters from HookParams (2026-12-14)

### fasthep-render

#### Added

- **Breaking**: **graph**: Bind fasthep.render.graph_d2 as a flow Hook (2026-12-15)
- **Breaking**: **hist**: Infer histogram render axes in a compile.node hook (2026-12-15)

#### Fixed

- **hist**: Always render with the non-interactive Agg backend (2026-12-16)

### fasthep-cli

Unchanged: stays at 2026.12.1.

### fasthep-workshop

#### Added

- **Breaking**: **workflows**: Bind schema snapshots as hooks instead of observers (2026-12-15)

## [2026.12.1] - 2026-12-14

### fasthep-toolbench

#### Added

- **jsonio**: Add strict JSON text and atomic JSON writes (2026-12-09)

### fasthep-flow

#### Added

- **api**: Export PublishConflict so callers can report a binding or plan conflict (2026-11-23)
- **api**: Restore persisted products by their published binding (2026-11-26)
- **compiler**: Add the plan diff report model (2026-11-05)
- **compiler**: Classify plan fields into diff sections (2026-11-05)
- **compiler**: Register plan list identities (2026-11-05)
- **compiler**: Validate plan structure before diffing (2026-11-05)
- **compiler**: Compare plans by registered identity and section (2026-11-05)
- **Breaking**: **compiler**: Return a structured PlanDiffReport from diff_plan_files (2026-11-05)
- **compiler**: Resolve a plan file or build directory to one plan path (2026-11-05)
- **compiler**: Display plan paths relative to each plan's project root (2026-11-05)
- **compiler**: Report a relocated input as a provenance move (2026-11-05)
- **compiler**: Export plan resolution and input errors (2026-11-05)
- **compiler**: Restrict a stage by dataset group with applies_to.dataset_groups (2026-11-16)
- **compiler**: Add opt-in per-dataset mode with --dataset selection (2026-11-18)
- **compiler**: Add dataset manifests and create-if-absent publication (2026-11-18)
- **compiler**: Split a per-dataset compile into shared files and dataset units (2026-11-18)
- **compiler**: Publish the systematics summary of a per-dataset compile once (2026-11-18)
- **compiler**: Fill the event counts of a dataset unit from a compile hook (2026-11-23)
- **Breaking**: **compiler**: Declare the execution scope of a transform in its op spec (2026-11-24)
- **Breaking**: **compiler**: Accept workflows without sources and name the stage that needs a stream (2026-11-24)
- **compiler**: Record which datasets read a source's metadata only (2026-12-02)
- **model**: Add size, checksum, delivery status and root to artifact records (2026-11-25)
- **partitioning**: Resolve dataset chunk-size precedence (2026-11-17)
- **partitioning**: List derived dataset partitions (2026-11-17)
- **persistence**: Report why a partition's reuse was skipped (2026-11-27)
- **persistence**: Save and load plain-data payloads through one call each (2026-12-09)
- **provenance**: Record the Flow version in plan provenance (2026-11-05)
- **Breaking**: **provenance**: Bump the provenance version and record artifact roots (2026-11-25)
- **provenance**: Import persisted evidence idempotently (2026-11-26)
- **registry**: Register persistence capabilities per product kind (2026-11-26)
- **runtime**: Add run roots, bindings and per-partition record paths for the per-dataset mode (2026-11-23)
- **runtime**: Run each partition of a per-dataset plan with its own records (2026-11-23)
- **runtime**: Write partition files under a temporary name and rename them on success (2026-11-23)
- **runtime**: Validate the partitions of a run root before a merge (2026-11-23)
- **runtime**: Record file sizes and fail a node whose reported file is missing (2026-11-25)
- **runtime**: One record per file and a node-tagged manifest for multi-file sinks (2026-11-25)
- **runtime**: Record per-file delivery status (2026-11-25)
- **runtime**: Publish product sets with a commit-marker manifest (2026-11-26)
- **runtime**: Persist boundary products by kind, product or run setting (2026-11-26)
- **Breaking**: **runtime**: Restart from published product sets and bump the bundle versions (2026-11-26)

#### Changed

- **Breaking**: **api**: Remove load_workflow_yaml and the normalize_workflow_file alias (2026-11-27)
- **Breaking**: **backends**: Make the names fasthep-distributed imports public (2026-11-27)
- **Breaking**: **backends**: Read a backend's compile-time contract below the backends layer (2026-12-03)
- **build-layout**: Remove the unused path wrappers (2026-11-27)
- **Breaking**: **compiler**: Resolve registry, execution and hooks from one profile expansion (2026-11-23)
- **Breaking**: **compiler**: Resolve op specs once and fail on an unusable registered spec (2026-11-23)
- **compiler**: Read the normalized workflow through a typed view (2026-11-23)
- **compiler**: Drop the write-only stream entry nodes and the one-use result class (2026-11-27)
- **compiler**: Remove unused inline-variation options and share the stream-edge test (2026-11-27)
- **compiler**: One table-driven registry validator and one builtin_registry() (2026-11-30)
- **compiler**: Share the shape validators and keep normalize.py's helpers private (2026-11-30)
- **compiler**: Make normalize_systematics private (2026-11-30)
- **compiler**: One layered() helper and a table-driven merge for execution layers (2026-11-30)
- **compiler**: Share one stage walk and one rewrite record across the systematics rewrites (2026-11-30)
- **compiler**: One matrix template walk for variations and the expand_mapping_matrix hook (2026-11-30)
- **compiler**: Resolve stream inputs and merge origins once in the data-flow analysis (2026-11-30)
- **compiler**: Split lower_workflow_to_graph and share the node meta and port picking (2026-11-30)
- **compiler**: Write the compile files of both modes through shared writers (2026-11-30)
- **compiler**: Share the Mermaid and Graphviz text of the two graph renderers (2026-12-01)
- **compiler**: Look up the registered spec of sources and observers too (2026-12-02)
- **compiler**: Move systematics and registry normalisation out of normalize.py (2026-12-02)
- **compiler**: Move the node factories and hist parameter helpers out of lower_graph.py (2026-12-03)
- **compiler**: Look up the spec of a node in the registry layer (2026-12-03)
- **Breaking**: **compiler**: Move the data dependency rules out of data_flow.py (2026-12-04)
- **compiler**: Give each requires.symbols rule kind its own handler (2026-12-04)
- **Breaking**: **compiler**: Rename data_flow.py to stream_flow.py (2026-12-04)
- **compiler**: Move the branch alias and leaf-source routing out of stream_flow.py (2026-12-04)
- **Breaking**: **model**: Replace artifact format with a typed storage binding (2026-11-26)
- **model**: Remove the unused report models (2026-11-27)
- **model**: Keep only the defaults that are read (2026-11-27)
- **model**: One ExecutionNode.sink_when for the three sink timing copies (2026-12-01)
- **model**: Define is_uri in model.io, which uses it (2026-12-03)
- **Breaking**: **model**: Write and read the persistence records with msgspec (2026-12-09)
- **Breaking**: **model**: Bump the product manifest schema_version to 2 (2026-12-09)
- **partitioning**: Delegate listing assembly to compiler (2026-11-18)
- **persistence**: Split the reuse preconditions out of _reuse (2026-11-27)
- **registry**: Use is_object_ref at the hook loader sites too (2026-11-30)
- **Breaking**: **registry**: Drop the payload_roles, fidelity and bindings fields of a persistence capability (2026-12-09)
- **runtime**: Bind materialized products with a typed ProductBinding (2026-11-24)
- **Breaking**: **runtime**: Allocate one artifact root per sink output (2026-11-25)
- **runtime**: Run every node of the engine through one helper (2026-12-01)
- **runtime**: Remove modules and aliases nothing imports (2026-12-01)
- **runtime**: Drop the provenance resource API nothing calls (2026-12-01)
- **runtime**: Drop test-only boundary helpers and accumulator state (2026-12-01)
- **Breaking**: **runtime**: Drop skip_roles and registry_cfg, merge through ProductAccumulator (2026-12-01)
- **runtime**: Type the hook manager's bindings and share its error wrapping (2026-12-01)
- **runtime**: Keep one copy of drop_none, writer_record_id and execution_id (2026-12-01)
- **runtime**: Write files atomically through one helper (2026-12-01)
- **runtime**: Use one adler32, one JSON-object reader, drop test-only delivery_counts (2026-12-01)
- **runtime**: Probe a callee's keywords in one place (2026-12-01)
- **runtime**: One run_sink, and run_sink_impl for a sink already loaded (2026-12-01)
- **runtime**: Walk artifact references once and read the writer manifest once (2026-12-01)
- **runtime**: Inline resolve_report_source (2026-12-01)
- **Breaking**: **runtime**: Read the compiled list of metadata-only datasets (2026-12-02)
- **runtime**: Move the artifact provenance writer out of store.py (2026-12-02)
- **runtime**: Read the dataset and partition of a context in one place (2026-12-03)
- **runtime**: Move the recording of node outputs out of engine.py (2026-12-03)
- **runtime**: Move the running of one node out of engine.py (2026-12-03)
- **Breaking**: **runtime**: Log a failed node through logging instead of printing it (2026-12-03)
- **Breaking**: **runtime**: Move the expression evaluator out of runtime.engine (2026-12-04)
- **Breaking**: **runtime**: Remove runtime/records.py, the record-field helpers move to carpenter (2026-12-04)
- **runtime**: Read and hash each reused payload once, drop dead persistence names (2026-12-09)
- **runtime**: Add materialize_product, the one recipe for family products (2026-12-10)
- **runtime**: Run per-partition persistence through one PartitionPersistence (2026-12-10)
- **utils**: Write files atomically through fasthep_toolbench (2026-12-09)

#### Fixed

- **compiler**: A plan with duplicate list identities equals itself (2026-11-05)
- **compiler**: Resolve plans from a relative compile directory and map unreadable files to invalid_plan (2026-11-05)
- **compiler**: Reject a bad dataset selection before writing compile output (2026-11-18)
- **compiler**: Publish shared files with umask mode and load only the requested unit (2026-11-19)
- **compiler**: Keep the compile location out of the shared per-dataset plan (2026-11-19)
- **compiler**: Publish dataset units atomically and read the bundle id from the unit (2026-11-20)
- **compiler**: Say which Flow versions conflict when a shared plan is already published (2026-11-20)
- **compiler**: Claim a dataset unit with mkdir so EOS cannot replace a published one (2026-11-23)
- **compiler**: Wait for a concurrent compile of the same dataset instead of failing (2026-11-23)
- **compiler**: Number the partitions of a dataset across its sources (2026-11-23)
- **compiler**: Handle partial hook counts and return the partitions a job loads (2026-11-23)
- **compiler**: Clearer errors for unusable inputs, and never open a FIFO (2026-11-23)
- **compiler**: A profile's execution backend, strategy, staging and profiles are no longer reset by later layers (2026-11-30)
- **compiler**: Claim the path a writer with {node_id} actually writes (2026-12-01)
- **partitioning**: Apply dataset chunk size to plans (2026-11-17)
- **runtime**: Record artifact paths relative to the outdir so a relative --outdir no longer breaks provenance (2026-11-06)
- **runtime**: A partition_end sink no longer keeps its input stream until the merge (2026-11-09)
- **runtime**: Accept a sink that wrote no file and root render sinks at their output folder (2026-11-25)
- **runtime**: Keep a writer file's size, checksum and delivery status when partitions merge (2026-11-25)
- **runtime**: Make persistence reuse and publication safe (2026-11-26)
- **runtime**: Hash what decides a product and do not persist global side products (2026-11-26)
- **runtime**: Take the persistence plan hash before any partition runs (2026-11-27)
- **runtime**: Fail a run whose operations changed the plan (2026-11-27)
- **runtime**: Report a failing global side-product node to the error hooks (2026-12-01)
- **runtime**: Let the materialize_product writer return anything (2026-12-10)
- **runtime**: Tag a dataset's product with its name when it ran one partition (2026-12-10)

### fasthep-distributed

#### Added

- **dask**: Persist boundary products on workers and reuse published sets (2026-11-26)
- **dask**: Report why a partition's reuse was skipped (2026-11-27)
- **Breaking**: **delivery**: Record delivered files by their destination URI and report per-file status (2026-11-25)
- **htcondor**: Carry the dataset units of a per-dataset plan in the compile bundle (2026-11-23)

#### Changed

- **backends**: Import BackendSpec from hepflow.model.backend (2026-12-03)
- **dask**: Import the public names flow now provides (2026-11-27)
- **dask**: Merge partition results with Flow's ProductAccumulator (2026-12-01)
- **persistence**: Persist and reuse partitions through flow's PartitionPersistence (2026-12-10)
- **worker-env**: Hash files with fasthep-toolbench's file_sha256 (2026-12-10)

#### Fixed

- **backend**: Register product bindings through the Flow products module (2026-11-25)
- **dask**: Validate persistence earlier and report reuse failures (2026-11-26)
- **dask**: Stamp products with the plan hash the client computed (2026-11-27)
- **probe**: Resolve the probe execution with resolve_workflow_config (2026-11-23)

### fasthep-carpenter

#### Added

- **products**: Save and load histograms as data-only JSON (2026-11-26)
- **products**: Register histogram and cutflow persistence capabilities (2026-11-26)
- **sinks**: Root_tree writes ZSTD level 5 by default and accepts lzma (2026-11-18)
- **Breaking**: **specs**: Declare the execution scope of transforms without an event stream (2026-11-24)

#### Changed

- **Breaking**: **imports**: Follow flow's moves of the dependency rules and the expression evaluator (2026-12-04)
- **Breaking**: **operations**: Return a plain event stream from di_object_mass and match_l1t_jets (2026-11-05)
- **Breaking**: **persistence**: Store histograms and cutflows through flow's payload helper (2026-12-09)
- **products**: Materialize histograms and cutflows through the flow recipe (2026-12-10)
- **Breaking**: **profiles**: Drop payload_roles and fidelity from the persistence capabilities (2026-12-09)
- **records**: Take branch_to_segments and get_field_by_branch from flow (2026-12-04)
- **Breaking**: **sinks**: Stop setting the artifact format on results (2026-11-26)
- **Breaking**: **weights**: Return a plain event stream from lookup_csv and pdf_envelope (2026-11-05)

#### Removed

- **Breaking**: **operations**: Drop the unused legacy param from five operation specs (2026-11-05)
- **Breaking**: **runtime**: Remove the legacy data envelope helpers (2026-11-05)

#### Fixed

- **cutflow**: Keep merged datasets when a cutflow without a dataset key follows (2026-12-10)
- **hist**: Leave the plan's axis params unchanged (2026-11-27)
- **products**: Keep histogram labels and refuse what JSON would change (2026-11-26)
- **recoil**: Use the MET itself as the recoil without visible objects (2026-11-11)
- **Breaking**: **sinks**: Leave the location, size and checksum of a written ROOT file to Flow (2026-11-25)

### fasthep-curator

#### Added

- **observers**: Declare that the schema snapshot does not read events (2026-12-02)
- **products**: Register schema snapshot and comparison persistence capabilities (2026-11-26)
- **Breaking**: **specs**: Declare the execution scope of transforms without an event stream (2026-11-24)

#### Changed

- **Breaking**: **observers**: Stop setting the artifact format on results (2026-11-26)
- **Breaking**: **persistence**: Store schema products through flow's payload helper (2026-12-09)
- **products**: Materialize schema products through the flow recipe (2026-12-10)
- **Breaking**: **profiles**: Drop payload_roles and fidelity from the persistence capabilities (2026-12-09)
- **Breaking**: **schema-snapshot**: Drop the data-envelope unwrap, the envelope block and inspected_python_type (2026-11-05)

#### Fixed

- **products**: Refuse what JSON would change in a schema product (2026-11-26)
- **tests**: Import context_symbols_from_plan from hepflow.compiler.stream_flow (2026-12-04)

### fasthep-render

#### Changed

- **Breaking**: **reports**: Stop setting the artifact format on results (2026-11-26)

#### Fixed

- **reports**: Report the files written as absolute paths (2026-11-25)
- **sinks**: Report one result per file a heatmap writes and none for a skipped render (2026-11-25)

### fasthep-cli

#### Added

- **Breaking**: **diff**: Choose sections and exit policy for fasthep diff (2026-11-05)
- **diff**: Print every difference grouped by section (2026-11-05)
- **diff**: Emit a versioned JSON envelope and typed errors (2026-11-05)
- **run**: List derived dataset partitions (2026-11-17)
- **run**: Select a dataset with --dataset in per-dataset mode (2026-11-18)
- **run**: Report a binding or plan conflict as an error and name the run roots of a per-dataset run (2026-11-23)

#### Changed

- **logo**: Let each command decide whether the logo is printed (2026-11-05)

#### Fixed

- **diff**: Report unreadable plans as exit 2 and show what a relocation changed (2026-11-05)
- **run**: Report partition listing errors (2026-11-17)
- **testing**: Give the test source spec the kind the spec contract requires (2026-12-03)
- **tools**: Do not print the logo before tools run --json (2026-11-05)

### fasthep-workshop

#### Fixed

- **transforms**: Import eval_expr from hepflow.expr (2026-12-04)

## [2026.11.1] - 2026-11-02

### fasthep-toolbench

#### Added

- A dataset line in a DAS list can end in `# allow-invalid`: `fasthep tools das-discover` then queries that dataset
  and its files with `status=*`, for a dataset that is INVALID in DAS but whose files are still available.

#### Fixed

- `read_dataset_list` (`fasthep tools das-discover`) takes the group only from section headers such as
  `##### QCD_Zjet #####`. Commented-out datasets (`##/Z/.../NANOAODSIM`) and free-text comments no longer become the
  group of the datasets below them.

### fasthep-flow

#### Added

- `execution.file_access` maps dataset file names to the URLs a site reads them from: a list of
  `{match, prefix}` rules, the first matching rule puts its prefix in front of the name (for
  example `/store/` with `root://cms-xrd-global.cern.ch/`). Dataset files keep logical names and
  no redirector; the plan lists the URLs in `context.datasets.<name>.files` and the partitions,
  and the declared names in `logical_files`. The normalized `execution` block now always has
  `file_access` (empty by default).
- Compile hook registry entries accept `enabled: false` to skip the hook. A workflow's `registry:`
  section can switch off a hook that a profile registers (for example the D2 graph render, which
  takes minutes on large graphs) without repeating its `spec` and `impl`.
- Datasets accept `file_nevents`, one event count per file in the order of `files`. Event chunking
  (`chunk_size`) uses each file's own count.

#### Fixed

- Chunking a multi-file dataset no longer applies the dataset-level `nevents` total to every file,
  which planned hundreds of out-of-range chunks per file. Compiling with `chunk_size` now fails
  with a message asking for `file_nevents` when only the total is known.

### fasthep-distributed

#### Added

- `execution.config.batch_name` names the HTCondor workers of a run, so their batch names in
  `condor_q` differ between concurrent runs (`<batch_name>-default-0`, ...). It defaults to the
  basename of the output directory.

### fasthep-carpenter

#### Added

- The `root_tree` writer accepts `shared_counters: true` (TTree only). The jagged branches
  `<collection>_<attribute>` with the same lengths then share one counter `n<collection>`, as the
  legacy skims do, instead of every branch getting its own `n<branch>`.

### fasthep-curator

Unchanged: stays at 2026.10.1.

### fasthep-render

#### Added

- The `fasthep.render.graph_d2` compile hook skips graphs larger than `max_d2_bytes` (hook parameter,
  default 50 kB; typical graphs are below 10 kB) with a warning that names the command to render them (`fasthep render graph
  <build dir>`); rendering a large graph took minutes of every compile. `render_compile_graph` renders
  the graph of a compile output directory regardless of size.

### fasthep-cli

#### Added

- `fasthep render graph <build dir>` renders `graph/graph.d2` of a compile output directory to
  `graph/graph.svg`. The compile step skips this for large graphs (fasthep-render), and its warning
  names this command.

### fasthep-workshop

#### Changed

- `examples/CMS/Zmumu` selects its hook profiles explicitly (`registry`, each package's `registry`, and
  curator's `default_context` and `runtime_diagnostics`) instead of the `hep_debug` profile.
- FAST-HEP dependencies are pinned to the 2026.11.1 release set: exactly (`==`) in `pixi.toml`, the released
  environment, and as floors (`>=`) in `pyproject.toml`, so an editable development checkout keeps resolving
  after a dependency's next commit. `fasthep-curator` stays at 2026.10.1 (no changes since).
- The pixi environments cap Python below 3.15: `xrootd` has no wheel for it and failed to build from source.

#### Fixed

- `examples/LZ/mssi` no longer lists `SS_skim_U238-late_AnodeGridWires.root`, which is not in its download
  manifest (`remote_data.json`).

## [2026.08.2] - 2026-08-25

### Changed

- Updated the pinned `fasthep-flow`, `fasthep-cli`, `fasthep-carpenter`, and `fasthep-workshop`
  versions to their latest releases.
