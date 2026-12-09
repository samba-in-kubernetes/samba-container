
# Using the Samba AD DC Server Image

The container image for the Samba Active Directory Domain Controller (AD DC)
defaults to the `samba-dc-container` entrypoint. If invoked without arguments,
the container image defaults to the arguments `run --setup=provision
--setup=populate`. You can bypass the `samba-dc-container` entrypoint to run
any of the binaries in the container if you wish. However, the document that
follows assumes the use of the `samba-dc-container` entrypoint.


The `samba-dc-container` entrypoint is designed to make the container image
feel like a cohesive application rather than just a collection of parts.
However, there are times that a low-level understanding of Samba and Active
Directory is useful and this document will assume some familiarity
with them. If you're reading this document and find sections that you feel
need better explanation, please file an issue in our project.

The `samba-dc-container` tool has a built in help system. Pass --help to
the command or after any subcommand (example: `run --help`) to
display the internal help text. The built-in help text will be the
most up to date reflecting the version in use, but likely terser than
this document.

The `samba-dc-container` tool shares its code and many of its options with the
`samba-container` tool used by the [Samba server image](server.md). Both
are provided by the sambacc project.


## General Configuration

There are two critical values that control the samba-dc-container tool.  First,
the command line option `--config` and the equivalent environment variable
`SAMBACC_CONFIG` specifies a path (or colon separated paths) to a JSON based
configuration file. The JSON based configuration can contain multiple
"instances" and so the `--identity` option and/or the equivalent environment
variable `SAMBA_CONTAINER_ID` provides a name to identify which configuration
to use. The tool will exit with an error if no identity is available.

The complete [documentation for the JSON configuration
file](https://github.com/samba-in-kubernetes/sambacc/blob/master/docs/configuration.md)
can be found in the sambacc project. A default configuration file is included
as part of container image which specifies a simple demonstration domain,
`DOMAIN1.SINK.TEST`, with a number of example users and groups.

Other global CLI options include:
* `--username`  For any command that may require a username, specify a user name.
* `--password` For any command that may require a password, specify a password.
* `--samba-debug-level` Specify an integer, from 0 to 10, that will be
  passed to Samba commands for debugging purposes.
* `--skip-if` Specify a condition. If the condition is met the command
  will be skipped (it will not be further executed). Conditions include
  `file:[!]<path>`, `env:<var>(==|!=)<value>`, and `always:`.
* `--skip-if-file` (Deprecated) Specify the location of a file. If the file
  exists the command will be skipped. Prefer `--skip-if file:<path>`.
* `--debug` Enable debug level logging of the `samba-dc-container` tool.


## Running the Domain Controller

The `run` subcommand starts the Samba AD DC. The server runs in the
foreground as is typical for application containers. Because the Samba AD DC
uses certain file system xattrs the container must currently be run with
privileges (`--privileged`, or at minimum the `SYS_ADMIN` capability).
For example, to start the domain controller with the default settings you can
run `podman run --rm --privileged --name dc quay.io/samba.org/samba-ad-server:latest`.

The option `--setup` may be specified one or more times. The values
to the setup option tell the tool what setup steps to perform before
starting up the server. This allows one to have more precise control
over the container configuration and environment.

Valid values include:
* `provision` - Provision a new domain using the values in the sambacc
  configuration. If the container already has a provisioned domain (the file
  `/etc/samba/smb.conf` exists) this step does nothing.
* `populate` - Add the organizational units, groups, and users listed in the
  sambacc configuration to the domain. Once complete, a marker file
  `/var/lib/samba/POPULATED` is created and this step will do nothing on
  subsequent runs.
* `wait-domain` - Block until the domain named in the configuration can
  be found in DNS (by looking for the `_ldap._tcp.<realm>` SRV record).
  This requires the `dnspython` library to be available in the container.
* `join` - Join an existing domain as an additional domain controller rather
  than provisioning a new domain. If the container already has a
  configured domain (the file `/etc/samba/smb.conf` exists) this step does
  nothing.

Setup steps are always performed in the order `wait-domain`, `join`,
`provision`, `populate` regardless of the order of the options. Regardless of
the setup steps selected, the tool will copy the domain's Kerberos
configuration from `/var/lib/samba/private/krb5.conf` to `/etc/krb5.conf`
before starting the server.

The option `--name` may be used to specify the name of the domain controller
overriding the name from the configuration file (the configuration's
`instance_name`).

Here's an example of running a domain controller with a specific set of setup
steps. One might want to do something like this if Samba's db files are
persisted across restarts of the container and the domain does not need to be
populated again. Example:
`podman run --rm --privileged --name dc -v /var/lib/sambactr/var:/var/lib/samba -v /var/lib/sambactr/etc:/etc/samba quay.io/samba.org/samba-ad-server:latest run --setup=provision`


## Configuring the Domain

The domain is defined in the sambacc JSON configuration. The relevant
sections of the configuration are:

* `domain_settings` - Defines the domain's `realm`, optional `short_domain`
  (NT-style) name, and the `admin_password` of the domain's Administrator.
  It may also contain an `interfaces` subsection, described below.
* `organizational_units` - A list of organizational units to create.
* `domain_groups` - A list of groups to create. A group may optionally
  be placed in an organizational unit.
* `domain_users` - A list of users to create. Each user has a name,
  password, given name, surname, an optional organizational unit and an
  optional list of groups (`member_of`) that the user will be added to.
* `globals` - Parameters that are applied to the `[global]` section
  of the domain controller's `smb.conf`.

The `organizational_units`, `domain_groups`, and `domain_users` sections
only take effect during the `populate` step.

Example, a small domain configuration:
```json
{
  "samba-container-config": "v0",
  "configs": {
    "demo": {
      "instance_features": ["addc"],
      "domain_settings": "sink",
      "instance_name": "dc1"
    }
  },
  "domain_settings": {
    "sink": {
      "realm": "DOMAIN1.SINK.TEST",
      "short_domain": "DOMAIN1",
      "admin_password": "Passw0rd"
    }
  },
  "domain_groups": {
    "sink": [{"name": "employees"}]
  },
  "domain_users": {
    "sink": [
      {
        "name": "bwayne",
        "password": "1115Rose.",
        "given_name": "Bruce",
        "surname": "Wayne",
        "member_of": ["employees"]
      }
    ]
  }
}
```

> **Note**
> The passwords in the configuration are plain-text. Do not use the example
> values for anything other than testing, and take care to protect real
> configuration files. Consider manually resetting passwords after automated
> provisioning & directory population.

### Network Interfaces

If the `domain_settings` section contains an `interfaces` subsection, and the
`globals` section does not explicitly set `interfaces`, the `provision` step
will examine the network interfaces of the container and select the ones
to use for the domain controller. The selected interfaces are passed to
Samba along with `bind interfaces only = yes`. The loopback device is always
included. The subsection supports the options:
* `include_pattern` - A regular expression that must match the name of an
  interface for it to be included. Example: `^eno[0-9]+$`
* `exclude_pattern` - A regular expression that must not match the name of an
  interface for it to be included. This option takes precedence over
  `include_pattern`. Example: `^(docker|virbr)[0-9]+$`

This is useful in environments where "bogus" interfaces would otherwise cause
inaccessible IP addresses to be added to the DNS records of the domain and
domain controller.


## Persisting State

By default all of the state of the domain lives within the container and is
discarded when the container is removed. To retain a domain across restarts of
the container, persist the Samba state directory `/var/lib/samba` and the
configuration directory `/etc/samba`. The `provision` and `populate` steps
use files in these directories (`/etc/samba/smb.conf` and
`/var/lib/samba/POPULATED`) to detect that they have already been performed.


## Joining an Existing Domain

The `join` setup step can be used to add the container as an additional
domain controller of an already existing domain. Combine it with
`wait-domain` if the existing domain may not be available when the container
is started. The credentials used for the join are the domain's
`admin_password` from the sambacc configuration. The step should only be used
with persisted `/etc/samba` and `/var/lib/samba` directories, otherwise the
container will attempt to join again every time it starts.

Example:
```
podman run --rm --privileged --name dc2 -v /var/lib/sambactr/var:/var/lib/samba -v /var/lib/sambactr/etc:/etc/samba quay.io/samba.org/samba-ad-server:latest run --setup=wait-domain --setup=join --name dc2
```


## Network Ports

The domain controller listens on a number of well known ports. Refer to the
[Samba Wiki](https://wiki.samba.org/index.php/Samba_AD_DC_Port_Usage)
for the complete list. An example using [kubernetes
YAML](https://github.com/samba-in-kubernetes/samba-container/blob/master/examples/kubernetes/samba-ad-server-deployment.yml)
that exposes the commonly used ports is available in our examples directory.
Note that Samba also needs the dynamic RPC port range 49152-65535.

