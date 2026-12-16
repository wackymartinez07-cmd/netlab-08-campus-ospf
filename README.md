# Campus routing: keep building C reachable

Buildings A and B need a service in C even when the A–C fiber path is unavailable. Three routers form a single OSPF area. Each advertises its LAN but sends no OSPF hellos to hosts.

**Observed outcome.** All three routers had two FULL neighbors. On loss of R1 G0/1, R1 switched the service /24 from 10.8.250.9 (metric 2) to 10.8.250.2 (metric 3). PC1 retrieved `netlab-08-SRV1` through R2. The direct route and both adjacencies per router returned.

[RFC 2328](https://www.rfc-editor.org/rfc/rfc2328.html) specifies OSPFv2 neighbor state and shortest-path calculation. The lab separates protocol adjacency from application reachability.

## Reading the topology

![R1, R2 and R3 represent buildings A, B and C from left to right. The upper link is the direct A–C path. Each building connects one LAN through G0/2.](evidence/topology.png)

R1, R2 and R3 represent buildings A, B and C from left to right. The upper link is the direct A–C path. Each building connects one LAN through G0/2.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 10.8.250.1/30; G0/1 10.8.250.10/30; G0/2 10.8.10.1/24 | — |
| R2 | G0/0 10.8.250.2/30; G0/1 10.8.250.5/30; G0/2 10.8.20.1/24 | — |
| R3 | G0/0 10.8.250.6/30; G0/1 10.8.250.9/30; G0/2 10.8.30.1/24 | — |
| PC1 | F0 10.8.10.11/24 | 10.8.10.1 |
| PC2 | F0 10.8.20.11/24 | 10.8.20.1 |
| SRV1 | F0 10.8.30.10/24 | 10.8.30.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | R2 G0/0 | cross |
| R2 G0/1 | R3 G0/0 | cross |
| R3 G0/1 | R1 G0/1 | cross |
| R1 G0/2 | SW1 G0/1 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| R2 G0/2 | SW2 G0/1 | straight |
| SW2 F0/1 | PC2 F0 | straight |
| R3 G0/2 | SW3 G0/1 | straight |
| SW3 F0/1 | SRV1 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/) with Terraform 1.13.5 on PATH. Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. The provider-free IPAM module reads the same intent and calculates prefixes with [cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet); the builder reads them through Terraform console. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (9 devices, 9 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-08-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_read_ospf {"device":"R1"}
pt_read_routes {"device":"R1"}
pt_read_ospf {"device":"R2"}
pt_read_ospf {"device":"R3"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.8.30.10"}
pt_web_browser {"device":"PC1","url":"http://10.8.30.10","timeout":10}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.8.30.10"}
pt_web_browser {"device":"PC2","url":"http://10.8.30.10","timeout":10}
```

Look for one FULL neighbor at each disconnected end and two on R2. Read the selected R1 route before testing PC1. On recovery, wait for the direct R3 next hop and FULL adjacencies before testing both buildings.

### Fail and recover

Run the fault commands below, advancing simulated time with `pt_fast_forward {}` after shutdown until the indicated state is visible. Use the recovery block even if a probe fails. Do not save during the outage.

```text
pt_cli {"device":"R1","commands":["enable","configure terminal","interface GigabitEthernet0/1","shutdown","exit","end"]}
pt_cli {"device":"R1","commands":["enable","show ip interface brief"]}
pt_read_ospf {"device":"R1"}
pt_read_ospf {"device":"R2"}
pt_read_ospf {"device":"R3"}
pt_read_routes {"device":"R1"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.8.30.10"}
pt_web_browser {"device":"PC1","url":"http://10.8.30.10","timeout":4}
```

Restore in a finally block, advance time again and repeat the normal checks:

```text
pt_cli {"device":"R1","commands":["enable","configure terminal","interface GigabitEthernet0/1","no shutdown","exit","end"]}
pt_cli {"device":"R1","commands":["enable","show ip interface brief"]}
pt_read_ospf {"device":"R1"}
pt_read_ospf {"device":"R2"}
pt_read_ospf {"device":"R3"}
pt_read_routes {"device":"R1"}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.8.30.10"}
pt_web_browser {"device":"PC1","url":"http://10.8.30.10","timeout":4}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.8.30.10"}
pt_web_browser {"device":"PC2","url":"http://10.8.30.10","timeout":4}
```

### Rebuild the editable diagram

The saved project already includes a maintenance story, labeled transit networks and a direct-versus-detour diagram. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. The labels represent this address plan; update the notes and probes together if you renumber.

Layout inspiration: [separate routing blocks](https://github.com/rohaan2802/CiscoPacket_Topology/blob/HEAD/assets/diagrams/reference-topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, R2, R3, SW1, SW2, SW3. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-08-campus-ospf")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. The cables are simulated Ethernet links, not a physical fiber or latency model. Convergence is verified by state, not wall-clock timing.
