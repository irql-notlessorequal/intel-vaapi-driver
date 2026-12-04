# Fedora RPM

Build a release (omit the version for latest):

```sh
./distribution/rpm/build-rpm.sh 2.4.5
```

Local runs use the adjacent spec and metadata; build files and RPMs stay in
that directory. Driver sources come from the release, not your checkout.

Without cloning (review the remote script before running it):

```sh
curl -fsSL https://raw.githubusercontent.com/irql-notlessorequal/intel-vaapi-driver/refs/heads/master/distribution/rpm/build-rpm.sh | bash -s -- 2.4.5
```

The script downloads packaging from the selected release tag. Version `2.4.5`
uses a pinned packaging revision. For older releases, use a checkout with
compatible packaging. Driver sources always come from the selected release.

Builds run in a printed temporary directory. Finished RPMs go into your current
directory, which must support hard links. If a filename is already taken, the
script adds a unique suffix to the new RPM.
Temporary files are removed, including on failure. Set `TMPDIR` to use another
disk for the build.

If any build dependency is missing, both modes run `sudo dnf install` with terminal
confirmation. Otherwise no sudo is needed. Installing the finished RPM remains manual.
