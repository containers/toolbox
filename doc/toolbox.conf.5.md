% toolbox.conf 5

## NAME
toolbox.conf - Toolbx configuration file

## DESCRIPTION

Persistently overrides the default behaviour of `toolbox(1)`. The syntax is
TOML. Options with command line counterparts use the same names.
Currently, the only supported section is *general*.

## OPTIONS

**distro** = "DISTRO"

Create a Toolbx container for a different operating system DISTRO than the
host. Cannot be used with `image`.

**image** = "NAME"

Change the NAME of the image used to create the Toolbx container. This is
useful for creating containers from custom-built images. Cannot be used with
`distro` and `release`.

If NAME does not contain a registry, the local image storage will be
consulted, and if it's not present there then it will be pulled from a suitable
remote registry.

**release** = "RELEASE"

Create a Toolbx container for a different operating system RELEASE than the
host. Cannot be used with `image`.

**include-env** = ["NAME", ...]

Add environment variables to the built-in list forwarded from the host by
`toolbox enter` and `toolbox run`. Specify exact, case-sensitive names.
Variables absent from the host environment are skipped, and variables set to
an empty string are forwarded.

**exclude-env** = ["NAME", ...]

Remove environment variables from the list forwarded from the host by
`toolbox enter` and `toolbox run`. Specify exact, case-sensitive names.
If a name appears in both `include-env` and `exclude-env`, it is excluded.
Environment variables set by the image, Podman, or the shell can still be
present in the container.

These options also apply to containers that already exist, starting with the
next invocation of `toolbox enter` or `toolbox run`.

## FILES

The following locations are looked up in increasing order of priority:

**/etc/containers/toolbox.conf**

This is meant to be provided by the operating system distributor or the system
administrator, and affects all users on the host.

Fields specified here can be overridden by any of the files below.

**$XDG_CONFIG_HOME/containers/toolbox.conf**

This is meant for user-specific changes. Fields specified here override any of
the files above.

## EXAMPLES

### Override the default operating system distro:
```
[general]
distro = "fedora"
release = "45"
```

### Override the default image:
```
[general]
image = "registry.fedoraproject.org/fedora-toolbox:45"
```

### Customize host environment variables forwarded to a container
```
[general]
include-env = ["EDITOR", "VISUAL"]
exclude-env = ["SSH_AUTH_SOCK"]
```

## SEE ALSO

`toolbox(1)`, `toolbox-create(1)`, `toolbox-enter(1)`, `toolbox-run(1)`
