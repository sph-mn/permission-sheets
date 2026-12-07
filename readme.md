# permission-sheet

Compile JSON permission sheets to shell scripts that apply ownership and permission policies.

## Usage

```sh
cat sheets/* | permission-sheet > ensure-permissions
chmod +x ensure-permissions
./ensure-permissions
```

To compile a reset script that disregards exceptions:

```sh
cat sheets/* | permission-sheet --no-exceptions > reset-permissions
```

The compiler reads permission sheet data from standard input and writes a shell script to standard output. Each sheet is a complete JSON array of rules. For example:

```json
[
  ["/home/nonroot", { "file_permissions": "rw", "recursive": true }],
  ["/home/nonroot/**/exe", { "file_permissions": "rwx", "recursive": true }]
]
```

Standard input may contain zero or more complete sheets concatenated directly, with or without whitespace between them. Each sheet is a valid standalone JSON document; concatenated input is a sequence of JSON documents. The compiler identifies complete sheet arrays using bracket counting, skipping JSON strings, and parses each sheet using the standard JSON parser. Rules are processed in input order. Empty sheets (`[]`) contribute no rules.

The input contract requires complete JSON arrays of rules. The previous implicit-array fragment format is no longer supported.

## Rules

```text
[selector, declaration?, nested_rule...]
```

A selector is a string or an array of strings. Nested relative selectors extend the parent selector. Absolute selectors replace the parent selector. Nested rules do not inherit declaration properties. Declarations execute in input order, with an enclosing declaration preceding its nested declarations.

### Selectors

Ordinary selectors are POSIX shell pathname patterns. They are expanded when the generated script runs.

A complete `**` path component matches zero or more path components. The generated script uses `find` to discover matching paths, starting from the prefix before the first `**`. Ordinary wildcard components match within one path component.

```json
[
  [
    "/home/nonroot/**/exe/*",
    { "file_permissions": "rwx" }
  ]
]
```

This selects immediate non-hidden children of directories named `exe`, at any depth. The recursive search includes hidden directories but does not follow symbolic links or descend across filesystem boundaries.

Selectors must be shell words without whitespace, shell substitutions, or shell quoting. Glob patterns are supported. For recursive selectors and exception scopes, use lexical paths without `..` components or trailing slashes (except `/`). The caller is responsible for conforming to this contract. The compiler does not validate selector syntax.

## Declarations

All properties are optional:

- `owner`: owning user.
- `group`: owning group.
- `permissions`: default permission mode for files and directories.
- `file_permissions`: mode for non-directories, overriding `permissions`.
- `directory_permissions`: mode for directories, overriding `permissions`.
- `recursive`: apply the declaration to the selected paths and their descendants.
- `exception`: exception to structurally enclosing declarations.

Permissions consist of three comma-separated parts for owner, group, and other. The letters `r`, `w`, and `x` designate read, write, and execute. Missing parts are empty. Directory read permission implies execute when assigning modes.

If a declaration omits an ownership or permission property, that property is not assigned. Recursive operations use `find -xdev` and exclude symbolic links. Ordinary non-recursive operations retain the original shell glob and system utility behavior, including the treatment of symbolic links by those utilities.

## Exceptions

An exception constrains structurally enclosing declarations only. Its scope is the selected paths, including descendants when `recursive` is true. It does not constrain independent rules or a declaration on the same rule.

```json
[
  [
    "/home/nonroot",
    {
      "owner": "nonroot",
      "group": "nonroot",
      "file_permissions": "rw",
      "directory_permissions": "rwx",
      "recursive": true
    },
    [
      "personal/projects",
      {
        "exception": { "file_permissions": "x,," },
        "recursive": true
      }
    ],
    [
      "independent",
      {
        "exception": true,
        "recursive": true
      }
    ]
  ]
]
```

An exception object uses the same property names as a declaration. Set `owner` or `group` to `true` to preserve the corresponding ownership property. Permission strings are masks of bits to preserve, with the same default and override relationships as ordinary declarations. Directory normalization does not apply to masks.

In the example, files under `personal/projects` retain their existing owner execute bit; all other ordinary permission bits are assigned by the enclosing declaration. The enclosing declaration does not assign ownership or permissions under `independent`.

Multiple applicable exception masks combine by union. An exception of `true` preserves every declared property. An absent or false exception has no effect. `--no-exceptions` removes exception effects at compile time, leaving ordinary declarations intact.

Complete exceptions suppress mutations, not traversal. Exceptions apply to lexical pathnames, not aliases of filesystem objects. The compiler does not discover or execute project-local scripts.

Mode assignments use numeric `chmod` when no permission bits are excepted. Partial masks use symbolic `chmod` to preserve specified `rwx` bits while assigning the others. Partial assignments also explicitly clear setuid, setgid, and sticky bits; a full permission mask omits the mode assignment entirely. Ownership changes can have additional effects defined by the operating system.

## Output

The generated script uses POSIX shell functions, `find`, `chmod`, and `chown`. Recursive operations use batched command execution. A shared component matcher and batch worker are emitted only when recursive selectors or applicable exceptions require them. Paths are passed as arguments rather than newline-delimited data. There is no Bash, GNU `find`, or Node.js runtime dependency in the generated script.

Permission sheets are trusted compiler input; this is not a mechanism for enforcing policy against untrusted concurrent filesystem changes.
