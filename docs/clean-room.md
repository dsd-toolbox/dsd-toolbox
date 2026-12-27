[DSD Toolbox](../README.md) › [Documentation](README.md) › Clean room

# Clean room

Both `sacd-spec` and `scarletbook-rs` live in the `dsd-toolbox` organisation.
scarletbook-rs, the library that reads SACD images and decodes DST, has a permissive licence
(MIT OR Apache-2.0). So it must not be derived from the GPL programs that read the SACD
format. It is written by contributors who have read only sacd-spec, and sacd-spec is written
without looking at the code of other programs.

## What is inside the wall

| Project | Inside the clean room |
|---|---|
| sacd-spec | Yes: it is what the clean side reads |
| scarletbook-rs | Yes: written from sacd-spec only |
| dsd2pcm-rs, dsd-upsample-rs, audioproof | No: DSD conversion and DSD files are not part of the SACD disc format |
| sacdfs, dsdbox, pysacd | No: programs that use scarletbook-rs through its public interface and its released builds |

The wall covers the code for the SACD disc format and the DST decoder, and nothing else.

## Rules

- Information may flow from the clean side to everyone else.
- Nothing flows the other way. What the other projects need reaches scarletbook-rs as an
  issue that states a requirement or a measurement. It never contains code, internals or
  links to code outside the wall.
- Benchmarks of scarletbook-rs are black-box: its released builds are measured and only the
  figures are published.
- scarletbook-rs takes no code from the other projects.

## For clean-room contributors

If you contribute to sacd-spec or scarletbook-rs, read only sacd-spec. Do not read this
repository or the other project repositories, and do not follow their links.

## See also

- [Contributing](../CONTRIBUTING.md)
- [Security](../SECURITY.md)
