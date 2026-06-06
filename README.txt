================================================================================
  MODULAR ANSIBLE - EVPN E-LAN over MPLS
  Function-based playbooks: each one does ONE operation and can target any host.
================================================================================

IDEA
----
Config is not one static file per device. It is PARAMETRIZED - three layers that
combine at run time:
  - templates/*.j2     = the CLI SHAPE for one FUNCTION, with {{ variables }}
  - host_vars/*.yml    = per-device DATA (loopback, NET, interfaces, CE attach)
  - group_vars/all.yml = shared DATA (constants + reusable L2 "segments")
A playbook renders a template with a target host's data and pushes it. The same
playbook provisions device #1 today and device #50 next month - just add its
host_vars. (Full explanation: ../Modular-Workflow-Explained.md)

FOLDER LAYOUT
-------------
  ansible.cfg             inventory path, host_key_checking off, 120s timeouts
  inventory.yaml          role groups (provider/rr/access/multihomed/singlehomed)
                          + OS groups (ios_xr/ios_xe)
  group_vars/all.yml      bgp_as, isis_process, rr_address, segments{}
  host_vars/<host>.yml    loopback0, isis_net, igp_interfaces, rr_clients, access{}
  templates/
    xr_provider_underlay.j2   IS-IS + MPLS LDP            (P / PE-AGG)
    xr_route_reflector.j2     BGP EVPN RR                 (core)
    xe_upe_underlay.j2        IS-IS + LDP + BGP to RR     (U-PE)
    xe_upe_multihoming.j2     all-active ESI service      (U-PE)
    xe_upe_singlehoming.j2    single-homed service        (U-PE)
  playbooks/
    provider-underlay.yml     -> xr_provider_underlay.j2
    route-reflector.yml       -> xr_route_reflector.j2
    upe-underlay.yml          -> xe_upe_underlay.j2
    upe-multihoming.yml       -> xe_upe_multihoming.j2
    upe-singlehoming.yml      -> xe_upe_singlehoming.j2
  site.yml                  greenfield build = all functions in order
  configs/CE.sh             CE bond, run by hand on the CE

EACH FUNCTION = ONE OPERATION
-----------------------------
  provider-underlay   give a P/PE-AGG its IGP + MPLS LDP
  route-reflector     turn a core router into a BGP EVPN RR (needs rr_clients)
  upe-underlay        bring a U-PE up: IGP + LDP + BGP EVPN session to the RR
  upe-multihoming     attach a U-PE's CE port to a shared all-active segment
  upe-singlehoming    attach a single-homed CE (no ESI) to a U-PE

Every playbook targets "{{ target }}", default = its role group:
  whole group:   ansible-playbook playbooks/provider-underlay.yml
  one device:    ansible-playbook playbooks/upe-multihoming.yml -e target=U-PE-A

DAY-2 EXAMPLES (the whole point)
--------------------------------
  Make existing core router P2 a Route Reflector:
     1) add P2 to the 'rr' group + give it rr_clients in host_vars/P2.yml
     2) run:  route-reflector.yml  -e target=P2
  Add a brand-new U-PE-C from scratch:
     1) create host_vars/U-PE-C.yml (loopback0, isis_net, igp_interfaces, access)
        and add it to inventory (access + multihomed/singlehomed + ios_xe)
     2) run:  upe-underlay.yml      -e target=U-PE-C
     3) run:  upe-multihoming.yml   -e target=U-PE-C   (or upe-singlehoming.yml)
  Add an existing U-PE to a multihoming segment:
     1) set access.{mode: multihomed, segment, ce_interface, pochannel} in host_vars
     2) run:  upe-multihoming.yml   -e target=U-PE-X

SEGMENTS (where multihoming "magic" lives)
------------------------------------------
A segment is defined ONCE in group_vars (evi, vlan, rt, rd_suffix, and for
multihoming: esi + lacp_system_id). Every U-PE that joins references it by name
in host_vars (access.segment). Because both U-PEs read the SAME segment, they
get the SAME esi + lacp system-id automatically -> the CE sees one LAG. The RD
stays per-router (built from each device's loopback).

GREENFIELD
----------
  ansible-playbook site.yml      # provider -> RR -> U-PE underlay -> multihoming
  (CE bond is manual: configs/CE.sh)

RUN FROM RUNDECK
----------------
  One job per function (see ../rundeck-jobs.yaml). Each runs ansible-playbook on
  the local server (node localhost) and has a target_host field that defaults to
  the role group - leave it for the whole group, or type a single host.

PREREQUISITES (done before any playbook)
----------------------------------------
  - Day-0 baseline on every device (../DAY0-BASELINE-CONFIGS.txt): SSH + user
    intelcom + interface IPs + OSPF mgmt underlay.
  - Server networking (../automation-server-netplan.yaml): 10.0.0.1/24 + route
    10.255.0.0/24 via 10.0.0.2.
  - Collections, system-wide so the rundeck user can load them:
      sudo ansible-galaxy collection install cisco.iosxr cisco.ios \
           ansible.netcommon -p /usr/share/ansible/collections
  - Confirm reachability:  ansible all -m ping   (CE will fail - it is manual)

NOTES
---------------
- New segment? add it under group_vars segments:, reference by name. No template edits.
- Single-homed host: set access.mode=singlehomed and run upe-singlehoming.yml.
- ce_interface MUST be the real device port the CE is wired to (CSR can renumber).
- ansible_network_os must match the real OS (wrong cliconf sends 'commit' to XE).
- Templates carry NO conf t / commit / end - the module owns config mode.

RELATED FILES (in ../ , the AUTOMATION folder)
----------------------------------------------
  Modular-Workflow-Explained.md   full how-it-works, file type by file type
  IMPLEMENTATION-STEPS.txt         step-by-step build order from empty lab
  DAY0-BASELINE-CONFIGS.txt        manual pre-automation config per device
  automation-server-netplan.yaml   server NIC + route
  rundeck-jobs.yaml                importable Rundeck jobs (one per function)
  Ansible Setup.txt / Rundeck Setup.txt   install steps
================================================================================
