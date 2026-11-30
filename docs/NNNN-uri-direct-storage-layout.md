# OCFL Community Extension NNNN: URI Direct Storage Layout

  * **Extension Name:** `NNNN-uri-direct-storage-layout`
  * **Authors:** Alvin Sebastian, Peter Sefton, John Ferlito
  * **Minimum OCFL Version:** 1.0
  * **OCFL Community Extensions Version:** 1.0
  * **Related to:** n/a

## Overview

This storage root extension describes a transparent OCFL storage layout for objects whose identifiers are URIs. The parts of each identifier are mapped directly to a multi-level directory path under the OCFL storage root, so the storage hierarchy reads like the identifiers.

Every OCFL object identifier must be a URI: it starts with a scheme and `:`, as defined in [RFC 3986 §3.1](https://www.rfc-editor.org/rfc/rfc3986#section-3.1). The identifier is used directly to create nested paths under the OCFL storage root. An extra directory called `__object__` is added to the path to safely ensure that OCFL object is not nested under another OCFL object.

The limitations of this layout are filesystem dependent, but are generally as follows:

* The size of each directory name cannot exceed the maximum allowed directory name size (for example, 255 bytes). The maximum combined length of path name cannot exceed the maximum allowed limit (for example, 4096 bytes).
* Depending on the path structure, performance may degrade as the size of a repository increases if a lot of objects are put under a single directory.

## Parameters

* **Name:** suffix
  * **Description:** The suffix to be appended to the end of the path
  * **Type:** string
  * **Default:** `/__object__`

## Procedure

The following steps map an OCFL object identifier to an OCFL object root path. Only these steps apply. An implementation must not change the identifier in any other way, such as percent-encoding or decoding it, converting its host with IDNA, or removing dot segments, as URI and URL parsers often do.

1. Split the identifier into its scheme, authority and path with the regular expression in [RFC 3986 Appendix B](https://www.rfc-editor.org/rfc/rfc3986#appendix-B), and take the host from the authority ([RFC 3986 §3.2](https://www.rfc-editor.org/rfc/rfc3986#section-3.2)). Ignore the rest.
2. Lower-case the scheme. Here and below, lower-casing changes only the ASCII letters `A`–`Z`. Every scheme is mapped the same way; `file` is not treated specially.
3. If the scheme is `http`, `https`, `ws`, `wss` or `ftp`, lower-case the host. Every other host is kept as written.
4. If the scheme is `arcp` and the host starts with one of the prefixes `name,`, `uuid,` or `ni,` defined by the [Archive and Package (arcp) URI scheme](https://datatracker.ietf.org/doc/draft-soilandreyes-arcp/) (matched ASCII case-insensitively; the host keeps its case):
   * Replace the `,` that ends the prefix with `_`. Any later `,` is part of the value and is kept.
   * If the prefix is `ni,`, replace the `;` between the hash algorithm and the hash value with `/`.

   Every other `,` and `;` is kept, as is every host of another scheme.
5. If the host is not empty, start the object root path with the scheme, `_` and the host. Otherwise, start it with the scheme alone.
6. Remove the leading `/` and one trailing `/` from the path, if present. If anything is left, append `/` and the rest of the path, as written.
7. Append the suffix to the final pathname.

## Example

### Example 1

This example demonstrates what the OCFL storage hierarchy looks like when using the default configuration.

#### Mappings

NOTE: The [Archive and Package (arcp) URI scheme](https://www.research.manchester.ac.uk/portal/files/76956641/arcp.html) (ARCP) is used in these examples. It allows URI IDs to be minted locally by an archive which can be used in Linked Data systems as URIs.

| Object ID | Object Root Path |
| --- | --- |
| https://example.com/a | `https_example.com/a/__object__` |
| https://example.com/a/b.c | `https_example.com/a/b.c/__object__` |
| https://doi.org/10.3897/rio.8.e93937 | `https_doi.org/10.3897/rio.8.e93937/__object__` |
| arcp://name,md/a/b/c | `arcp_name_md/a/b/c/__object__` |
| arcp://ni,sha-256;f4OxZX_x_FO5LcGBSKHWXfwtSx-j1ncoSt3SABJtkGk/ | `arcp_ni_sha-256/f4OxZX_x_FO5LcGBSKHWXfwtSx-j1ncoSt3SABJtkGk/__object__` |
| file:///temp/a/b | `temp/a/b/__object__` |
| file://temp/a/b | `temp/a/b/__object__` |
| //a/b/c | `a/b/c/__object__` |
| /a/b/c | `a/b/c/__object__` |
| a/b/c | `a/b/c/__object__` |

#### Storage Hierarchy

```
[storage_root]/
├── 0=ocfl_1.0
├── ocfl_layout.json
├── https_example.com
│   └── a
│       ├── __object__
│       │   ├── 0=ocfl_object_1.0
│       │   ├── inventory.json
│       │   ├── inventory.json.sha512
│       │   └── v1 [...]
│       └── b.c
│           └── __object__
│               ├── 0=ocfl_object_1.0
│               ├── inventory.json
│               ├── inventory.json.sha512
│               └── v1 [...]
├── arcp_name_md
│   └── a
│       └── b
│           └── c
│               └── __object__ [...]
[...]
```

### Example 2

This example demonstrates the effect of using a custom `suffix` to change the default `/__object__` name convention as the leaf directory that contains an OCFL Object. If set to an empty string, the user must ensure that all the supplied URIs have a structure that does not allow nested objects.

#### Parameters

```json
{
    "extensionName": "NNNN-uri-direct-storage-layout",
    "suffix": ".object"
}
```

#### Mappings

| Object ID | Object Root Path | Notes
| --- | --- | --- |
| /a/b | `a/b.object` | |
| /a/b/c | `a/b/c.object` | |
| /a/b/c2 | `a/b/c2.object` | |

#### Storage Hierarchy

```
[storage_root]/
├── 0=ocfl_1.0
├── ocfl_layout.json
├── a
│   ├── b.object
│   │   ├── 0=ocfl_object_1.0
│   │   ├── inventory.json
│   │   ├── inventory.json.sha512
│   │   └── v1 [...]
│   └── b
│       ├── c.object
│       │   ├── 0=ocfl_object_1.0
│       │   ├── inventory.json
│       │   ├── inventory.json.sha512
│       │   └── v1 [...]
│       └── c2.object
│           ├── 0=ocfl_object_1.0
│           ├── inventory.json
│           ├── inventory.json.sha512
│           └── v1 [...]
[...]
```
