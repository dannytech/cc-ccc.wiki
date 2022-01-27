# Introduction

The DN42 registry is a git-based Network Information Center (NIC) registry, used to keep track of allocations taken by members (IP address space). It uses simple files to defined maintainers, address blocks, and more, and cryptographic signatures to ensure modifications can only be performed by authorized users.

Before proceeding, read the [Getting Started](https://dn42.dev/howto/Getting-Started) instructions on the Wiki, including joining the mailing list.

# Registry Authentication

Besides the normal SSH key authentication used to communicate with the Git server, commits to the registry should also be signed using a GPG or SSH key to prevent modifications by other users, accidental or otherwise. I chose to use an ED25519 SSH key, which is a slightly more involved process, but is equally secure. Begin by generating an SSH key, and make sure to back it up. It's possible to modify this key in the future if it's lost, but it's best not to.

# Records

After creating an account on the DN42 Git site, wait 10 or more minutes, then clone the `dn42/registry` project. All new users are automatically added as collaborators, but this takes some time to take effect. Then, check out a new branch using the format `<username>-<date>/<name>`, where the `username` is your Gitea username, the `date` contains today's date in UTC in the format `YYYYMMDD`, and `name` is a decriptive name of the purpose of the branch (`register` for new members setting up the initial records).

Note that all records should have the second column at exactly 20 characters into the line, padded with spaces from the property name. The script `fmt-my-stuff` will fix improperly indented fields.

## Maintainer

The first object, which will be a part of every other registry object, is the maintainer, or `mntner` object. Think of the maintainer object as the user account to log into the registry. In the `data/mntner/` folder, create a new file called `<name>-MNT`, where the `name` is your chosen username for the DN42. Add the following contents.

```yml
mntner:             <name>-MNT
admin-c:            <name>-DN42
tech-c:             <name>-DN42
mnt-by:             <name>-MNT
auth:               ssh-ed25519 <pubkey> <comment>
source:             DN42
```

The `admin-c` (for Admin Contact) and `tech-c` (for Tech Contact) will point to a `person` object created in the next step, containing contact information for this maintainer. `mnt-by` indicates that the current object is maintained (owned) by the given maintainer, which in this case points at itself. The `auth` field can container either a PGP or an SSH key, with more information about the format in the [Registry Authentication](https://dn42.dev/howto/Registry-Authentication) section in the wiki. The `source` field is a part of every object and must contain `DN42` (the only time this differs is for objects imported from other interconnected networks like ICVPN or ChaosVPN.

## Person

A person object contains the details to reach a point of contact for a given registry object. Unlike the maintainer object which is more like a user account, this object should associate with an actual person, including their email, Twitter, or other contact details.

```yml
person:             <preferred name>
e-mail:             <email>
nic-hdl:            <name>-DN42
mnt-by:             <name>-MNT
source:             DN42
```

In the above, the `preferred name` can be a nickname, first name, or full name, whichever is preferred. The `email` must be valid and reachable, this will usually be the main point of contact for other users. Typically the `nic-hdl` and `mntner` names should match, with the difference just being that the NIC handle ends in `DN42` instead of `MNT`. Additional contact details can be specified using `contact:`, such as `contact: twitter: <username>`, and a personal website can be specified with `www:`.