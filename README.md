# FlowLens

FlowLens is a CFD post-processor for 3-D and 2-D field data and XY plots, with a Tecplot-style workflow.
It opens the common solver and mesh formats, draws contours, slices, iso-surfaces and streamtraces, plots curves of any
variable against any other, and imports Tecplot layouts.

This repository holds the downloads. Get the latest from the [Releases](../../releases/latest) page.

![Pressure coefficient on a sphere and a slice plane, in 3-D](images/view3d.png)

| Contours on a 2-D field | XY Line plot |
|---|---|
| ![Pressure coefficient around a cylinder](images/contour.png) | ![Exact and computed pressure coefficient](images/xyplot.png) |

## Install

### Linux (x86_64)

1. Download `flowlens-<version>-linux-x86_64.tar.gz`.
2. Unpack it anywhere and run it:

   ```bash
   tar xzf flowlens-<version>-linux-x86_64.tar.gz
   ./flowlens/flowlens
   ```

It needs a desktop session with an OpenGL 3.2 driver and glibc 2.28 or newer (Ubuntu 20.04+, RHEL / Rocky / Alma 8+,
Debian 11+, Fedora, Arch). Nothing else needs to be installed.

### macOS (Apple silicon)

1. Download `FlowLens-<version>-macos-arm64.dmg`.
2. Open it and drag **FlowLens.app** to **Applications**.
3. The first time, right-click the app and choose **Open**. The app is not notarised, so a plain double-click can be blocked.

There is no build for Intel Macs.

## Open data

Start FlowLens and use **File → Open**, or pass files on the command line: `./flowlens/flowlens case.plt`.
A plain text file of columns (x y, CSV, TSV) opens as an XY Line plot.

## Remote use: FlowLens in your web browser

FlowLens can run on a Linux machine that has your data, with no display, and show its window in your browser.
Unpack the Linux package there, then on that machine:

```bash
./flowlens/flowlens --server          # --port N if 8766 is taken
```

It prints an ssh tunnel command and an address. Run the tunnel command on your own computer and open the address.
Anyone who has the address, with its token, can do there what you can, so treat it like a password.

### One command from your computer

Add this to `~/.bashrc` (or `~/.zshrc` on a Mac), then open a new terminal:

```bash
# Start FlowLens on a remote host and tunnel to it, on the first free local port from 8766
flowlens-remote() {
  local usage="usage: flowlens-remote [-p path to flowlens on the host] <host>"
  local prog="~/flowlens/flowlens" host="" port=8766
  while [ $# -gt 0 ]; do
    case "$1" in
      -p) [ -n "$2" ] || { echo "$usage" >&2; return 1; }
          prog="$2"; shift 2 ;;
      -*) echo "$usage" >&2; return 1 ;;
      *)  [ -z "$host" ] || { echo "$usage" >&2; return 1; }
          host="$1"; shift ;;
    esac
  done
  [ -n "$host" ] || { echo "$usage" >&2; return 1; }
  # An unquoted ~ was expanded to the local home; turn it back into the remote one
  case "$prog" in "$HOME"/*) prog="~/${prog#"$HOME"/}" ;; esac
  while { ss -ltn || netstat -an; } 2>/dev/null | grep LISTEN | grep -q "[:.]$port "; do port=$((port + 1)); done
  ssh -t -o ControlPath=none -L "$port:127.0.0.1:$port" "$host" \
      "$prog --server --port $port"
}
```

```bash
flowlens-remote user@cluster                              # FlowLens at ~/flowlens/flowlens there
flowlens-remote -p /path/to/flowlens/flowlens user@cluster
```

Open the address it prints. Ctrl-C stops FlowLens and closes the tunnel.

## What it reads

| Family | Extensions |
|---|---|
| Tecplot | `.plt` (binary), `.dat` `.tec` (ASCII), layouts `.lay` |
| VTK | `.vtk` `.vtu` `.vtp` `.vts` `.vtr` `.vti` `.vtm` `.pvtu` |
| CGNS | `.cgns` |
| PLOT3D | `.x` `.xyz` `.grd` `.g` `.p3d` with `.q` `.f` `.fun` |
| Solver and mesh formats | OpenFOAM `.foam`, Fluent `.cas` `.msh` `.cas.h5`, Exodus II `.exo`, EnSight `.case`, UGRID, mStrand, FieldView `.fvuns` |
| Surface meshes | `.stl` `.obj` `.ply` `.facet` `.tri` `.x3d` |
| Plain text | `.txt` `.csv` `.tsv` `.xy`: columns of numbers, a solver's history file |

## If something does not work

- **macOS says the app cannot be opened or the developer cannot be verified:** right-click the app and choose **Open**,
  then confirm. Or run `xattr -dr com.apple.quarantine /Applications/FlowLens.app` once in a terminal.
- **Linux, the window does not appear:** start it from a terminal and read the messages. FlowLens needs a graphical
  session with working OpenGL. On a machine without a GPU driver, try `LIBGL_ALWAYS_SOFTWARE=1 ./flowlens/flowlens`.
- **Linux, a library is reported missing:** the package is meant to run without installing anything. Tell me which one,
  with your distribution and version.

## Questions and problems

Open an issue on this repository and say which version, which system, and what you did. If you can share a small
data file that shows the problem, that helps most.

## Licence

FlowLens is free to download and use, for any purpose including commercial and research work. You may modify it, look
inside it, and give copies to others free of charge. It may not be sold or rented. See [LICENSE.md](LICENSE.md) for the
terms, and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the software that is included in it (Qt, VTK, NumPy,
SciPy ...).
