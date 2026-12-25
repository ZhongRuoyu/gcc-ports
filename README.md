# GCC Ports

This project ports [GCC](https://gcc.gnu.org/), the GNU Compiler Collection, to
all recent Debian and Ubuntu releases. This enables executables that require
newer toolchains to be built on specific systems for distribution purposes.

If you are building software for distribution across a wide range of Linux
systems, including legacy ones, consider
[buildpack-deps](https://github.com/ZhongRuoyu/buildpack-deps).
It provides modern toolchains and build dependencies on systems with older
versions of glibc.

## Images

The ports are available as Docker images at
[Docker Hub](https://hub.docker.com/r/zhongruoyu/gcc-ports) and
[GitHub Container Registry](https://ghcr.io/zhongruoyu/gcc-ports).
They are derived from Docker's
[official images](https://github.com/docker-library/gcc) (under
[GPL-3.0 License](https://github.com/docker-library/gcc/blob/master/LICENSE)).
They also come with the latest release of
[GNU Binutils](https://www.gnu.org/software/binutils/).

The image tags are in the format of `version-codename`, where `version` is the
GCC release version, and `codename` is the codename of the Debian/Ubuntu
release. For example, tag `12.2.0-jammy` refers to the image with GCC 12.2.0 on
Ubuntu 22.04 (Jammy Jellyfish).

The following GCC releases are available:

| GCC release | versions as appeared in tags |
| ----------- | ---------------------------- |
| GCC 16.2.0  | `16`, `16.2`, `16.2.0`       |
| GCC 15.3.0  | `15`, `15.3`, `15.3.0`       |
| GCC 14.4.0  | `14`, `14.4`, `14.4.0`       |
| GCC 13.5.0  | `13`, `13.5`, `13.5.0`       |
| GCC 12.5.0  | `12`, `12.5`, `12.5.0`       |
| GCC 11.5.0  | `11`, `11.5`, `11.5.0`       |
| GCC 10.5.0  | `10`, `10.5`, `10.5.0`       |
| GCC 9.5.0   | `9`, `9.5`, `9.5.0`          |

The following Debian/Ubuntu releases are available:

| Release                         | codename as appeared in tags |
| ------------------------------- | ---------------------------- |
| Debian 13 (Trixie)              | `trixie`                     |
| Debian 12 (Bookworm)            | `bookworm`                   |
| Debian 11 (Bullseye)            | `bullseye`                   |
| Ubuntu 26.04 (Resolute Raccoon) | `resolute`                   |
| Ubuntu 24.04 (Noble Numbat)     | `noble`                      |
| Ubuntu 22.04 (Jammy Jellyfish)  | `jammy`                      |
| Ubuntu 20.04 (Focal Fossa)      | `focal`                      |
| Ubuntu 18.04 (Bionic Beaver)    | `bionic`                     |
| Ubuntu 16.04 (Xenial Xerus)     | `xenial`                     |

## Runtime libraries

These images leave the system's dynamic linker configuration unchanged.
Giving the bundled GCC runtime libraries precedence over the system libraries
can break system packages when an older GCC release is installed on a newer
distribution.

By default, `g++` links against the bundled `libstdc++` without embedding
its path in the executable.
When using a newer GCC release on an older distribution, executables may
fail to run if the system's `libstdc++` lacks the required `GLIBCXX_*`
symbol versions.

If you plan to distribute the binary, it is recommended to set `LD_LIBRARY_PATH`
only for the command that runs it in the container.
This lets you test the binary with the bundled runtime libraries.

```sh
libdir=$(dirname "$(realpath "$(g++ -print-file-name=libstdc++.so)")")
LD_LIBRARY_PATH="$libdir${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ./a.out
```

The target systems still need to provide compatible runtime libraries.

If the binary will only run in the container, you can use the `-rpath` linker
option to embed the absolute library path in the binary.
This lets you run it without setting `LD_LIBRARY_PATH` each time.
For build systems that honor `LDFLAGS`, set it before configuring the build.

```sh
libdir=$(dirname "$(realpath "$(g++ -print-file-name=libstdc++.so)")")
export LDFLAGS="${LDFLAGS:+$LDFLAGS }-Wl,-rpath,$libdir"
```

## License

This project is licensed under the [GPL-3.0 License](LICENSE).
