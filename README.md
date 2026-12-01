# Sandbox lesson 4: Switch Identity & Hostname Config

_Level: Beginner — BuildTheNet 3D Sandbox_

**Status: Verified.** Completed on 2026-12-01; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-01. Built in a simulation — no physical or production equipment was involved.

## Scenario

Proper network documentation requires identifying switches in the CLI console. Use "hostname" in configuration terminal mode.

## Objective

Select the Switch, open CLI, enter "configure terminal", and set hostname to "SW-ACCESS-01".

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Select the Switch, open CLI, enter "configure terminal", and set hostname to "SW-ACCESS-01". | Passed | Sandbox check |

## Result

The lesson's check passed on this snapshot:

> Hostname successfully applied to switch configuration.

## What I did

Built from an empty canvas: 1 device and 0 cables.

- SW-ACCESS-01 (SWITCH): [running-config](configs/SW-ACCESS-01.txt)

## Topology

![Topology diagram](topology.svg)

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [SW-ACCESS-01](configs/SW-ACCESS-01.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
