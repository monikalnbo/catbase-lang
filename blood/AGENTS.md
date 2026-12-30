# catbase blood branch — agent guide

Architecture skeleton only. No implementation yet; implemented() is false in all 44 modules.
Implementation is lnbo's. Do not write compiler logic here unless lnbo asks.
- DDD six layers: interfaces -> application -> domain; infrastructure -> domain/shared;
  observability -> shared; shared is zero-dependency. Domain is pure logic, zero IO.
- Cross-module calls only through the target module's .blood interface (qualified names).
- Diagnostics via observability/diagnostics: classified, never downgraded, never fake-green.
- Compatibility contract: .cat syntax, generated .zig + runtime/runtime.zig, zig backend,
  examples/*.cat as golden tests. See docs/architecture.md and docs/uml/relations.svg.
