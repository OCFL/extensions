# OCFL Community Extension NNNN: URI Direct Storage Layout

  * **Extension Name:** `NNNN-uri-direct-storage-layout`
  * **Authors:** Alvin Sebastian, Peter Sefton, John Ferlito
  * **Minimum OCFL Version:** 1.0
  * **OCFL Community Extensions Version:** 1.0
  * **Related to:** n/a

## Overview

This storage root extension describes a transparent OCFL storage layout for objects whose identifiers are URIs. The parts of each identifier are mapped directly to a multi-level directory path under the OCFL storage root, so the storage hierarchy reads like the identifiers.

Every OCFL object identifier must be a URI: it starts with a scheme and `:`, as defined in [RFC 3986 §3.1](https://www.rfc-editor.org/rfc/rfc3986#section-3.1). The identifier is used directly to create nested paths under the OCFL storage root.

Each object root path ends with the `suffix` parameter, `/__object__` by default. The suffix marks the object root, so one identifier can be the start of another (`https://example.org/a` and `https://example.org/a/b`) without one OCFL object being inside another, which OCFL forbids ([E001](https://ocfl.io/1.1/spec/#E001), [E085](https://ocfl.io/1.1/spec/#E085)). For the same reason, an identifier is an error if a directory above its object root ends with the suffix (see [Errors](#errors)): `https://example.org/a/__object__/b` would put an object inside the object root of `https://example.org/a`. The suffix can't be empty, since nesting then couldn't be ruled out from the identifier alone. The default uses double underscores because they rarely appear in real identifiers.

## Parameters

* **Name:** suffix
  * **Description:** Appended, as written, to the path mapped from the identifier to give the object root path. With a leading `/` it adds a directory (`/__object__`: `a/b/__object__`); without one it extends the last directory name (`.object`: `a/b.object`).
  * **Type:** string
  * **Constraints:** Must be either `/` followed by a name, or a name alone. The name must not be empty, must use only `A`–`Z`, `a`–`z`, `0`–`9`, `.`, `_` and `-`, and must not end with `.`. After a leading `/`, the name must not start with `.`. A layout configuration whose `suffix` breaks these constraints is invalid.
  * **Default:** `/__object__`

## Procedure

The following steps map an OCFL object identifier to an OCFL object root path. Only these steps apply. An implementation must not change the identifier in any other way, such as percent-encoding or decoding it, converting its host with IDNA, or removing dot segments, as URI and URL parsers often do.

1. Split the identifier into its scheme, authority and path with the regular expression in [RFC 3986 Appendix B](https://www.rfc-editor.org/rfc/rfc3986#appendix-B). The authority is the host ([RFC 3986 §3.2.2](https://www.rfc-editor.org/rfc/rfc3986#section-3.2.2)); an identifier with userinfo, a port, a query or a fragment is an error.
2. Lower-case the scheme. Here and below, lower-casing changes only the ASCII letters `A`–`Z`. Every scheme is mapped the same way; `file` is not treated specially.
3. If the scheme is `http`, `https`, `ws`, `wss` or `ftp`, lower-case the host. Every other host is kept as written.
4. If the scheme is `arcp` and the host starts with one of the prefixes `name,`, `uuid,` or `ni,` defined by the [Archive and Package (arcp) URI scheme](https://datatracker.ietf.org/doc/draft-soilandreyes-arcp/) (matched ASCII case-insensitively; the host keeps its case):
   * Replace the `,` that ends the prefix with `_`. Any later `,` is part of the value and is kept.
   * If the prefix is `ni,`, replace the `;` between the hash algorithm and the hash value with `/`.

   Every other `,` and `;` is kept, as is every host of another scheme.
5. If the host is not empty, start the object root path with the scheme, `_` and the host. Otherwise, start it with the scheme alone.
6. Remove the leading `/` and one trailing `/` from the path, if present. If anything is left, append `/` and the rest of the path, as written.
7. Append the suffix, as written, to give the object root path.
8. If the identifier or its object root path matches any rule in [Errors](#errors), the identifier is an error: it has no object root path, and the object must not be stored.

## Errors

An identifier is an error if:

1. It doesn't start with a scheme and `:` ([RFC 3986 §3.1](https://www.rfc-editor.org/rfc/rfc3986#section-3.1): a letter, then letters, digits, `+`, `-` or `.`), so it isn't a URI.
2. It contains a character that RFC 3986 doesn't allow in a URI: space, `"`, `<`, `>`, `\`, `^`, `` ` ``, `{`, `|`, `}`, a control character (U+0000–U+001F or U+007F), or `[` or `]` outside the host. Non-ASCII characters are allowed, as in IRIs ([RFC 3987](https://www.rfc-editor.org/rfc/rfc3987)).
3. It contains a `%` that isn't followed by two hexadecimal digits.
4. It contains a percent escape with lower-case hexadecimal digits (`%2f`) or one that encodes an unreserved character (`%41` for `A`, `%2E` for `.`). [RFC 3986 §2.1](https://www.rfc-editor.org/rfc/rfc3986#section-2.1) and [§2.3](https://www.rfc-editor.org/rfc/rfc3986#section-2.3) make these equivalent to other forms, so each URI has only one form here.
5. It has a query or a fragment, even an empty one: it contains `?` or `#`.
6. Its authority has userinfo (`@`), a port (`:`, even with no number) or an IP-literal host (`[…]`).
7. Its path has an empty segment, other than a single trailing `/` (`https://example.org/a//b`).
8. A path segment is `.` or `..`.
9. Its scheme is `arcp` and its host (prefix matched ASCII case-insensitively) is `name,` or `uuid,` with nothing after it, or starts with `ni,` without a non-empty hash algorithm, `;` and non-empty hash value.
10. It has neither a host nor a path (`urn:`, `arcp://`, `file:///`).
11. The first segment of its object root path is `extensions` or starts with `ocfl_`, compared ASCII case-insensitively. OCFL reserves these names in the storage root.
12. It isn't in Unicode Normalization Form C (NFC), as [RFC 3987 §5.3.2.2](https://www.rfc-editor.org/rfc/rfc3987#section-5.3.2.2) recommends for IRIs.
13. A segment of its object root path is longer than 255 bytes in UTF-8.
14. A directory above its object root ends with the suffix, compared ASCII case-insensitively (`https://example.org/a/__object__/b`, `https://example.org/a/__OBJECT__`). That directory could be another identifier's object root.

## Limitations

* Different identifiers can share an object root path:
  * a trailing `/`: `https://example.org/a/` and `https://example.org/a`;
  * an empty authority: `file:///data/x`, `file:/data/x` and `file:data/x` all map to `file/data/x/__object__`;
  * on a case-insensitive file system, such as the defaults on macOS and Windows, identifiers that differ only in case: `https://example.org/Item1` and `https://example.org/item1`, or `arcp://name,AuTS` and `arcp://name,auts`. The reserved-name and suffix checks compare ASCII case only.

  This extension doesn't require an implementation to detect a shared object root; one that doesn't will write the second object into the first object's root. An implementation may compare the `id` in the existing object's inventory and refuse the second identifier. Whoever mints identifiers should avoid these cases.
* Identifiers that name the same resource can still be different objects: `https://bücher.example/a` and `https://xn--bcher-kva.example/a` are not converted with IDNA, so they map to different object roots.
* OCFL allows other files at the top of the storage root ([OCFL §4.1](https://ocfl.io/1.1/spec/#root-structure)). Such a file blocks identifiers whose object root path starts with its name: a file `notes.md` blocks `notes.md:x`. Implementations may refuse these identifiers.
* Some identifiers can't be stored on Windows: `:` and `*` are allowed in identifiers but not in Windows file names (`urn:isbn:9780141036144` maps to `urn/isbn:9780141036144/__object__`), nor are directory names ending in `.` or device names such as `CON` and `NUL`.
* The full path of an object root includes the storage root's own path, so this extension can't check it against a file system's path length limit (for example, 260 characters by default on Windows).
* Performance may degrade as a repository grows if many objects are put under a single directory.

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
