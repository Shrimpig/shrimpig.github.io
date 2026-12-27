---
title: "LiteRSan: Lightweight Memory Safety Via Rust-specific Program Analysis"
authors: "<strong>Tianrou Xia</strong>, Kaiming Huang, Dongyeon Yu, Yuseok Jeon, Jie Zhou, Dinghao Wu, Taegyu Kim"
pdf: "/files/litersan.pdf"
pdf: [PDF Coming Soon]
permalink: /publication/litersan.md/
date: 2026-12-01
venue: 'Network and DistributedSystem SecuritySymposium (NDSS 2027).'
paperurl: 'https://shrimpig.github.io/files/litersan.pdf'
---
__Abstract__  
Rust provides strong memory safety guarantees, but unsafe code can bypass compiler-enforced checks and reintroduce spatial and temporal memory errors. Existing Rust sanitizers largely build on AddressSanitizer (ASan). Although these sanitizers reduce instrumentation by selectively retaining ASan checks, their pointer analyses do not model Rust’s ownership and lifetime semantics, and they continue to rely on ASan’s heavyweight runtime mechanisms and inherit its detection limitations.

We present LITERSAN, a memory safety sanitizer that combines Rust-specific static analysis with lightweight metadata-based runtime validation. LITERSAN identifies pointers whose uses may escape Rust’s native safety guarantees by tracking pointer derivations while accounting for ownership semantics, thereby reducing over-approximation. For these pointers, LITERSAN maintains compact spatial and temporal metadata and selectively instruments the operations required to keep this metadata consistent and validate memory accesses, avoiding ASan’s red zones, shadow memory, and quarantine. Across 28 Rust benchmarks, LITERSAN incurs only 35.09% execution-time overhead and 1.60% memory overhead, substantially reducing runtime overhead compared with ERASan and RustSan. In security evaluation, LITERSAN detects all 60 evaluated in-scope RustSec vulnerabilities, including four that ASan misses. These results demonstrate that exploiting Rust-specific semantics can substantially reduce sanitization cost while detecting memory safety violations beyond those covered by existing ASan-based Rust sanitizers.
