# Installation

## Prerequisites

- **Go 1.26** or later (for building from source)
- **Git** (for cloning the repository and version detection)

## Building from Source

Clone the repository and build:

```bash
git clone https://github.com/refringe/anchor-lfs.git
cd anchor-lfs
make build
```

The compiled binary is placed at `bin/anchor-lfs`. The build embeds version metadata (Git tag, commit hash, and build date) into the binary via linker flags.

### Build Targets

| Command | Description |
|---------|-------------|
| `make build` | Compile the binary to `bin/anchor-lfs` |
| `make run` | Build and immediately run the server |
| `make clean` | Remove build artefacts (`bin/` and `coverage.out`) |

### Manual Build

If you prefer not to use Make:

```bash
go build -trimpath -ldflags="-s -w" -o anchor-lfs .
```

## Verifying the Build

After building, verify the binary runs:

```bash
./bin/anchor-lfs --help
```

Or check the embedded version info by starting the server and querying the root endpoint:

```bash
./bin/anchor-lfs &
curl -s http://localhost:5420/ | jq .
# {"version": "v1.0.0"}
```

## Next Steps

- [[Configuration]]: Set up your `config.toml`
- [[Running the Server]]: Start the server
- [[Docker]]: Deploy with Docker instead
