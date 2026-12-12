# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.2](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v3.0.1...v3.0.2) (2026-12-12)


### Bug Fixes

* **deps:** split .NET runtime packages per target framework ([8f2da9a](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/8f2da9a1816e88e27f177dfc43398ed955ac1b3f))

## [3.0.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v3.0.0...v3.0.1) (2026-11-22)


### Bug Fixes

* build the generator against Roslyn 5.0 so every .NET 10 SDK loads it ([#300](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/300)) ([e90fc2f](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/e90fc2f1b2b07fe8ccb37d487f4427a79e957633))

## [3.0.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.11.1...v3.0.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* netstandard2.1, net8.0 and net9.0 assets are no longer shipped; MemoryPackSerializer<T> is removed in favour of MemoryPackableSerializer<T>; the parameterless and options-only MessagePackSerializer<T> constructors are removed, so it requires a resolver. See the Behaviour change section of the release notes for migration steps.

### Features

* remove the reflection-based constructors of the MemoryPack and MessagePack serializers, so neither adapter carries trim or AOT annotations ([0e66c30](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/0e66c307ed433a0d757330cf79fa393f46246cc3))
* target net10.0 and net11.0, drop netstandard2.1, net8.0 and net9.0 ([0e66c30](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/0e66c307ed433a0d757330cf79fa393f46246cc3))

## [2.11.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.11.0...v2.11.1) (2026-11-16)


### Bug Fixes

* embed PDBs so Go to Definition shows the package source ([#289](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/289)) ([0957144](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/0957144411aa92d61bbd08b9605c6c65cdec9c75))

## [2.11.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.10.0...v2.11.0) (2026-11-11)


### Features

* add net11.0 target ([#269](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/269)) ([6c31d93](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/6c31d93a22977dad4a03e1a33c37f465355c6383))


### Documentation

* add context7.json to claim the library on Context7 ([#266](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/266)) ([5500091](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/55000913a397b319cb3d7d63248599e6f34019ad))

## [2.10.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.9.0...v2.10.0) (2026-10-30)


### Features

* warn when MemoryPack cannot validate a struct value object ([#255](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/255)) ([d44d09e](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/d44d09ec8b8d4793eff9df179763fe95fedf08f8))

## [2.9.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.8.5...v2.9.0) (2026-10-28)


### Features

* build value objects through their static factory ([#249](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/249)) ([ab26537](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/ab26537fc6bc668922ad7b7ab024446cc7579846)), closes [#248](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/248)

## [2.8.5](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.8.4...v2.8.5) (2026-10-21)


### Documentation

* re-run the benchmarks pinned, with three launches ([#239](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/239)) ([268f867](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/268f8676a074aafa39e91825f74116666bb2ace4))

## [2.8.4](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.8.3...v2.8.4) (2026-10-18)


### Tests

* measure serialisation allocation gates in steady state ([#231](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/231)) ([379a3dc](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/379a3dcaec020fbbe4e11b10d18390b75eb4ddb1))

## [2.8.3](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.8.2...v2.8.3) (2026-10-16)


### Documentation

* rewrite the readme as a product page ([#221](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/221)) ([b878779](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/b8787793bd9783b7b2f29066808b3ec8a992d18d))

## [2.8.2](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.8.1...v2.8.2) (2026-10-15)


### Documentation

* sync serialisation readme benchmarks with docs/performance.md ([#215](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/215)) ([e1d6d8a](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/e1d6d8a5c2987aa56a531af1cb4a8355d0bd39dc))


### Tests

* move hand-rolled GC allocation checks onto AllocationGate ([#217](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/217)) ([e2acb1e](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/e2acb1ee6defc58ec3d043dce84f566381b4b7ea)), closes [#214](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/214)

## [2.8.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.8.0...v2.8.1) (2026-10-11)


### Bug Fixes

* throw when the default Deserialize&lt;T&gt; gets null for a struct ([#209](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/209)) ([bec9377](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/bec93772bdb7a07f9de9b3fd1f74870bb0154f06))

## [2.8.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.7.0...v2.8.0) (2026-10-11)


### Features

* add generic Deserialize&lt;T&gt; to ISerializerDispatcher ([#206](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/206)) ([39f7ab8](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/39f7ab8c60cc5dce49a1d574efe6a62e8945b793)), closes [#205](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/205)

## [2.7.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.6.1...v2.7.0) (2026-10-11)


### Features

* add IBufferWriter overloads to ISerializerDispatcher ([#202](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/202)) ([fae7427](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/fae742744e540ce562d696a00e0271b4f740746b)), closes [#201](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/201)

## [2.6.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.6.0...v2.6.1) (2026-10-11)


### Performance Improvements

* remove per-call allocations from the serializer hot paths ([#199](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/199)) ([3298124](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/329812453d7f8016fe2c09b185f9238550714fa4)), closes [#198](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/198)

## [2.6.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.5.1...v2.6.0) (2026-10-10)


### Features

* add AOT-safe constructors to the MemoryPack and MessagePack serializers ([#196](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/196)) ([9ec594d](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/9ec594dcd65bb21135ea36d798485e97ea17fbb2))

## [2.5.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.5.0...v2.5.1) (2026-09-30)


### Bug Fixes

* qualify colliding generated names and honour ZeroAllocGeneratedAccessibility ([#187](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/187)) ([bed58db](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/bed58db3fa9887c40ee8d33870e0511492730ff5)), closes [#185](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/185)

## [2.5.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.7...v2.5.0) (2026-09-30)


### Features

* declare closed generic types serializable with an assembly-level attribute ([#186](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/186)) ([22285a4](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/22285a4726c7ef6b4d3872ab07fa820016eab17c)), closes [#183](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/183)


### Bug Fixes

* generate compilable [ValueObject] serializers for record classes, classes and nested types ([85b2518](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/85b2518bfdc07751568935f37077889e270c1c38))
* qualify generated hint names with the namespace so same-named types do not collide ([#181](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/181)) ([d9b1881](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/d9b1881d82e40cdee06c2da6ae78c722fb9fb337))
* report ZASZ005 and ZASZ006 for [ValueObject] shapes that cannot be fully generated ([85b2518](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/85b2518bfdc07751568935f37077889e270c1c38))

## [2.4.7](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.6...v2.4.7) (2026-09-30)


### Performance Improvements

* keep the [ValueObject] generator pipeline cached across unrelated edits ([#176](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/176)) ([ba36d9b](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/ba36d9b8ea22c807f866075fb62357a1edd9cf71)), closes [#175](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/175)

## [2.4.6](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.5...v2.4.6) (2026-09-28)


### Bug Fixes

* generate compilable serializers for struct types ([04f5bf9](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/04f5bf99b06d92edb9c39910e85d6d06d491bfe2))
* report ZASZ diagnostics at a source location that #pragma can suppress ([#174](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/174)) ([a954af5](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/a954af54135b1b3bc5eb1a7868ad4d25d4cd4766))
* resolve MessagePack formatters for nullable value objects under NativeAOT ([04f5bf9](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/04f5bf99b06d92edb9c39910e85d6d06d491bfe2))


### Documentation

* pass the content type to RestSerializerAdapter in the REST snippet ([#168](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/168)) ([b90a46d](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/b90a46d8521a24bd756f5a59a876ca6d557495a7))
* update REST integration for Rest 3.0, RestSerializerAdapter removed ([#171](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/171)) ([ee45e46](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/ee45e4657cb1a7fd98740a7004a3eab2dfb05fa1)), closes [#170](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/170)

## [2.4.5](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.4...v2.4.5) (2026-09-26)


### Bug Fixes

* mark released analyzer rules and public api as shipped and automate the move ([#156](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/156)) ([4f78e98](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/4f78e987c4412ba593b97504cb8a31aa61a8fa98))

## [2.4.4](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.3...v2.4.4) (2026-09-20)


### Bug Fixes

* pack every src package instead of a hardcoded list ([#145](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/145)) ([c90c753](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/c90c753c9ccecb0fed7b5b2fa267791c32110069))

## [2.4.3](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.2...v2.4.3) (2026-09-20)


### Bug Fixes

* **ci:** pin the SDK floor at the .NET 10 GA band, not the newest patch ([#141](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/141)) ([b93d45a](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/b93d45afdf7990924e488246c6c6f27bf3f970c3))

## [2.4.2](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.1...v2.4.2) (2026-09-19)


### Bug Fixes

* **ci:** stamp the assembly version when publishing from a manifest ([#136](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/136)) ([827dd40](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/827dd4082acf001df563d4f278ce7794bd248c36))

## [2.4.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.4.0...v2.4.1) (2026-08-07)


### Bug Fixes

* **deps:** bump MessagePack 3.1.4 -&gt; 3.1.8 for published security advisories ([#46](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/46)) ([21da7bf](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/21da7bf2ac3d8b3f20c76e58d4f0765bcab1043b))


### Documentation

* stop instructing the setup that double-loads the generator ([#45](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/45)) ([d5e700b](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/d5e700bdbddd3e16fd34ffd918b2809d2988c199)), closes [#44](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/44)

## [2.4.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.3.3...v2.4.0) (2026-06-10)


### Features

* **generator:** extend value-object serialization to 6 common underlying types ([#41](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/41)) ([5657c4c](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/5657c4ccae4cd8d7153157af0147daece17d6c43))

## [2.3.3](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.3.2...v2.3.3) (2026-05-28)


### Bug Fixes

* **generator:** emit MessagePack IFormatterResolver for AOT source-gen interop ([#39](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/39)) ([386161d](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/386161daced56baf78a2d8b46812c75f12642326))

## [2.3.2](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.3.1...v2.3.2) (2026-05-27)


### Bug Fixes

* **generator:** emit JsonTypeInfoResolver for AOT-friendly value-object metadata ([#36](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/36)) ([8bbab64](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/8bbab64e2fce8f6e71c047da858e6e9558fad599))

## [2.3.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.3.0...v2.3.1) (2026-05-27)


### Bug Fixes

* **generator:** JsonSerializerContext-friendly converter registration helper ([#34](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/34)) ([6d47dae](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/6d47dae5331dfc89dd1b6af949a847dbc413dde6))

## [2.3.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.2.0...v2.3.0) (2026-05-27)


### Miscellaneous

* trigger release-please for 2.3.0 ([24cf73d](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/24cf73d78c28f85195a971f43ace3846aef764a0))

## [2.2.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.1.0...v2.2.0) (2026-05-13)


### Features

* **benchmarks:** add raw-vs-wrapped comparison for ZA.Serialisation overhead ([#30](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/30)) ([881464a](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/881464ac43a2647211d06f2366b5174917b3d0ca))

## [2.1.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.0.1...v2.1.0) (2026-05-01)


### Features

* bundle source generator into ZeroAlloc.Serialisation package ([4969caf](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/4969caf327b1ad3a2f22ae2c04f6421fff4b287c))
* bundle source generator into ZeroAlloc.Serialisation package ([91f0fdd](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/91f0fdd46a4294f5b09133c417b65fdfa327dbc9))
* lock public API surface (PublicApiAnalyzers + api-compat gate) ([#24](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/24)) ([bf8727a](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/bf8727aa9fe9e1c3c22fd2dd06eba225d2e4a803))

## [2.0.1](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v2.0.0...v2.0.1) (2026-04-30)


### Bug Fixes

* pack generator DLL under analyzers/dotnet/cs ([5985425](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/5985425639f912c44db22e8029d48be830dd0b1d))
* pack generator DLL under analyzers/dotnet/cs ([be8f5b3](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/be8f5b327cdd05c4fb57818c8eb741c80faa5dbe))

## [2.0.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v1.3.0...v2.0.0) (2026-04-22)


### ⚠ BREAKING CHANGES

* **generator:** STJ emission binds to JsonSerializerContext (AOT-safe) ([#17](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/17))

### Features

* **generator:** add ZASZ001-003 diagnostics for malformed serializable types ([#12](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/12)) ([f41c796](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/f41c79604dc05a980e226836cc64b4d01fe0cabe))
* **generator:** STJ emission binds to JsonSerializerContext (AOT-safe) ([#17](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/17)) ([098bb17](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/098bb177b06e52d46899d0303ddd8d7a54f1bcd2))


### Bug Fixes

* **generator:** emit valid c# for systemtextjson body + support record types ([#9](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/issues/9)) ([532b3c0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/532b3c0503b5202cc61188f7a2cf8840c3052c15))

## [1.3.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v1.2.0...v1.3.0) (2026-04-18)


### Features

* add SystemTextJsonFallbackDispatcher ([6744ada](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/6744adada48e9511fd1811b18773f9ebd6dea6b3))
* add WithSystemTextJsonFallback DI extension ([52aa9e9](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/52aa9e9ee9d38ec118abff85a5cdd4714c183431))


### Bug Fixes

* address quality review issues in SystemTextJsonFallbackDispatcher ([f4e4e93](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/f4e4e935ee97b0251bde0ca11324791713cc0ffc))
* address quality review issues in WithSystemTextJsonFallback ([5e58a46](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/5e58a469723fa91d6aeab6904a89ce2be0bb727e))
* exclude STJ fallback files from netstandard2.1 TFM ([e9e8c58](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/e9e8c58e9aa1773673e958f9ce1ed28688a541b7))

## [1.2.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v1.1.0...v1.2.0) (2026-04-17)


### Features

* add DispatcherEmitter — generates SerializerDispatcher per assembly ([f56d05a](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/f56d05a9256f11d5620c6049979b58c07dd14572))
* add ISerializerDispatcher runtime-type dispatch interface ([4766772](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/4766772eee5e24c8dfed9643938fd635308ae8d2))
* wire DispatcherEmitter into SerializerGenerator via Collect() ([6d61d67](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/6d61d678ab01dc11b3fd64318e2bee2cacff0127))


### Bug Fixes

* use TryAddSingleton in generated DI extensions to avoid overwriting user registrations ([9e68f1e](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/9e68f1e30d2cc1052242f6973003e868d6d4200a))

## [Unreleased]

### Added

- `ISerializerDispatcher` — new interface for runtime-type dispatch: `Serialize(object, Type)` and `Deserialize(ReadOnlyMemory<byte>, Type)`. Allocation-tolerant by design; intended for use by infrastructure packages like `ZeroAlloc.EventSourcing`.
- Source generator now emits `SerializerDispatcher.g.cs` per assembly — a `public sealed partial class SerializerDispatcher : ISerializerDispatcher` with a compile-time switch over all `[ZeroAllocSerializable]` types. Zero reflection, AOT-safe.
- Source generator now emits `SerializerDispatcherExtensions.g.cs` per assembly — adds `AddSerializerDispatcher()` to the generated `SerializerServiceCollectionExtensions` partial class.

### Fixed

- Generated per-type DI extensions now use `TryAddSingleton` instead of `AddSingleton`. User-provided registrations are no longer silently overwritten.

## [1.1.0](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/compare/v1.0.0...v1.1.0) (2026-04-01)


### Features

* add package icon to all NuGet packages ([0a410a9](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/0a410a9e64e9b4eb56b0d5dced9fe88a262a2af1))

## 1.0.0 (2026-04-01)


### Features

* **core:** add ISerializer&lt;T&gt; and ZeroAllocSerializableAttribute ([035637d](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/035637d492009bf9e2bdfede322b35cef52eb42a))
* **generator:** add SerializerGenerator with model extraction and emitters ([7e83017](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/7e8301734e65b0636c3032410864445e29d56acd))
* **memorypack:** add MemoryPackSerializer&lt;T&gt; ([b8ab02c](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/b8ab02ceac3faa058ce7920a65f1aad88c6acd73))
* **messagepack:** add MessagePackSerializer&lt;T&gt; ([8c68719](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/8c687199cac8c10003bfb0d05387b5434aa45aa2))
* **systemtextjson:** add SystemTextJsonSerializer&lt;T&gt; ([5660e70](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/5660e7039afab7685e20228ca6c8e8200b17c500))


### Bug Fixes

* **build:** exclude netstandard2.1 from adapter projects incompatible with it ([f5bb003](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/f5bb003114538c562d80eb0e55436acf24b7361e))
* **core:** address code review issues — Utf8JsonWriter flush, MessagePack alloc comment, test fixes ([d2a30c5](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/d2a30c5cabb137a2728b6c76dab906251f5aefc8))
* **generator:** document internal class constraint, fix spurious async in tests ([6feaf36](https://github.com/ZeroAlloc-Net/ZeroAlloc.Serialisation/commit/6feaf3629b5feeda802470584cc8788af5810a21))
