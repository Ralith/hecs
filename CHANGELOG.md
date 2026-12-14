# 0.11.4

### Fixed
- `BuiltEntityClone` component accessors read the wrong components' memory

# 0.11.3

### Added

- `EntityBuilder::into_bundle` and `OwnedBuiltEntity` for constructing owned dynamic bundles
  (thanks @saffage!)
- `From<B: DynamicBundle>` for `EntityBuilder` and `From<B: DynamicBundleClone>` for
  `EntityBuilderClone` (thanks @itsmunzir!)
- `BuiltEntityClone::{has, get, get_mut, component_types}` component accessors

### Fixed

- Silenced `clippy::redundant_field_names` warnings in `#[derive(Query)]` output (thanks
  @qwist1233-cpu!)

# 0.11.2

### Changed

- Further optimized `QueryIter::fold` (thanks @Koranir!)

### Fixed

- A panic in a component's `Drop` implementation could lead to undefined behavior (thanks
  @tooson9010-spec!)
- Undefined behavior in miscellaneous other corner cases (thanks @DRMacIver!)

# 0.11.1

### Added

- `CommandBuffer::queue` to schedule arbitrary operations on a `World` in sequence with other
  commands (thanks @K-Adam!)
- `core::error::Error` implementations for relevant types when the `std` feature is disabled (thanks @djsell!)

### Changed

- Optimized `QueryIter::fold`, dramatically improving performance for many iterator methods (thanks
  @dragostis!)
- MSRV raised to 1.81

### Fixed

- `World::spawn_column_batch_at` could execute an out-of-bounds write when the same entity was
  updated twice
- `ColumnBatchBuilder` leaked components when `build` was not called
- `World::spawn_column_batch` could panic on worlds which had despawned entities
- `BatchedIter` with a 0 batch size would spin forever; it now panics instead

# 0.11.0

### Added

- `examples/cloning` is a new example showing how to clone `World` with some or all components
- Added `ColumnBatchType::add_dynamic()` to allow construction of batches for bulk insertion of
  component data into archetypes. This is useful for inserting data into archetypes where type
  information for each component is only available at runtime - e.g. the cloning World example.

### Changed

- **Breaking**: Query iterators now yield `Q::Item` instead of `(Entity, Q::Item)`. `Entity` now
  implements `Query`, allowing it to be requested explicitly when required.
- **Breaking**: `World::satisfies` now returns `bool` rather than a `Result`.
- **Breaking**: `World::query_one` no longer returns a `Result`. Errors are instead yielded by
  `QueryOne::get`.
- `TypeIdMap` and `TypeInfo` are now public to facilitate easy cloning of `World`
- `ColumnBatchBuilder::writer` now takes `&self` rather than `&mut self`, allowing columns in a
  single batch to be populated concurrently.
- To support the above, `BatchWriter` now implements `Drop`. Existing code may need to introduce
  explicit drops to avoid borrowing `ColumnBatchBuilder` longer than intended.
- Renamed `{View, PreparedView}::get_many_mut` and `World::query_many_mut` to `..._disjoint_mut` 
  for consistency with the stabilized std methods
- Set-up work is now automatically cached for most uses of queries, dramatically improving 
  the performance of small queries in worlds with many archetypes.

# 0.10.5

### Added
- `World::query_many_mut` to conveniently query a few entities concurrently
- `bundle_satisfies_query` and `dynamic_bundle_satisfies_query` to
  easily check whether an entity containing certain components would
  match a query
- `World::{view, view_mut}` convenience short-hand for constructing a
  view directly from a `World`
- `ChangeTracker` helper to detect changes to components using `PartialEq`

### Changed
- Renamed `{View, PreparedView}::get_mut_n` to `get_many_mut` for consistency with the proposed std
  slice method
- Order `Entity` values by ID first, then generation

# 0.10.4

### Added
- `View` and `PreparedView` may now be iterated over, just like queries
- `View::contains` and `PreparedView::contains` convenience predicates
- `no_std` support for `hecs-macros`

### Fixed
- `CommandBuffer` now executes operations in the order they are recorded

# 0.10.3

### Added
- `Ref::map` and `RefMut::map` to reborrow a subfield of a component, or cast it to an unsized type

### Fixed
- `Ref::clone()` is now callable when containing types which do not implement `Clone`
- `Ref::clone()` could cause a panic as internal state wasn't being updated correctly

# 0.10.2

### Fixed
- Entity concatenation when inserts recorded in a `CommandBuffer` failed
- Incorrect access mode for `Satisfies` queries

# 0.10

### Added
- `DynamicBundle::has` to check whether a bundle contains a component
- `Archetype::satisfies` to check whether an archetype satisfies a query
- `serialize::{row,column}::serialize_satisfying` to serialize all entities that satisfy a query

### Changed
- MSRV raised to 1.65
- `hecs::QueryItem` replaced with GAT `Query::Item`

### Fixed
-  `World::{query_one, query_one_mut}` allowed violating a unique borrow.

# 0.9.1

### Fixed
- Unsound lifetimes in view accessors

# 0.9

### Changed
- Updated `World::get_unchecked` to match 0.8's changes to `World::get`

# 0.8.3

### Added
- `CommandBuffer::{insert_one, remove_one}` convenience methods (thanks tesselode!)

# 0.8.2

### Removed
- APIs deprecated in 0.7

# 0.8.1

### Fixed
- Empty archetypes no longer participate in dynamic query borrow-checking

# 0.8.0

### Added
- `World::satisfies` and `EntityRef::satisfies` to check if an entity would match a query

### Changed
- Many generic methods that previously took a `Component` now instead take either a
  `ComponentRef<'a>` or a `Query` to improve consistency with queries and address a common footgun:
  - `World::get`, `EntityRef::get`, and `Archetype::get` now take shared or unique references to
    component types.
  - Since `World::get_mut` and `EntityRef::get_mut` have been subsumed by their respective `get`
    methods, they have been removed.
  - `EntityBuilder` and `EntityBuilderClone`'s `get` and `get_mut` were refactored along the same
    lines for consistency. However, the `get_mut` method was not removed for these types since they
    do not perform dynamic borrow checking.
  - The `With`/`Without` query transformers now take a query that entities must/mustn't match rather
    than a component type. Additionally, the order of their generic arguments was reversed to place
    the query whose results will be yielded first.
- `SerializeContext` traits now take their serializer arguments by value, and must call `end()`
  themselves.

# 0.7.7

### Added
- `Entity::DANGLING` convenience constant

### Fixed
- Various bad behavior when dangling `Entity` handles are used
- Inconsistent component counts in column serialization

# 0.7.6

### Added
- `World::take` for moving complete entities between worlds
- `CommandBuffer::remove` and `CommandBuffer::despawn`

### Fixed
- Panics on use of cloned `BuiltEntityClone`s

# 0.7.5

### Changed
- Bump hashbrown version

# 0.7.4

### Added
- `get_unchecked` and `get_mut_n` methods on `View` and `PreparedView` for overlapping borrows

### Changed
- Minimum supported Rust version is now explicit in Cargo.toml, currently 1.57
- Several internal optimizations thanks to Adam Reichold

### Fixed
- `derive(DynamicBundleClone)` had an unintended dependency on `DynamicClone` being in scope
- `World::len` was incorrect following `World::clear`
- Missing re-export of `PreparedView`

# 0.7.3

### Fixed
- Insufficiently strict hecs-macros version constraints

# 0.7.2

### Added
- `World::exchange` provides an optimized path for a remove immediately followed by an insert
- Efficient random access can be performed within queries using `QueryBorrow::view` and similar
  methods, a generalization of `Column`/`ColumnMut`.

### Changed
- `World::column`/`column_mut` deprecated in favor of views.

# 0.7.1

### Added
- `EntityBuilderClone::add_bundle` accepting bundles of `Clone` components

# 0.7.0

### Added
- `Or` query combinator, allowing a single query to select entities that satisfy at least one of two
  sub-queries.
- `EntityRef::has` to efficiently check for the presence of a component without borrowing it
- `EntityBuilderClone` helper for working with dynamic collections of
  components that may be used repeatedly
- `Satisfies` query combinator, which yields a `bool` without borrowing any components
- `World::column` and `column_mut` for efficient random access within
  a single component type
- `CommandBuffer` helper for recording operations on a world in advance

### Changed
- Added a niche to `Entity`, making `Option<Entity>` the same size as a bare `Entity`. As a
  consequence, `Entity::from_bits` is now fallible, and deserialization of `Entity` values from
  older versions may fail.

### Fixed
- Compatibility with 32-bit MIPS and PPC
- Missing `Batch` reexport
- Missing `ArchetypeColumn` reexport

# 0.6.5

### Changed
- Internal memory layout adjusted, reducing `TypeId`-to-pointer look-ups for a minor speedup in
  per-archetype processing and component insertion/removal.

# 0.6.4

### Fixed
- `EntityRef::entity` panicking on empty entities

# 0.6.3

### Fixed
- An invalid `Entity` could panic rather than returning the appropriate error, especially after
  `World::clear`
- Reexported `BatchIncomplete`

# 0.6.2

### Fixed
- Reexported `BatchWriter`

# 0.6.1

### Fixed
- Random-access lookup structures were not correctly populated by column deserialization

# 0.6.0

### Changed
- `World::iter` no longer returns entity IDs directly; they can now instead be fetched from the
  `EntityRef`
- `World::spawn_batch` and `World::reserve` now employ `Vec`-style amortized resizing, improving
  performance when called repeatedly.

### Added
- `EntityRef::query` as an alternative to `World::query_one` when you already have an `EntityRef`
- `EntityRef::entity` accessor for recovering the entity's handle
- `PreparedQuery` for improved performance when repeatedly issuing the same query

# 0.5.2

### Fixed
- `World::query_mut` did not prevent aliasing mutable borrows within the query

# 0.5.1

### Changed
- Documentation updates only

# 0.5.0

### Changed
- Improved performance for spawning, inserting, or removing statically-typed component bundles

### Fixed
- `World::archetypes_generation` not updated when a column batch spawn introduces a new archetype

# 0.4.0

### Changed
- Row-major serialization moved under `serialize::row` and behind the `row-serialize` cargo feature

### Added
- `EntityRef::len` to query how many components an entity has
- Support for serializers that require maps to be of known length
- An alternative column-major serialization layout for better performance and compressibility, in
  the `serialize::column` module behind the `column-serialize` feature

### Fixed
- Incorrect behavior when building a `ColumnBatch` of zero entities

# 0.3.2

### Added
- The `serde` feature, enabling serialization of `Entity` handles, and a `serialization` module to
  simplify (de)serializing worlds
- `World::len()` exposing the number of live entities
- Access to component data inside `Archetypes` to allow custom column-major operations
- `ColumnBatch` for efficiently spawning collections of entities with the same components when those
  components' types are not statically known

# 0.3.1 (November 9, 2020)

### Fixed
- Incorrect alignment handling in `EntityBuilder`

# 0.3.0 (November 8, 2020)

This release includes API extensions and many optimizations, particularly to query
iteration. Special thanks are due to contributors mjhostet for performance improvements, sdleffler
and AngelOfSol for API improvements and internal refactoring, Veykril for rewriting
`#[derive(Bundle)]`, and cart for coordinating with the bevy community. This release wouldn't have
been possible without their hard work!

### Added
- `#[derive(Query)]` for more ergonomic specification of complex queries
- Support for generic, tuple, and unit structs in `#[derive(Bundle)]`
- `World::query_mut` and `World::query_one_mut` reduce setup cost when dynamic borrow checks are
  unnecessary
- `QueryItem<'a, Q>` type alias identifying the output of the query `Q` borrowing for lifetime `'a`
- `World::find_entity_from_id` allows finding a live entity's `Entity` handle from its 32-bit `id`.
- `World::spawn_at` allows creating a new entity for an existing `Entity` handle, enabling easier
  deserialization.
- `Archetype::component_types` simplifies certain scripting patterns

### Fixed
- Panic when passing empty bundles to `World::remove`
- Misbehavior when using tuple bundles with multiple fields of the same type
