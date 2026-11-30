# Erigon
Erigon Dappnode Package

https://github.com/erigontech/erigon

## Node status report

The package reports its sync phase (snapshot download, indexing, block execution) through its Docker healthcheck, which prints one JSON status report line for the DAppNode dashboard. The script is `erigon/node-status.sh` (installed as `/usr/local/bin/node-status`), built on the shared helpers `node_status_tools.sh` of `dappnode/staker-package-scripts`. Its test is `test/node_status_test.sh`: run `sh test/node_status_test.sh` with `staker-package-scripts` checked out next to this repository, or point `NODE_STATUS_TOOLS` at `node_status_tools.sh`.
