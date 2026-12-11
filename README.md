
<div align="center">

[![NOQTIS release](https://img.shields.io/github/v/release/rootcoder007/noqtis?style=for-the-badge&label=NOQTIS&color=2ea44f)](https://github.com/rootcoder007/noqtis/releases/latest)
[![Documentation](https://img.shields.io/badge/NOQTIS-Documentation-1a1a4e?style=for-the-badge)](https://rootcoder007.github.io/noqtis/)
[![Licence: GPL-2.0-or-later](https://img.shields.io/badge/Licence-GPL--2.0--or--later-0b7285?style=for-the-badge)](https://github.com/rootcoder007/noqtis#licence)

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16049/badge)](https://www.bestpractices.dev/projects/16049)
[![PyPI](https://img.shields.io/pypi/v/noqtis?label=PyPI&color=3775a9)](https://pypi.org/project/noqtis/)
[![npm](https://img.shields.io/npm/v/noqtis?label=npm&color=cb3837)](https://www.npmjs.com/package/noqtis)
[![crates.io](https://img.shields.io/crates/v/noqtis?label=crates.io&color=f0b400)](https://crates.io/crates/noqtis)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.rootcoder007/noqtis?label=Maven%20Central&color=6f42c1)](https://central.sonatype.com/artifact/io.github.rootcoder007/noqtis)
[![Go Reference](https://pkg.go.dev/badge/github.com/rootcoder007/noqtis/bindings/go.svg)](https://pkg.go.dev/github.com/rootcoder007/noqtis/bindings/go)
[![r-universe](https://rootcoder007.r-universe.dev/badges/noqtis)](https://rootcoder007.r-universe.dev/noqtis)
[![COPR](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcopr.fedorainfracloud.org%2Fapi_3%2Fpackage%2F%3Fownername%3Drootcoder007%26projectname%3Dnoqtis%26packagename%3Dnoqtis%26with_latest_build%3Dtrue&query=%24.builds.latest.state&label=COPR%20build&color=2ea44f)](https://copr.fedorainfracloud.org/coprs/rootcoder007/noqtis/)
[![OBS](https://build.opensuse.org/projects/home:rootcoder007/packages/noqtis/badge.svg?type=default)](https://build.opensuse.org/package/show/home:rootcoder007/noqtis)

</div>

**[NOQTIS](https://github.com/rootcoder007/noqtis)** (Notary Of Quantum-safe Traceable Inputs and Seals): seal the exact files behind a result with a post-quantum signature (ML-DSA, SLH-DSA, ML-KEM, in C11), so anyone can check later, offline, that nothing changed. Website: [noqtis.dev](https://noqtis.dev). Docs for R: [rootcoder007.github.io/noqtis](https://rootcoder007.github.io/noqtis/).

```bash
brew install rootcoder007/noqtis/noqtis                               # macOS/Linux
curl -fsSL https://github.com/rootcoder007/noqtis/releases/latest/download/install.sh | sh
sudo dnf copr enable rootcoder007/noqtis && sudo dnf install noqtis   # Fedora, EPEL
docker run --rm ghcr.io/rootcoder007/noqtis                           # container (Wolfi)
pip install noqtis                                                    # Python
npm install noqtis                                                    # JavaScript (WebAssembly)
cargo add noqtis                                                      # Rust
go get github.com/rootcoder007/noqtis/bindings/go@latest              # Go
Rscript -e 'install.packages("noqtis",
  repos = "https://rootcoder007.r-universe.dev")'                     # R
```

```powershell
irm https://github.com/rootcoder007/noqtis/releases/latest/download/install.ps1 | iex   # Windows
scoop bucket add noqtis https://github.com/rootcoder007/scoop-noqtis                    # Windows, Scoop
scoop install noqtis/noqtis
```

Java (Maven Central): `io.github.rootcoder007:noqtis`. Debian, Ubuntu and openSUSE: the [openSUSE Build Service repositories](https://build.opensuse.org/package/show/home:rootcoder007/noqtis) (commands on the [install page](https://rootcoder007.github.io/noqtis/start/install/)).

---

<div align="center">

[![CRIMLAB release](https://img.shields.io/github/v/release/rootcoder007/crimlab?style=for-the-badge&label=CRIMLAB&color=2ea44f)](https://github.com/rootcoder007/crimlab/releases/latest)
[![Licence: GPL-3.0-or-later](https://img.shields.io/badge/Licence-GPL--3.0--or--later-0b7285?style=for-the-badge)](https://github.com/rootcoder007/crimlab/blob/main/COPYING)
[![Open data](https://img.shields.io/badge/Open%20data-data.crimlab.dev-1a1a4e?style=for-the-badge)](https://data.crimlab.dev/)

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16873/badge)](https://www.bestpractices.dev/projects/16873)
[![PyPI](https://img.shields.io/pypi/v/crimlab?label=PyPI&color=3775a9)](https://pypi.org/project/crimlab/)
[![npm](https://img.shields.io/npm/v/crimlab?label=npm&color=cb3837)](https://www.npmjs.com/package/crimlab)
[![crates.io](https://img.shields.io/crates/v/crimlab?label=crates.io&color=f0b400)](https://docs.rs/crimlab/latest/crimlab/)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.rootcoder007/crimlab?label=Maven%20Central&color=6f42c1)](https://central.sonatype.com/artifact/io.github.rootcoder007/crimlab)
[![Go Reference](https://pkg.go.dev/badge/github.com/rootcoder007/crimlab/bindings/go.svg)](https://pkg.go.dev/github.com/rootcoder007/crimlab/bindings/go)
[![r-universe](https://rootcoder007.r-universe.dev/badges/crimlab)](https://rootcoder007.r-universe.dev/crimlab)
[![COPR](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcopr.fedorainfracloud.org%2Fapi_3%2Fpackage%2F%3Fownername%3Drootcoder007%26projectname%3Dcrimlab%26packagename%3Dcrimlab%26with_latest_build%3Dtrue&query=%24.builds.latest.state&label=COPR%20build&color=2ea44f)](https://copr.fedorainfracloud.org/coprs/rootcoder007/crimlab/)
[![OBS](https://build.opensuse.org/projects/home:rootcoder007/packages/crimlab/badge.svg?type=default)](https://build.opensuse.org/package/show/home:rootcoder007/crimlab)

</div>

**[CRIMLAB](https://github.com/rootcoder007/crimlab)**: a statistical toolkit for courts, corrections, policing, forensics and sociolegal research. One compiled C++ core gives the same checked answer in R, Python, the command line, Go, Rust, Java and JavaScript. Docs for R: [rootcoder007.github.io/crimlab](https://rootcoder007.github.io/crimlab/). Website: [crimlab.dev](https://crimlab.dev/). Open data: [data.crimlab.dev](https://data.crimlab.dev/).

```bash
Rscript -e 'install.packages("crimlab",
  repos = "https://rootcoder007.r-universe.dev")'                     # R
pip install crimlab                                                   # Python
brew install rootcoder007/crimlab/crimlab                             # macOS/Linux
curl -fsSL https://github.com/rootcoder007/crimlab/releases/latest/download/install.sh | sh
sudo dnf copr enable rootcoder007/crimlab && sudo dnf install crimlab # Fedora, EPEL
docker run --rm ghcr.io/rootcoder007/crimlab crimlab -l               # container (Wolfi)
npm install crimlab                                                   # JavaScript (WebAssembly)
cargo add crimlab                                                     # Rust
go get github.com/rootcoder007/crimlab/bindings/go@latest             # Go
```

```powershell
irm https://github.com/rootcoder007/crimlab/releases/latest/download/install.ps1 | iex   # Windows
scoop bucket add crimlab https://github.com/rootcoder007/scoop-crimlab                   # Windows, Scoop
scoop install crimlab/crimlab
```

Java (Maven Central): `io.github.rootcoder007:crimlab`. Debian, Ubuntu and openSUSE: the [openSUSE Build Service repositories](https://build.opensuse.org/package/show/home:rootcoder007/crimlab) (commands on crimlab website).

---

<div align="center">

[![pacwiz](https://img.shields.io/badge/PACWIZ-pacwiz.crimlab.dev-1a1a4e?style=for-the-badge)](https://pacwiz.crimlab.dev/)
[![rkanary](https://img.shields.io/badge/RKANARY-documentation-1a1a4e?style=for-the-badge)](https://rootcoder007.github.io/rkanary/)
[![Licence: GPL-3.0-or-later](https://img.shields.io/badge/Licence-GPL--3.0--or--later-0b7285?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0)

</div>

**[pacwiz](https://github.com/rootcoder007/pacwiz)**: a package manager for R, Python, Node, Rust, Go, Ruby and Java, and a research agent that answers questions by running the code in a sandbox. Website: [pacwiz.crimlab.dev](https://pacwiz.crimlab.dev/). In development, not yet released:

```bash
curl -fsSL https://pacwiz.crimlab.dev/install.sh | sh                 # macOS/Linux
```

```powershell
irm https://pacwiz.crimlab.dev/install.ps1 | iex                       # Windows
```

**[rkanary](https://github.com/rootcoder007/rkanary)**: a security scanner for R packages and their C, C++ and other sources, which follows untrusted input to the calls that would misuse it and reports SARIF for code scanning. Not yet on CRAN; [what it finds and misses](https://github.com/rootcoder007/rkanary/blob/main/docs/precision.md).

```r
remotes::install_github("rootcoder007/rkanary")
```

---

<div align="center">

[![PyPI](https://img.shields.io/pypi/v/morie?style=for-the-badge&label=PyPI%20morie&color=3776AB&logo=pypi&logoColor=white)](https://pypi.org/project/morie/)
[![CRAN](https://img.shields.io/cran/v/rmoriebricklayer?style=for-the-badge&label=CRAN%20rmoriebricklayer&color=276DC3&logo=r&logoColor=white)](https://cran.r-project.org/package=rmoriebricklayer)
[![r-universe](https://img.shields.io/badge/r--universe-rmorie-0f3460?style=for-the-badge&logo=r&logoColor=white)](https://rootcoder007.r-universe.dev/rmorie)
[![apt and dnf](https://img.shields.io/badge/apt%20%26%20dnf-apt--morie-a81d33?style=for-the-badge&logo=debian&logoColor=white)](https://apt.rmorie.com/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-d97706?style=for-the-badge)](https://www.gnu.org/licenses/agpl-3.0)
[![r-universe](https://img.shields.io/badge/r--universe-0f3460?style=for-the-badge&logo=r&logoColor=white)](https://rootcoder007.r-universe.dev)
</div>

**MORIE** (Python [`morie`](https://github.com/rootcoder007/morie); R [`rmorie`](https://github.com/rootcoder007/rmorie), [`rmoriedata`](https://github.com/rootcoder007/rmoriedata), [`rmoriebricklayer`](https://github.com/rootcoder007/rmorie-bricklayer); GitHub Action [`rmbl-action`](https://github.com/rootcoder007/rmbl-action)):

```bash
pip install morie                                                     # Python: morie
Rscript -e 'install.packages(c("rmoriebricklayer", "rmoriedata"))'    # R, from CRAN
Rscript -e 'install.packages("rmorie",
  repos = "https://rootcoder007.r-universe.dev")'                     # R: rmorie (r-universe)
brew tap rootcoder007/morie && \
  brew install morie rmorie rmoriebricklayer rmoriedata               # macOS/Linux, CLI and R packages
# - uses: rootcoder007/rmbl-action@v1                                 # GitHub Actions: check data capsules in CI
```

Debian 13 or newer and Ubuntu 24.04 or newer, from the signed [apt.rmorie.com](https://apt.rmorie.com/) repository. It is signed with post-quantum keys, which apt checks through [noqtis](https://noqtis.dev):

```bash
sudo apt update && sudo apt install ca-certificates curl gpgv openssh-client
curl -fsSL https://github.com/rootcoder007/noqtis/releases/latest/download/install.sh \
  | sudo sh -s -- --prefix /usr/local
sudo noqtis apt hook install
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://apt.rmorie.com/repo.asc -o /etc/apt/keyrings/rootcoder007.asc
echo "deb [signed-by=/etc/apt/keyrings/rootcoder007.asc] https://apt.rmorie.com/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/morie.list
sudo apt update
sudo apt install morie rmorie rmoriedata rmoriebricklayer
```

Fedora 43+ and Rocky Linux 10, from the same repository:

```bash
# Fedora 43+ (43 and 44 refuse the second key; that is expected)
sudo rpm --import https://apt.rmorie.com/repo.asc
sudo curl -fsSL https://apt.rmorie.com/rpm/morie.repo -o /etc/yum.repos.d/morie.repo
sudo dnf install morie rmorie rmoriedata rmoriebricklayer

# Rocky Linux 10
sudo dnf install epel-release
sudo dnf config-manager --set-enabled crb
sudo rpm --import https://apt.rmorie.com/repo.asc
sudo curl -fsSL https://apt.rmorie.com/rpm/morie.repo -o /etc/yum.repos.d/morie.repo
sudo dnf install morie rmorie rmoriedata rmoriebricklayer
```

Rocky Linux 8 and 9 check the signatures with a plug-in of dnf; the steps are on [apt.rmorie.com](https://apt.rmorie.com/#setup).

Older systems ship a Python or R too old for some of these. On Debian 12 and
Ubuntu 22.04, [uv](https://docs.astral.sh/uv/) installs morie with a Python of
its own (`uv tool install --python 3.12 morie`), and `rmoriebricklayer` still
installs from apt.

Website: [rmorie.com](https://www.rmorie.com) (packages, methods, verification, data terms) with the rmoriebricklayer page at [rmorie.com/provenance](https://www.rmorie.com/provenance/); the hosted tables are served from [data.rmorie.com](https://data.rmorie.com).

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat&logo=webassembly&logoColor=white)
![Lean](https://img.shields.io/badge/Lean_4-0F2C4C?style=flat&logo=lean&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

</div>

---

**Upstream.** Contributor to rOpenSci's statistical-software review tooling:
[pkgstats](https://github.com/ropensci-review-tools/pkgstats),
[pkgcheck](https://github.com/ropensci-review-tools/pkgcheck), [srr](https://github.com/ropensci-review-tools/srr) and [review-tools actions](https://github.com/ropensci-review-tools/actions).

